# UI-时间-LOD 关系笔记

## 1. 记录目的

本文记录 WaveScope 设计讨论中，UI 刷新、时间轴、丢包、RingBuffer、MinMax LOD、线程边界和显示查询之间的关系。

讨论的核心不是当前临时实现怎样接线，而是实时示波器显示最终需要满足的数据语义：

- 排序后的采样数据只有一个显示缓存入口；
- 固定采样率下不为每个采样保存时间戳；
- 丢包不能通过压缩存储索引隐藏；
- LOD 必须保留极值在真实采样时间轴上的位置；
- UI 每次只获取当前窗口所需的有界数据；
- 缺失数据不能插值成看似连续的测量波形。

## 2. 讨论中提出的主要设计问题

### 2.1 UI 刷新应该由谁控制

最初的问题是：是否应该由 QCustomPlotManager 自己维护刷新定时器，DataManager 只构建显示数据。

方向上成立，但最终职责应进一步收敛：

- QCustomPlotManager 维护刷新节奏和当前视口；
- QCustomPlotManager 不保存无限历史数据；
- DataManager 只负责信号连接和生命周期；
- DisplayLodStore 保存8通道显示数据并执行窗口查询；
- LOD 工作线程返回不可变 DisplayFrame；
- QCustomPlotManager 在 UI 线程整帧替换显示数据。

数据包到达只表示显示缓存发生变化，不应该直接触发 rescaleAxes 和 replot。

### 2.2 MinMaxLod 应该是小工具还是大数据入口

当前 MinMaxLod 已经包含 Raw RingBuffer 和多层 LOD，但单纯堆叠 addData、getData 和层级辅助函数会逐渐混合通道、时间、线程和 UI 职责。

最终采用两层结构：

~~~text
DisplayLodStore
    +-- ChannelLodStore[8]
           +-- SampleClock
           +-- GapRange
           +-- MinMaxLod
                  +-- Raw RingBuffer
                  +-- L1/L2/L3/L4 RingBuffer
~~~

其中：

- DisplayLodStore 是完整的8通道显示存储和查询入口；
- MinMaxLod 是内部单通道聚合组件；
- DataManager 不再保存第二份 MinMaxLod；
- UI 和 DataManager 不直接访问 RingBuffer。

### 2.3 RingBuffer 是否换成 deque 就会简单

deque 可以降低物理回绕映射代码量，但不能解决以下问题：

- 累计写入位置；
- 数据被覆盖后的有效范围；
- LOD 各层独立消费位置；
- 丢包后的真实时间坐标；
- 极值索引传播；
- 跨层聚合和窗口查询。

当前 RingBuffer 只服务于 MinMax 显示缓存，固定容量、预分配和可预测延迟比通用容器接口更重要。因此保留 vector-backed RingBuffer 是合理的。

### 2.4 LOD 聚合代码如何减少重复

原来的 L1 和父级聚合分别实现，代码重复。优化后采用统一模型：

~~~text
raw value
    -> makeLeaf
    -> merge4
    -> tryAggregate(level)
    -> 当前层成功时继续向上级联
~~~

addData 每写入一个采样，从 L1 开始尝试聚合。某一级没有产生新节点时立即停止向上检查。

统一聚合仍必须保持：

- L1/L2/L3/L4 覆盖 4/16/64/256 个原始点；
- min/max 保存对应原始采样位置；
- 相同极值选择时间更早的位置；
- 部分 NaN 忽略，全 NaN 保留最早位置；
- 每个完整节点只由连续数据构造。

## 3. 时间映射问题

### 3.1 只保存实际值为什么不能恢复时间

如果 LOD 只保存 minValue 和 maxValue，没有位置，那么无法判断：

- 极值位于聚合块的什么位置；
- min 和 max 谁先出现；
- 丢包后该节点在真实时间轴上的位置；
- 两个节点之间是否存在数据缺口。

因此不必保存每个值的 timestamp，但必须保存能够推导时间的位置坐标。

### 3.2 Ring ordinal 和 Global Sample Index 必须分离

RingBuffer 的绝对写入序号按实际写入连续增长：

~~~text
Ring ordinal: 0, 1, 2, 3, 4, 5 ...
~~~

真实采样时钟在丢包后存在跳跃：

~~~text
Global sample index: 0, 1, 2, 3, 100, 101 ...
~~~

如果把 Ring ordinal 当作时间坐标，丢失的采样时间会被压缩掉，gap 前后的数据会错误地连在一起。

因此：

~~~text
Ring ordinal
    只负责定位环形存储槽位

Global sample index
    负责表达真实采样时钟和构造显示 key
~~~

