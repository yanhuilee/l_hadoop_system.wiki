> 维护人员：**Lee**  
> 创建时间：2018-06-15
基于 Hadoop 的数据仓库工具，将结构化的数据文件映射为数据库表

#### 组件
- 用户接口：Shell客户端、JDBC、ODBC、web接口
- 元数据库：定义在Hive中的表结构信息
- 解析器：将hql语句转换为mr代码
- 由hdfs组成的数据存储容器
```
# 联合类型
UNIONTYPE<int, double, array<string>, struct<a:int,b:string>>
```

#### 服务
cli、thrift服务、metastore服务

#### shell 命令
```
show describe explain
```

#### 复杂类型
- ARRAY(一组有序数组，类型必须一致) - MAP(无序键值对，键值内部字段类型必须相同，而且要求key的类型为基本数据类型)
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

```
// 创建一个分区表，分区的单位时dt和国家名
hive> create table logs(ts bigint,line string)
    > partitioned by (dt String,country string);
// 接下来我们创建要给分区
hive> load data local inpath '/file1' into table logs
    > partition (dt='2001-01-01',country='GB')
```

#### 内置函数：

分析函数和窗口函数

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

to_date("1970-01-01 00:00:00") = "1970-01-01"
```

#### HiveQL

#### 数据导入导出
