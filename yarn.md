> 资源管理系统：资源调度和隔离。资源调度由 ResourceManager 完成，资源隔离由各个 NodeManager 实现。

ResourceManager 将某个 NodeManager 上资源分配给任务（就是所谓的“资源调度”）后，NodeManager 需按时要求为任务提供相应的资源，甚至保证这些资源应具有独立性，为任务运行提供基础的保证，就是所谓的资源隔离。

#### ResourceManager

> 全局资源处理器（整个集群只有一个），负责集群资源的统一管理和调度分配

- 处理客户端请求
- 启动/监控ApplicationMaster
- 监控NodeManager
- 资源分配与调度

#### NodeManager

- 单节点资源管理和任务管理
- 处理来自ResourceManager的命令
- 处理来自ApplicationMaster的命令
- 定时向RM汇报本节点上资源使用情况和各个Container运行状态

#### ApplicationMaster

> 管理在YARN 运行的应用程序的每个实例；负责协调来自ResourceManager的资源，通过NodeManager监控容器的执行和资源使用

- 数据切分
- 为应用程序申请资源，并进一步分配给内部任务
- 任务监控与容错

#### Container

> YARN 中的资源抽象，封装某个节点上多维度资源，如内存、CPU、磁盘、网络等。当AM 向 RM 申请资源时， RM 向 AM 返回的资源便是用 Container 表示的

YARN 会为每个任务分配一个 Container，且该任务只能使用该Container 中描述的资源
