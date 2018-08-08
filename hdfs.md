
#### NameNode
- 元数据/命名空间持久化 fsimage 与 edits
- 格式化 创建 fsimage 文件，存储 fsimage 信息；创建 edits 文件
- 启动过程：加载 fsimage 和 edits 文件，生成新的fsimage 和 edits 文件，等待 DataNode 注册与发送 Block Report

##### NameNode 元数据管理机制

记录着整个HDFS系统的元数据，最后要保存到文件中

Namenode还要承受巨大的访问量，client读写文件时都需要请求namenode，读写文件时都要修改元数据。

为了提高效率，namenode便将元数据加载到内存中，每次修改时，直接修改内存，同时记录操作日志。

这样，namenode对数据的管理就涉及到了3种存储形式：

内存数据
元数据文件
操作日志文件

##### secondnamenode
secondnamenode会定期从namenode中下载元数据文件和操作日志，进行整合，形成新的数据文件，然后传回namenode，并替换掉之前的旧文件。


#### fs命令
<img src="/yanhuilee/l_hadoop_system/wiki/images//001/01-01.png" />
