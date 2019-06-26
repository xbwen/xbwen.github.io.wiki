# 常规的MQTT项目

MQTT已经成为了物联网的标准协议，大部分的物联网项目，都会基于MQTT协议进行开发。

常规情况下，MQTT项目的结构如下图所示：
![](https://github.com/xbwen/xbwen.github.io/blob/master/doc/images/MQTT_Common.png)

然而，某些终端设备，并不支持MQTT协议，比如透传的DTU，比如NB-IoT模块。

为了打造一个统一的物联网云平台，我们的云端核心，仍然基于MQTT协议，在上述架构图的基础上，增加适配器Adapter，让透传DTU、NB-IoT模块，也能接入到MQTT平台，其它部分，则保持不变。

这样的架构实现，有如下优点：

1. 同一个物联网项目，支持不同的协议接入，包括MQTT、TCP、NB-IoT；
2. 降低服务器端架构的复杂度；
3. 降低开发和运维成本。

# 自定义TCP协议
增加一个TCP-MQTT-Adapter，如下图：
![](https://github.com/xbwen/xbwen.github.io/blob/master/doc/images/MQTT_TCP.png)

# NB-IoT模块
增加一个HTTP-MQTT-Adapter，如下图：
![](https://github.com/xbwen/xbwen.github.io/blob/master/doc/images/MQTT_NB.png)

# 适配器
适配器程序，主要实现TCP和MQTT的网络转发，关键是解包和组包。适配器不进行业务功能。所有的业务功能，统一放在Msg Application中实现。

Adpater是基于Netty开发的Socket Server程序。Netty的Pipeline中，主要由以下几个Handler组成：