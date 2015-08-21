Redis的Pub/Sub功能，简单易用，可以作为轻量级的MQ来使用。Redis官方文档的介绍是：Redis is a fast and stable Publish/Subscribe messaging system! 

具体的性能如何？我们做个试验来测试。

### 测试环境：

JDK 6

Redis 2.8.21

Jedis 2.7.3

bugu-redis 1.2

### 测试方法：

发布者：模拟10个线程，每个线程连续发送1千条消息。代码在这里：[PublisherTest](https://github.com/xbwen/bugu-redis/blob/master/src/test/java/com/bugull/redis/performance/PublisherTest.java)

订阅者：一个订阅者，接收这1万条消息，计算出所消耗的时间。代码在这里：[SubscriberTest](https://github.com/xbwen/bugu-redis/blob/master/src/test/java/com/bugull/redis/performance/SubscriberTest.java)

根据上述代码，分别测试1万、2万、3万条消息所需要的时间，每种情况分别执行3次。

### 测试结果：

1万条消息：512ms， 480ms， 513ms

2万条消息：825ms， 837ms， 871ms

3万条消息：1076ms， 1058ms， 1027ms

### 下一步

下一步，我们计划升级系统，在新的环境中进行测试，包括：JDK8，Redis3.0，Jedis3.0等。不出意外，性能表现会更好。