### 3.3 固定采样率下的时间公式

每个通道维护统一采样时钟：

~~~cpp
struct SampleClock
{
    quint64 originTimeNs;
    quint32 sampleRateHz;
};
~~~

时间由全局采样编号计算：

~~~text
timeSeconds
    = originTimeSeconds
    + globalSampleIndex / sampleRateHz
~~~

这样原始 float 和 LOD 值都不需要携带独立 timestamp。

### 3.4 LOD 节点最少需要保存什么

一种紧凑形式是：

~~~cpp
struct MinMaxNode
{
    std::uint64_t globalBeginSample;

    std::uint16_t minOffset;
    std::uint16_t maxOffset;

    float minValue;
    float maxValue;
};
~~~

某层覆盖数量为 coverage 时：

~~~text
minGlobalSample = globalBeginSample + minOffset
maxGlobalSample = globalBeginSample + maxOffset
globalEndSample = globalBeginSample + coverage
~~~

如果继续保存 beginIndex、endIndex、minIndex、maxIndex，它们也必须明确表示 Global Sample Index，不能表示 Ring ordinal。

## 4. 丢包和连续区间

### 4.1 计算丢失数量不能等同于计算丢失波形

可以根据 sequence、timestamp 和固定采样率计算缺失采样数量：

~~~text
lostSamples
    = packetGlobalStart - expectedNextGlobalSample
~~~

但不能用插值或补零把缺失数据伪造成测量值。这样会污染 MinMax、掩盖毛刺，并使显示和导出产生错误语义。

### 4.2 GapRange

缺失范围单独记录：

~~~cpp
struct GapRange
{
    std::uint64_t beginGlobal;
    std::uint64_t endGlobal;
};
~~~

GapRange 用于：

- 把窗口拆成多个连续有效范围；
- 阻止 gap 前后折线连接；
- 显示丢包区域；
- 统计缺失采样数量；
- 验证 LOD 节点没有跨 gap。

### 4.3 LOD 是否必须保存 segmentId

不是必须。

如果满足以下条件，节点可以不保存 segmentId：

- 节点使用 Global Sample Index；
- gap 到来时结束各层未完成聚合；
- 新数据从新的 globalStartSample 重新聚合；
- 外部使用 GapRange 表达无效时间区间；
- 查询结果按连续范围分段返回。

例如旧连续区间只剩3个未聚合点，新数据从 global index 100 开始时，不能把旧3点和新1点组成 L1。旧尾部只能由 Raw 或低层查询返回。

### 4.4 不建议向 Raw 插入大量 NaN

小缺口可以用 NaN 占位，但长时间断流会产生大量无意义写入。当前“忽略部分 NaN”的聚合策略还可能让 gap 两侧有效值进入同一父节点。

更适合当前项目的方案是：

~~~text
推进 Global Sample Index
    + 记录 GapRange
    + 重置未完成聚合
    + 不伪造 Raw 数据
~~~

## 5. 线程和数据链路

### 5.1 排序后直接进入 LOD

目标链路：

~~~text
UdpParserPool
    -> PacketSequencer
    -> LodWorker
    -> DisplayLodStore
    -> MinMaxLod
~~~

PacketSequencer 继续只负责：

- 排序；
- 去重；
- 缺口判断；
- 推进期望序号。

它不构建 LOD。

### 5.2 为什么不让 UI 加锁直接查询

UI 持锁执行完整查询会同时阻塞界面和实时 append。推荐让 DisplayLodStore 由 LodWorker 单线程独占：

~~~text
UI 线程发送 DisplayRequest
    -> queued connection
LOD 工作线程生成 DisplayFrame
    -> queued connection
UI 线程绘制不可变 DisplayFrame
~~~

这样 RingBuffer 和 MinMaxLod 保持单写者，不需要让 UI 直接持有 Store 指针。

### 5.3 请求版本

DisplayRequest 和 DisplayFrame 至少携带：

- requestId：区分连续缩放和拖动产生的请求；
- generation：区分重新采集、reset 或数据源切换；
- begin/end time；
- 实际绘图区 pixelWidth；
- channelIds。

连续交互时只保留一个正在执行的查询和一个最新待查询请求。旧 requestId 或旧 generation 的结果直接丢弃。

## 6. 显示查询

### 6.1 原来查询模型的问题

下面的模型不够完整：

~~~text
时间窗口
    -> 一个连续索引区间
    -> 选择一个 LOD
    -> 返回该层节点
~~~

原因：

