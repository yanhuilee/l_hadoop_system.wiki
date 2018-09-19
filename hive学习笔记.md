> 基于 Hadoop 的数据仓库工具，将结构化的数据文件映射为数据库表

> 维护人员：**Lee**  
> 创建时间：2018-06-15

#### 组件
- 用户接口：Shell客户端、JDBC、ODBC、web接口
- 元数据库：定义在Hive中的表结构信息，mysql
- 解析器：将hql语句转换为mr代码
- 由hdfs组成的数据存储容器

```
# 联合类型
UNIONTYPE<int, double, array<string>, struct<a:int,b:string>>
```
<img src="/yanhuilee/l_hadoop_system/wiki/images/002/1-Hivejaigou.jpg" alt="1-Hive架构" />

#### 工作原理
<img src="/yanhuilee/l_hadoop_system/wiki/images/002/1-Hivegongzuoyuanli.jpg" alt="1-Hive工作原理" />

#### 服务
cli、thrift服务、metastore服务

#### shell 命令
```
show describe explain
```

#### 数据类型
- int, varchar, date, decimal
- array<data_type>
- MAP<primitive_type, data_type>
- STRUCT(一组字段，类型任意)

##### 外部表 （external table）
被external修饰的为外部表，只删除元数据，不删文件夹

区别：
- 内部表数据由Hive自身管理，外部表数据由HDFS管理
- 内部表数据存储的位置是hive.metastore.warehouse.dir（默认：/user/hive/warehouse），外部表数据的存储位置由自己制定
- 删除内部表会直接删除元数据（metadata）及存储数据；删除外部表仅仅会删除元数据，HDFS上的文件并不会被删除
- 对内部表的修改会将修改直接同步给元数据，而对外部表的表结构和分区进行修改，则需要修复（MSCK REPAIR TABLE table_name;）

一个管理表，多个外部表

##### 分区表：提高查询效率

```shell
# 创建一个分区表，分区的单位时dt和国家名
hive> create table logs(ts bigint, line string)
    > partitioned by (dt String,country string);
# 接下来我们创建要给分区
hive> load data local inpath '/file1' into table logs
    > partition (dt='2001-01-01',country='GB')
```

#### 内置函数：
```
select * over (partition by dept_no order by sal) as max_a from emp;
```
```
round(double a)	// 返回BIGINT最近的double值
floor(double a)	// 返回最大BIGINT值等于或小于double
ceil(double a)	// 返回最小BIGINT值等于或大于double
rand(int seed)	// 返回一个随机数
concat(string A, string B,...)
substr(string A, int start)

trim(string A)
size()

to_date("1970-01-01 00:00:00") = "1970-01-01"
get_json_object()
```

#### 数据导入导出
`load data ... into ...`
