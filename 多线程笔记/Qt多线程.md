# Qt 多线程

## 基础多线程 QThread

1. 最核心的操作 一个继承 QObject 的类执行  `worker->moveToThread(thread);` 把一个类放到线程中.
2. work需要实现的最小模板

   ```cpp
   class CaptureWorker : public QObject {
       Q_OBJECT
   // 为什么不写构造函数, 因为work 必须没有父节点 才能movetoThread
   // 如果内部需要初始化, 再处理初始化问题 这只是没什么用的最小例子
   public slots:
       void start(); //处理开始
       void stop();  // 处理停止
   signals:
       void finished(); // 通知 QThread ,已经结束
   };
   ```

3. 初始化的最小模板 把worker 挂到线程上,然后启动

   ```cpp
   #include <QThread>
   {
   	CaptureWorker* worker = new CaptureWorker();
       QThread *thread = new QThread(this);

       worker->moveToThread(thread);

       // 启动
       connect(thread,&QThread::started, worker,&CaptureWorker::start);

       // worker 执行完发出完成 线程停止
       connect(worker,&CaptureWorker::finished, thread,&QThread::quit);
       
       // 线程退出之后触发 worker的释放 
       connect(thread,&QThread::finished,worker,&QObject::deleteLater);
   	
   	// 启动线程
   	thread->start();
   }

   ```

4. 实际开发时候用到经验, 简单生命周期控制, 简单QPointer 使用

   ```cpp
   // 保存worker 和thread 才能控制
   // QPointer 对于继承QObject的类, 可以把释放的指针 转换为 nullptr 不会变成野指针
   // 从声明周期的角度触发, worker和thread 都是成员变量才能不被创建时随函数结束而释放
   struct WorkerThread{
       QPointer<CaptureWorker> worker;
       QPointer<QThread> thread;
   };
   // 在CaptureService 的成员函数中 存在
   QVector<WorkerThread> threadVec;

   void CaptureService::init()
   {
       CaptureWorker* worker = new CaptureWorker();
       QThread *thread = new QThread(this);

       worker->moveToThread(thread);

       // 启动
       connect(thread,&QThread::started, worker,&CaptureWorker::start);

       // worker 执行完发出完成 线程停止
       connect(worker,&CaptureWorker::finished, thread,&QThread::quit);
       
       // 线程退出之后触发 worker的释放  
   	// worker 被释放后, workerThread.worker == nullptr, 不会出现0x0000005c 的
       connect(thread,&QThread::finished,worker,&QObject::deleteLater);

       WorkerThread workerThread;
       workerThread.worker = worker;
       workerThread.thread = thread;

       threadVec.append(workerThread);
       thread->start();
   }
   ```

5. 加一点点完善 Server 控制 多个worker , 加id 控制

   ```cpp
   /// worker.cpp
   // 随着 thread ->start 触发
   void CaptureWorker::start()
   {
       static qint64 count = 0;
       m_timer = new QTimer();
       m_timer->setInterval(50);
       connect(m_timer,&QTimer::timeout,this,[=](){
           RawPacket pack;
           pack.id = count++;
           pack.timestamp = QDateTime::currentDateTime();
           emit packet(pack);
       });

       m_timer->start();
   }

   /// 通过service 触发
   void CaptureWorker::stop()
   {
       if (m_timer) {
           m_timer->stop();
       }

       emit finished();
   }
   ```

   ```cpp
   void CaptureService::createWorker()
   {
       CaptureWorker* worker = new CaptureWorker();
       QThread *thread = new QThread(this);
       worker->moveToThread(thread);
       connect(thread,&QThread::started, worker,&CaptureWorker::start);
       connect(worker,&CaptureWorker::finished, thread,&QThread::quit);
       connect(thread,&QThread::finished,worker,&QObject::deleteLater);
   	
       //设计 线程id  用来控制启动 和停止 qint64 workerCount = 0;
       qint64 workerId = workerCount ++ ;
       connect(thread, &QThread::finished,
           this, [this, workerId, thread]() { //[this, workerId, thread]() 这是赋值捕获, 类似 把上面局部变量的复制,放到lambda 中
           auto it = m_workers.find(workerId);     // 所以在停止线程 触发这个 lambda 时 能通过保存的id 释放线程,删除map资源
           if (it != m_workers.end() && it->thread == thread) {
               m_workers.erase(it);
           }
           thread->deleteLater();
       });
   	//QHash<qint64, WorkerThread>m_workers;
       m_workers.insert(workerId, {worker, thread});
       thread->start();
   }
   // 停止函数
   void CaptureService::stopWorker(qint64 workerId)
   {
       auto it = m_workers.find(workerId);
       if (it == m_workers.end() || !it->worker) {
           return;
       }
     ///在 worker 所在线程中异步执行 stop()
   	///当前线程调用 invokeMethod()
   	///→ Qt 向 worker 所属线程投递调用事件
   	///→ invokeMethod() 立即返回
   	///→ worker 线程的事件循环取出该事件
   	///→ 在 worker 线程中执行 stop()
       QMetaObject::invokeMethod(it->worker,
           &CaptureWorker::stop,
           Qt::QueuedConnection);

   }
   ```

