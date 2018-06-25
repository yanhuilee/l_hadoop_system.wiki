```
<property>
    <name>hive.metastore.uris</name>
    <value>thrift://hh:9003</value>
</property>
<property>
  	<name>javax.jdo.option.ConnectionURL</name>
  	<value>jdbc:mysql://spark1:3306/hive_metadata?createDatabaseIfNotExist=true</value>
</property>
<property>
  	<name>javax.jdo.option.ConnectionDriverName</name>
 	 <value>com.mysql.jdbc.Driver</value>
</property>
<property>
  	<name>javax.jdo.option.ConnectionUserName</name>
  <value>hive</value>
</property>
<property>
  	<name>javax.jdo.option.ConnectionPassword</name>
  	<value>hive</value>
</property>
```

##### hive-env.sh
```
vi /usr/local/hive/bin/hive-config.sh
export JAVA_HOME=/usr/java/latest
export HIVE_HOME=/usr/local/hive
export HADOOP_HOME=/usr/local/hadoop
```

##### hive-log4j.properties
