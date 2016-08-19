#PseudoFunction

|函数         |说明   |
|-------------| -----|
|if(condition, true_expression,false_expression)|if表达式|
|output(constant_expression)|输出常量或常量表达式结果|
|OUTPUTCTX()|必须在output内，输出当前时间|
|move(period, aggregate_expression)|滑动窗口聚合最近period周期内数据|
|accumulate(period, aggregate_expression)|在period周期内累计聚合数据|

#BuiltinAggregator

|函数         |说明   |
|-------------| -----|
|count|计数|
|sum|求和|
|max|求最大值|
|min|求最小值|
|avg|求平均值|
|LinearCount||
|LinearCountEx||
|LoglogAdaptiveCount||

#BuiltinFunction

|函数         |说明   |
|-------------| -----|
|Convert(constant_expression, expression)|将expression结果转换成与constant_expression相同的类型|
|Boolean(expression)|将expression结果转换成boolea类型|
|Boolean(expression)|将expression结果转换成boolea类型|
|Boolean(expression)|将expression结果转换成boolea类型|
|Boolean(expression)|将expression结果转换成boolea类型|
|Boolean(expression)|将expression结果转换成boolea类型|
