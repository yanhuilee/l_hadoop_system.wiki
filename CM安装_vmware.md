##### 设置手机热点：
192.168.72.131 cm1
192.168.72.132 cm2
192.168.72.133 cm3

##### root用户：
- jdk:
- 主节点：mysql
/usr/share/java/mysql-connector-java.jar

```
create user 'temp'@'%' identified by 'temp';  //scm
grant all on *.* to 'temp'@'%' with grant option;
flush privileges;

sudo /usr/share/cmf/schema/scm_prepare_database.sh mysql -h localhost -utemp -ptemp --scm-host localhost scm scm scm
sudo /usr/share/cmf/schema/scm_prepare_database.sh mysql scm scm scm
```

http://archive.cloudera.com/cm5/redhat/6/x86_64/cm/5/RPMS/x86_64/

yum --nogpgcheck localinstall cloudera-manager-daemons 三
yum --nogpgcheck localinstall cloudera-manager-server 主
yum --nogpgcheck localinstall cloudera-manager-agent 三

所有节点：
useradd --system --home=/opt/cm-5.14.2/run/cloudera-scm-server --shell=/bin/false --comment "Cloudera SCM User" cloudera-scm

sudo service cloudera-manager-server start
