##### zoo.cfg
修改：dataDir=/usr/local/zk/data

```
server.0=sparkproject1:2888:3888
server.1=sparkproject2:2888:3888
server.2=sparkproject3:2888:3888
```

##### myid
0
1
2

```
zkServer.sh start
zkServer.sh status leader follower2
jps QuromPeerMain
```
