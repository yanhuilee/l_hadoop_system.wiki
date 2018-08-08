##### zoo.cfg

```
dataDir=/usr/local/zookeeper-3.4.5/data
dataLogDir=/usr/local/zookeeper-3.4.5/logs

server.0=sparkproject1:2888:3888
server.1=sparkproject2:2888:3888
server.2=sparkproject3:2888:3888
```

##### zookeeper-3.4.5/data/myid
0
1
2

```shell
/usr/local/zookeeper-3.4.5/bin/zkServer.sh start
/usr/local/zookeeper-3.4.5/bin/zkServer.sh status # leader follower2
jps # QuromPeerMain
```
