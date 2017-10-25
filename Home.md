# What is Pike

Pike是Storm上的一个SQL解决方案，就像Hive之于Hadoop，它能够将SQL语句翻译成Storm Topology, 支持从Kafka、RabbitMQ、本地文件等数据源读取数据，根据SQL语义进行实时统计，支持跳动窗口、滑动窗口和累计窗口三种[窗口](https://github.com/PPTV/Pike/wiki/window)语义，并将结果保存到不同的目的地，比如SQL Server、MySQL、HDFS、HBase、Redis等,同时提供API方便自定义数据源和目的地。Storm本身没有提供SQL接口，在进行实时统计时，基于Storm原生API进行编程是极其繁琐和易于出错，门槛高，效率低下，对此，Pike根据SQL语义自动构建topology，快速满足经常变化地实时数据需求。

# Pike SQL语法

    SET PikeOption

    WITHPERIOD PeriodExpression

    SELECT [TOP number] 

    [DISTINCT] select_expr, select_expr, ...

    FROM table_reference

    [WHERE where_condition]

    [GROUP BY col_list]

    [ORDER BY col_list]

    PeriodExpression: digital_num s|m|h

# UDF

pike实现了一些通用的UDF，比如[类型转换](https://github.com/PPTV/Pike/wiki/udf#类型转换)、[字符串操作](https://github.com/PPTV/Pike/wiki/udf#字符串)、[数学计算](https://github.com/PPTV/Pike/wiki/udf#数学)等，用户也可方便实现自己的UDF;同时，pike同样实现了基于[窗口](https://github.com/PPTV/Pike/wiki/window)进行统计的UDAF,比如[count/sum/max/min/avg](https://github.com/PPTV/Pike/wiki/udf#builtinaggregator), 这些聚合函数也支持distinct计算；针对[count distinct](https://github.com/PPTV/Pike/wiki/count),实现了基于[hashmap、linercount、loglogadaptivecount、hyperloglogcount](https://github.com/PPTV/Pike/wiki/udf#builtinaggregator)的去重统计;针对[滑动窗口](https://github.com/PPTV/Pike/wiki/window#滑动窗口)和[累计窗口](https://github.com/PPTV/Pike/wiki/window#累计窗口)语义，实现了move/accumulate函数，配合UDAF,可方便进行各种聚合统计。

- [UDF 列表](https://github.com/PPTV/Pike/wiki/udf)

# How it works?

Pike的SQL语法解析部分是基于[JSqlParser](https://github.com/PPTV/Pike-JSqlParser/tree/pike-jsqlparser-0.9), pike SQL对标准SQL进行了简单扩展，添加了支持实时统计[窗口](https://github.com/PPTV/Pike/wiki/window)的语法，解析生成逻辑执行计划后，基于storm trident生成物理执行计划。

# Usage

pike提供了两种使用方式:

- [CLI](https://github.com/PPTV/Pike/wiki/cli)

- [API](https://github.com/PPTV/Pike/wiki/api)

# Installation&Configuration

   [安装步骤](https://github.com/PPTV/Pike/wiki/Installation)

   [配置](https://github.com/PPTV/Pike/wiki/Configuration)      

# ToDo
 
   优化sql产生topology spout的实现，目前spout的并行度只能是1,调整spout并行度无任务作用，因此spout可能是整个topology的性能瓶颈