# RingBuffer 与 MinMax LOD 环形数据问题记录

## 1. 记录目的

本文记录 WaveScope 实时显示缓存中，RingBuffer 与多级 MinMax LOD 联动构建时出现的环形回绕问题，以及当前采用的修复模型和测试结果。

本文只讨论显示数据缓存：

- RingBuffer 只服务于 MinMaxLod；
- 缓存被覆盖的数据不可恢复；
- 录制、导出和完整历史回放不能依赖该缓存；
- 当前聚合分支因子为 4；
- lod1、lod2、lod3、lod4 分别覆盖 4、16、64、256 个原始采样点。

## 2. 原始问题

### 2.1 把 size 当成累计写入数量

线性容器可以使用以下方式推导下一组数据：

~~~cpp
begin = lod.size() * 4;
~~~

但环形缓冲区写满后，size 固定为容量，不再增长。

例如原始缓存容量为 100000：

~~~text
raw.size()  = 100000
lod1.size() = 25000
begin       = 100000
~~~

继续写入时，raw.size 和 lod1.size 都不会继续增长，因此算法会一直认为没有新的完整分组，LOD 构建停止。

结论：

> 环形缓冲区的当前元素数量不能表示历史累计写入位置。

### 2.2 混淆三种索引

环形数据中存在三种不同的索引：

| 索引 | 含义 |
|---|---|
| 物理槽位 | 数据在底层数组中的位置 |
| 逻辑偏移 | 相对当前最旧元素的偏移 |
| 绝对样本索引 | 从本次数据代次开始单调递增的样本编号 |

回绕后，逻辑偏移 0 表示当前最旧的保留元素，不再表示绝对样本 0。

如果 MinMaxNode 的 beginIndex、minIndex 和 maxIndex 使用逻辑偏移，就会在回绕后指向错误的采样点。因此 LOD 节点必须保存绝对样本索引，而不是环形槽位。

### 2.3 整批写入后再构建 LOD

如果先把整个批次写入 raw 环形缓存，再处理尚未完成的 LOD 分组，本批次可能先覆盖构建该分组所需的旧数据。

例如容量为 8：

~~~text
写入前保留：0 1 2 3 4 5
新批次：    6 7 8 9
写入后保留：2 3 4 5 6 7 8 9
~~~

当前修复采用逐样本推进：

~~~text
写入一个 raw 样本
    -> 尝试完成 lod1
    -> 尝试完成 lod2
    -> 尝试完成 lod3
    -> 尝试完成 lod4
~~~

这样不会让一个大批次先覆盖尚未参与聚合的数据。

### 2.4 各级 LOD 没有独立消费位置

不同层级消费不同类型的子节点：

~~~text
raw  --每4个样本--> lod1
lod1 --每4个节点--> lod2
lod2 --每4个节点--> lod3
lod3 --每4个节点--> lod4
~~~

不能统一使用 parents.size 乘以 4 推导消费位置。每一级都需要自己的绝对消费游标。

## 3. RingBuffer 正确状态模型

专用 RingBuffer 维护以下状态：

~~~cpp
int m_writeIndex;               // 下一个物理写入槽位
int m_size;                     // 当前保留元素数
int m_maxsize;                  // 环形容量
std::uint64_t m_totalWritten;   // 累计写入数，也是下一个绝对索引
~~~

最旧和下一个绝对索引：

~~~cpp
oldestAbsoluteIndex = m_totalWritten - m_size;
nextAbsoluteIndex   = m_totalWritten;
~~~

有效绝对索引区间：

~~~text
[oldestAbsoluteIndex, nextAbsoluteIndex)
~~~

结束位置是开区间，index 等于 nextAbsoluteIndex 时不属于已有数据。

### 3.1 绝对索引映射到物理槽位

当前最旧元素的物理槽位：

~~~cpp
oldestPhysical =
    (m_writeIndex - m_size + m_maxsize) % m_maxsize;
~~~

目标绝对索引相对最旧元素的逻辑偏移：

~~~cpp
logicalOffset = index - oldestAbsoluteIndex;
~~~

最终物理槽位：

~~~cpp
physicalIndex =
    (oldestPhysical + logicalOffset) % m_maxsize;
~~~

访问前必须满足：

~~~cpp
index >= oldestAbsoluteIndex &&
index < nextAbsoluteIndex
~~~

### 3.2 容量重置语义

setMaxSize 表示开始一个新的空缓存代次，因此同步重置：

- m_writeIndex；
- m_size；
- m_totalWritten；
- 底层存储容量。

