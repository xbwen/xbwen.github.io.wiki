公司为了拓展物联网业务打算使用ActiveMQ+MQTT

具体的性能如何，做个简单的测试

### 测试环境：

JDK 8

ActiveMQ 5.13.1

Paho 1.0.2

### 测试过程

单连接的发布者单线程

1万条消息：39693MS

单连接的发布者10个线程

1万条消息：28636MS

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |