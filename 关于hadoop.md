关于Hadoop,你至少需要搞清楚以下是什么：
MapReduce、HDFS
NameNode、DataNode
JobTracker、TaskTracker
Yarn、ResourceManager、NodeManager

#### 环境准备
准备四台虚拟机
```
192.168.xx.xx hadoop0 主机
192.168.xx.xx hadoop1
192.168.xx.xx hadoop2
192.168.xx.xx hadoop3
```

创建用户(root用户)
```
1.	添加用户 useradd hadoop
2.	设置用户密码 passwd hadoop

给用户赋予使用sudo命令的权限：
3.	chmod u+w /etc/sudoers
4.	vim /etc/sudoers
5.	加上一行hadoop ALL=(ALL) ALL
6.	chmod u-w /etc/sudoers
```

更改IP，关闭防火墙，检查虚拟机之间和主机能否 ping 通

修改主机名（root用户）
```
1. 修改主机名 /etc/sysconfig/network
    networking=yes
    hostname=hadoop0

2.  添加主机名和IP映射：/etc/hosts
    ip hadoop0
    127.0.0.1 localhost.hadoop0

service network restart 重启网卡
```

ssh 免密登录（hadoop用户）
```
# hadoop0
1. 生成ssh秘钥：ssh-keygen -t rsa  一路回车
2. 将公钥发送给其他服务器
    ssh-copy-id hadoop@hadoop1
    ssh-copy-id hadoop@hadoop2
    ssh-copy-id hadoop@hadoop3
3. 在hadoop1上，验证能否连通：ssh hadoop@hadoop0
4. 结束 ssh ：exit
5. 其他机器同样配置一遍
```
**注意** ：如果ssh连接不通，出现错误，注意权限： ~/
```
.ssh 700
authorized_keys 644
id_rsa 600
```

本地 Yum 源和jdk