MinMaxLod 的 setCapacity 还必须同步清空全部 LOD，并重置各级消费游标。

## 4. MinMaxLod 联动构建模型

### 4.1 可配置层级和统一容器

固定的 lod1、lod2、lod3、lod4 成员已经改为：

~~~cpp
enum class LOD_Level : std::uint8_t
{
    L1 = 1,
    L2,
    L3,
    L4
};

RingBuffer<float> m_raw;
std::vector<RingBuffer<MinMaxNode>> m_lods;
std::vector<std::uint64_t> m_nextChild;
LOD_Level m_maxLevel;
~~~

构造函数通过 maxLevel 决定实际创建多少级：

~~~cpp
MinMaxLod lod2Only(100000, LOD_Level::L2);
MinMaxLod allLevels(100000, LOD_Level::L4);
~~~

m_lods 的下标 0 对应 LOD1，下标 1 对应 LOD2。raw 仍然使用 RingBuffer<float>，输入批次仍然可以使用 std::vector<float>，但不能用无界 vector 代替长期 raw 显示缓存。

### 4.2 统一消费游标

m_nextChild 与 m_lods 长度相同：

~~~text
m_nextChild[0]：raw  -> LOD1
m_nextChild[1]：LOD1 -> LOD2
m_nextChild[2]：LOD2 -> LOD3
m_nextChild[3]：LOD3 -> LOD4
~~~

每个元素表示“下一个尚未被对应父级消费的子节点绝对索引”。

每成功生成一个父节点，对应元素推进 4：

~~~cpp
m_nextChild[level] += 4;
~~~

这样不再需要四个固定名称的成员变量，增加或减少层数也不需要复制更新代码。

### 4.3 LOD1 构建条件

以下条件成立时，可以构建一个 LOD1 节点：

~~~cpp
m_nextChild[0] + 4 <= m_raw.nextAbsoluteIndex()
~~~

读取连续四个绝对样本，生成节点：

~~~text
beginIndex = begin
endIndex   = begin + 4
minValue   = 四点最小值
minIndex   = 最小值对应的绝对样本索引
maxValue   = 四点最大值
maxIndex   = 最大值对应的绝对样本索引
~~~

生成后推进：

~~~cpp
m_nextChild[0] += 4;
~~~

### 4.4 父级节点构建

每四个连续子节点构造一个父节点。

addData 在每次写入 raw 样本后先调用 updateFirstLevel，然后循环调用 updateParentLevel：

~~~cpp
m_raw.push(value);
updateFirstLevel();

for (std::size_t level = 1;
     level < m_lods.size();
     ++level) {
    updateParentLevel(level);
}
~~~

父节点的原始采样覆盖范围来自首尾子节点：

~~~cpp
parent.beginIndex = child0.beginIndex;
parent.endIndex   = child3.endIndex;
~~~

父节点的极值从四个子节点继续聚合。minIndex 和 maxIndex 必须传递对应子节点保存的原始绝对样本索引，不能改成 LOD 节点序号。

## 5. 回绕处理原则

### 5.1 被覆盖的数据不能读取

任何读取都必须先确认：

~~~cpp
buffer.contains(index)
~~~

若消费游标已经落在最旧保留索引之前，说明所需子节点已经被覆盖。

当前防御策略是将消费游标推进到不早于最旧保留索引的下一个四点边界：

~~~text
next = alignToGroup(oldestAbsoluteIndex)
~~~

这只能跳过已无法恢复的数据，不能伪造原始采样。正常实时路径通过逐样本构建，消费游标不应落后到被覆盖区间。

### 5.2 LOD 容量比例

各层容量不应全部等于 raw 容量：

~~~text
raw  = N
lod1 = ceil(N / 4)   + 边界余量
lod2 = ceil(N / 16)  + 边界余量
lod3 = ceil(N / 64)  + 边界余量
lod4 = ceil(N / 256) + 边界余量
~~~

边界余量用于处理尚未完全对齐的首尾分组，同时每级至少保留四个子节点，以保证能够向上一级传播。

容量在 MinMaxLod 初始化时通过一个循环统一计算。每一级都直接基于初始 rawCapacity 和累计覆盖倍数计算，而不是基于上一层已经加过边界余量的容量继续计算：

~~~cpp
int coverage = 1;

for (std::size_t level = 0;
     level < levelCount;
     ++level) {
    coverage *= 4;

    const int capacity = std::max(
        (rawCapacity + coverage - 1) / coverage + 2,
        4);

    m_lods.emplace_back(capacity);
}
~~~