- 一个窗口可能跨越多个 gap；
- segment 或 gap 边界通常不与 4/16/64/256 对齐；
- 视口首尾可能只有部分聚合块；
- 只返回一个层级会漏掉未完成尾部；
- 从 RingBuffer 最旧位置全量扫描会让查询耗时随历史容量增长；
- LOD RingBuffer 节点序号不是时间坐标。

### 6.2 目标查询模型

~~~text
DisplayRequest 时间窗口
    -> 转换为 Global Sample Index 范围
    -> 按 GapRange 拆成连续范围
    -> 根据 visibleSamples / pixelWidth 选择起始 LOD
    -> 高层节点覆盖中间完整区域
    -> 低层或 Raw 补齐视口、像素桶和 gap 边界
    -> 每个像素桶输出 min/max
    -> 按真实采样顺序构造 key/value
    -> 返回有界 DisplayFrame
~~~

### 6.3 Raw 参考查询

优化查询之前先实现只扫描 Raw 的参考版本。所有 LOD 查询必须逐像素与 Raw 比较：

~~~text
lodMin(pixel) == rawMin(pixel)
lodMax(pixel) == rawMax(pixel)
~~~

Raw 查询也是随机测试、gap 边界测试和 RingBuffer 回绕测试的正确性基准。

### 6.4 输出点数

每个非空像素桶最多输出两个点。视口两侧允许少量连接边界点：

~~~text
renderVertexCount <= 2 * pixelWidth + 4
~~~

QCustomPlot 使用当前 DisplayFrame 整批 setData，不持续 addData 历史点。

## 7. 最终职责关系

| 模块 | 负责 | 不负责 |
|---|---|---|
| PacketSequencer | 包排序、去重、缺口判定 | LOD 和显示 key |
| MinMaxLod | 单通道 Raw/LOD 聚合和索引范围查询 | 8通道、UI、QCustomPlot |
| DisplayLodStore | 8通道、采样时钟、GapRange、窗口查询和 DisplayFrame | UDP 排序、UI 绘制 |
| LodWorker | Store 线程所有权、append/query 调度 | QCustomPlot 调用 |
| DataManager | 信号连接和生命周期 | LOD 算法和 key 构造 |
| QCustomPlotManager | 视口、刷新定时器、整帧绘制 | 历史数据存储和聚合 |

## 8. 当前阶段结论

1. MinMaxLod 不应单独承担8通道、时间、线程和 UI 职责；完整入口是 DisplayLodStore。
2. 排序后的数据直接进入 LOD 工作线程，DataManager 不保存第二份 LOD。
3. UI 不持锁查询内部 RingBuffer，而是异步请求不可变 DisplayFrame。
4. 固定采样率允许通过 Global Sample Index 恢复时间，不需要给每个值保存 timestamp。
5. 计算丢失采样数量可以简化时间模型，但不能计算或伪造丢失波形。
6. LOD 节点可以不保存 segmentId，但必须保存全局极值位置，并保证不跨 GapRange 聚合。
7. 查询必须按 gap 拆分、LOD 覆盖中间、低层补边，并用 Raw 参考实现验证。
8. QCustomPlot 的数据规模由 pixelWidth 决定，不能由累计接收时长决定。

## 9. 开源方案参考

- SigMF 使用 sample_start 表示存储位置，使用 global_index 表示设备全局采样位置，并用 global_index 跳跃表达丢样：<https://github.com/NSWC-Crane/SigMF/blob/master/sigmf-spec.md>
- UHD RX metadata 使用首样本时间和 out_of_sequence/overflow 表达传输缺失：<https://files.ettus.com/manual_archive/release_003_008_000/html/structuhd_1_1rx__metadata__t.html>
- GNU Radio Stream Tags 使用绝对 item offset；已知起点和采样率后，通过 t0 + N / sampleRate 恢复时间，丢包后用新 tag 重新同步：<https://wiki.gnuradio.org/index.php/Stream_Tags>
- RRDtool 使用固定时间槽、Round Robin Archive 和 UNKNOWN 处理缺失数据，说明有界环形多分辨率存储不能静默压缩时间缺口：<https://www.rrdtool.org/rrdtool/doc/rrdtool.en.html>
- tsdownsample 的 MinMax 查询返回原始数据索引，说明显示降采样不能只保留极值数值：<https://github.com/predict-idlab/tsdownsample>

## 10. 相关记录

- [[RingBuffer 与 MinMax LOD 环形数据问题记录]]
- [[显示端 数据优化算法]]
- [[显示窗口 实时显示与磁盘回放场景分离]]
- [[UDP 数据顺序控制]]

仓库阶段开发方案：

~~~text
D:/Codeing/QT/WaveScope/docs/display-lod-store-phased-development-plan.md
~~~
