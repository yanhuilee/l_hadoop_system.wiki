##### 数据模型 namespace
- table
- rowkey 行键
- column family 列族：相同属性的列
    - 一个列族中所有列成员，有关相同前缀
- timestamp 版本

##### shell 操作
```
dfs
dfsadmin namenode
```

```
list [tablename]
describe 'tablename'

put 'tablename', 'rowkey', '列簇名:列名', 'value'
get 'tablename', 'rowkey', '列簇名:列名'

// 查询其一范围数据
scan 'tablename', {columns => ['列簇名:列名1', '列簇名:列名2']}
scan 'tablename', {startrow => '100010'}

del 'tablename', 'rowkey', '列簇:列名'
```

#### master regionserver

#### API
```
Configuration
Htble
```