6. 实现完上面的代码,你会发现你还是什么都做不了, 甚至把代码扔给ai, ai还会提示这段代码有很多问题. 这个时候我们要实现一个小的业务`多个线程采集数据, 放到统一放到界面显示` , 对于业务的第一步是干什么, 拆解需求->把实现需求转换成代码功能->设计结构->开始编码

   ```cpp
   多线程数据采集
   -> 处理多线程的构造数据
   	-> 统一处理多个线程采集出来的数据
   	-> 维护一个数据池或者根据不同类型 不同链路的统一管理的内存
   	-> 对于数据的 读写控制
   -> 界面显示
   	-> 对于可能的高速采集数据, UI的刷新限制, 我们不太可能写出哪种采集出来一条数据刷新整个页面
   		-> UI 界面定时刷新, 定时从数据池里面拿取数据
   		-> 一次性拿走多个数据 批量刷新
   -> 根据拆解 我们就要想, 这个共享数据 如何设计, ui界面如何知道有数据存在可以刷新,多个线程的数据如何统一
   -> 把问题扔给Ai, Ai会告诉你使用生产者消费者模式,而不是使用信号去跨模块通知.
   ```

   这个时候,引入 生产者消费者模式的数据机制, 去写一个处理内除数据的模块.

   ```cpp
   // 这是一个不太标准的 生产者消费者模式的结构
   template <typename T> // 表示模板 T 表示任意数据类型
   class BlockingVector
   {
   public:
       //插入一个数据, 也就是生产数据
       void push(T value)
       {
           // 加一个随着代码块结束的声明周期的锁
           QMutexLocker locker(&m_mutex);
           //执行操作
           m_vector.push_back(std::move(value));
       }
       //批量取出数据  也就是消费数据
       QVector<T> takeAll()
       {
           QVector<T> res;
           {
               QMutexLocker locker(&m_mutex);
               m_vector.swap(res);
           }
           return res;
       }
   private:
       QVector<T> m_vector;
       QMutex m_mutex;
   };
   // service
   // 需要实现的功能 保留BlockingVector 唯一实例, 把指针传给各个线程存放数据, 实现统一拿去数据的接口

   void CaptureService::createWorker()
   {
       CaptureWorker* worker = new CaptureWorker(&m_packetVector);
   	//....
   }
   QVector<RawPacket> CaptureService::takePackets()
   {
       QVector<RawPacket> res;
       res = m_packetVector.takeAll();

       return res;
   }
   // UI 前端 使用定时器 定时触发获取函数
   void PacketDataProcessor::processPendingPackets()
   {
       QVector<RawPacket> packets = m_service->takePackets();
       if (packets.isEmpty()) {
           return;
       }
   	//TODO
   }
   ```

7. 这个时候会发现, 这与ai 搜索出来的的生产者 消费者模式不太一样, 大概是下面这样, 生产者线程造出一个数据, 唤醒一个等待的消费者线程获取数据

   ```cpp
   template <typename T>
   class BlockingQueue
   {
   public:
       //插入一个数据
       void push(T value)
       {
            // 加一个随着代码块结束的声明周期的锁
           QMutexLocker locker(&m_mutex);
           //执行操作
           m_queue.enqueue(std::move(value));

           // 通知阻塞队列激活一个 等待线程
           m_condition.wakeOne();
       }
       // 拿出一个数据
       bool pop(T& value)
       {
           QMutexLocker locker(&m_mutex);
           while (m_queue.isEmpty() && m_running) {
               // 触发等待
               m_condition.wait(&m_mutex);
           }
           // 触发唤醒
           if(!m_running && m_queue.isEmpty()){
               return false;
           }
           value = std::move(m_queue.dequeue());
           return true;
       }
   ```

   为什么我们这样写, 一个最主要的情况,我们当前的软件要求 数据只有一个消费方,也就是只给UI显示没有别的用途, 此时消费者的等待是没有必要的,数据就放在哪,每个周期按时获取就好了, 对于未来的多生产<->多消费者显示是需要更复杂或者更有巧思的结构去做的
