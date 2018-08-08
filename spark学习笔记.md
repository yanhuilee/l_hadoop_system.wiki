#### mr 缺点
- shuffle机制 慢 磁盘 排序
- 框架：复杂任务需要构建多个job
- IO瓶颈

#### 基于内存的分布式计算框架 -- 执行引擎
结构化流式处理

```
core
sql
streaming
mlib
graphx
```

##### local
scala hdfs spark-env.sh

#### RDD 弹性分布式数据集

pyspark
Accumulator
DataFrame