因此不再需要 validCapacity 和 levelCapacity 两个静态辅助函数。容量合法性只在构造和 setCapacity 的入口检查。

## 6. 极值和异常浮点策略

### 6.1 相同极值

当一个分组内存在相同最小值或最大值时，保留时间顺序更早的索引。

~~~text
输入：2, 1, 1, 2
minIndex = 1
maxIndex = 0
~~~

这样多次聚合后索引仍然稳定。

### 6.2 NaN

当前策略：

- 分组内只有部分值是 NaN 时，忽略这些 NaN，在有效值中计算极值；
- 整组均为 NaN 时，输出 NaN，并保留该组最早索引；
- 正负无穷按照正常浮点比较参与极值计算。

该策略后续需要与绘图断线语义保持一致。

## 7. 专项测试

测试目标：

~~~text
WaveScopeMinMaxLodTest
~~~

测试文件：

~~~text
tests/min_max_lod_test.cpp
~~~

### 7.1 RingBuffer 回绕

- 容量为 4，连续写入 0 到 5；
- 验证只保留绝对索引区间 [2,6)；
- 验证逻辑顺序为 2、3、4、5；
- 验证绝对索引访问与物理回绕一致；
- 验证容量重置后索引从 0 重新开始。

### 7.2 跨批次聚合

输入拆分为：

~~~text
第一批：3 个点
第二批：61 个点
~~~

累计 64 点后验证：

~~~text
lod1 = 16 个节点
lod2 = 4 个节点
lod3 = 1 个节点
lod4 = 0 个节点
~~~

同时验证 LOD3 节点覆盖 [0,64)，极值索引仍指向原始样本。

### 7.3 多次回绕

raw 容量设置为 32，连续写入 512 点。

验证：

~~~text
raw 保留范围  = [480,512)
lod1 累计生成 = 128
lod2 累计生成 = 32
lod3 累计生成 = 8
lod4 累计生成 = 2
~~~

最新 LOD4 节点覆盖 [256,512)。这证明多次回绕后各级 LOD 仍持续生成，没有在容量写满后停止。

### 7.4 其他覆盖

- 相同极值保留较早索引；
- 部分 NaN；
- 全部 NaN；
- 各级容量比例；
- setCapacity 后 raw、LOD 和消费游标同步重置；
- 使用 LOD_Level::L2 初始化时只创建两级；
- 可配置层数下自动传播不会访问未创建的更高层。

## 8. 验证结果

验证环境：

~~~text
Visual Studio 2022
MSVC x64
C++17
Debug
~~~

CTest 结果：

~~~text
1/1 Test #1: WaveScopeMinMaxLodTest ... Passed
100% tests passed, 0 tests failed
~~~

测试程序：

~~~text
D:/Codeing/QT/WaveScope/bin/debug/WaveScopeMinMaxLodTest.exe
~~~

WaveScope 主程序的完整 Debug 构建仍被当时正在修改的 UI 信号/槽代码阻断，但 RingBuffer、MinMaxLod 和独立测试目标均已由 MSVC 成功编译，专项测试通过。

## 9. 尚未完成的边界

已经完成：

- raw 环形写入；
- 绝对索引到物理槽位的映射；
- LOD1 到 LOD4 增量构建；
- 使用 vector 统一保存全部 LOD 层；
- 使用 LOD_Level 控制实际层数；
- 使用 vector 统一保存各级消费游标；
- 跨批次补齐；
- 多次回绕后持续聚合；
- 极值索引传播；
- 容量重置和专项测试。

尚未完成：

- MinMaxLod 的 getData 时间区间查询；
- 根据视口宽度选择 LOD；
- 构造最终显示 keys 和 values；
- 将丢包、采样率变化和停止后重启转换为新的 segmentId；
- 不同 segmentId 之间禁止聚合和连线；
- 与 DisplayLodStore 的完整查询链路。

这些内容不应因为 LOD 构建测试通过而被视为已经实现。

## 10. 核心结论

环形 LOD 的关键不是下标取模本身，而是严格区分：

~~~text
当前保留数量
物理槽位
逻辑偏移
累计写入数量
绝对样本索引
各级子节点消费位置
~~~

正确模型：

~~~text
RingBuffer 负责有限容量和绝对索引映射
MinMaxLod 负责各级独立消费游标和增量聚合
显示查询只访问当前仍然有效的绝对索引区间
~~~

只把 std::vector 替换成环形容器，而继续使用 size 乘以 4 推导累计位置，不能得到正确的环形 LOD。
