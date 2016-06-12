公司为了拓展物联网业务打算使用ActiveMQ+MQTT

具体的性能如何，做个简单的测试

### 测试环境：

JDK 8

ActiveMQ 5.13.1

Paho 1.0.2

### 测试过程

单连接的发布者处理1万条消息

|               | QOS=2         | QOS=1         |QOS=0         |
| ------------- | :-------------:|:-------------:|-------------:|
| 单线程         | 39693MS     |18398MS|1166MS|
| 10个线程       | 28636MS     |30648MS|29116MS|

**需要注意，在单连接多线程的情况下发送会报错**
```java
  2016-06-12 10:23:24 [ERROR]-[com.bugull.test.MqttTest] publish-MqttException: 正在进行过多的发布正在进行过多的发布 (32202)
	at org.eclipse.paho.client.mqttv3.internal.ClientState.send(ClientState.java:436)
	at org.eclipse.paho.client.mqttv3.internal.ClientComms.internalSend(ClientComms.java:121)
	at org.eclipse.paho.client.mqttv3.internal.ClientComms.sendNoWait(ClientComms.java:139)
	at org.eclipse.paho.client.mqttv3.MqttTopic.publish(MqttTopic.java:107)
	at org.eclipse.paho.client.mqttv3.MqttTopic.publish(MqttTopic.java:90)
	at com.bugull.test.MqttTest$SendMessageTask.run(MqttTest.java:126)
	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
	at java.util.concurrent.FutureTask.run(FutureTask.java:266)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
	at java.lang.Thread.run(Thread.java:745)
```