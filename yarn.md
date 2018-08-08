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

#### YARN工作流程 
1、用户向YARN中提交应用程序，其中包括ApplicationMaster程序、启动ApplicationMaster命令、用户程序等
2、resourceManager为该应用程序分配第一个container，并与对应的nodeManager通信，要求它在这个container中启动应用程序的ApplicationMaster
3、ApplicationMaster首先向ResourceManager注册，这样用户可以直接通过ResourceManager查看应用程序的运行状态，然后它将为各个任务申请资源，并监控它的运行状态，直到运行结束，即重复4~7
4、ApplicationMaster采用轮询的方式通过RPC协议向resourceManager申请和领取资源
5、一旦ApplicationMaster申请到资源后，便与对应的Nodemanager通信，要求它启动任务。
6、NodeManager为任务设置好运行环境(包括环境变量、JAR包、二进制程序等)后，将任务启动命令写到一个脚本中，并通过运行该脚本启动任务
7、各个任务通过某个RPC协议向ApplicationMaster汇报自己的状态和进度，以让ApplicationMaster随时掌握各个任务的运行状态，从而可以在任务失败时重新启动任务。在应用程序运行过程中，用户可随时通过RPC向ApplicationMaster查询应用程序的当前运行状态
8、应用程序运行完成后，ApplicationMaster向resourceManager注销并关闭自己
