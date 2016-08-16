pike的配置在$PIKE_CONF_DIR下，主要配置参数在pike.yaml中, pike配置参数主要包含数据源及数据输出两大类，此外，也可以配置storm相关参数，用户自定义相关参数也可配置其中，pike在启动时会读取所有配置，作为生成的topology实例的配置。

##数据源配置
数据源需要配置数据源表结构以及使用的Spout,以下前两个选项是必须配置的

|配置项         |说明   |
|------------- | -----:|
|pike.metadata.provider.class|提供元数据的类，实现com.pplive.pike.metadata.MetaDataProvider接口|
|pike.spout.generator.class|产生PikeBatchSpout，实现com.pplive.pike.generator.ISpoutGenerator接口|
|pike.output.first_period_output|是否统计第一个窗口的数据|

在com.pplive.pike.generator包中pike提供了LocalTextFileSpoutGenerator产生TextFileSpout，KafkaSpoutGenerator产生KafkaSpout

###TextFileSpout
TextFileSpout一般用于本地调试，只有一个提供数据文件的配置

|配置项         |说明   |
|------------- |------:|
|pike.spout.local.textfile|TextFileSpout读取的本地文件路径|

###KafkaSpout

|配置项         |说明   |
|------------- |------:|
|pike.spout.kafka.zookeeper.servers|连接kafka的zk地址|
|pike.spout.kafka.zookeeper.session.timeout.ms|连接zk的超时时间|
|pike.spout.kafka.data.charset|数据源编码格式，默认UTF-8|
|pike.spout.kafka.data.field_separator|数据源分隔符，默认'\t'|
|pike.spout.kafka.print_queuedata|是否打印queue中原始数据，方便调试|
|pike.spout.kafka.print_emitdata|是否打印解析后即将传送给下游的数据，方便调试|
|pike.spout.kafka.data.timeout.milliseconds|kafka消费者timeout时间|
|pike.spout.kafka.check_topologyself_killed|检查topology是否有效|
|pike.spout.kafka.check_killed.interval_seconds|检查topology的时间间隔|



##数据输出配置

###HdfsOutput

###JdbcOutput

###SQLServerOutput

###HBaseOutput

