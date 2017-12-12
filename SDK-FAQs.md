# 设备端SDK的FAQ

## 硬件平台相关

## 编译相关
### 1. 如何修改编译条件
* 请修改`make.settings`的设置，然后执行`make reconfig`修改设置后再执行`make`进行编译。

## 运行相关
### 1.如何打开 SDK 日志
* 请在需要打开日志的地方调用IOT_OpenLog开始打印log，具体说明如下：
```
1.  IOT_OpenLog            开始打印日志信息(log), 接受一个const char *为入参, 表示模块名字

2.  IOT_SetLogLeve         设置打印的日志等级, 接受入参从1到5, 数字越大, 打印越详细

3.  IOT_CloseLog           停止打印日志信息(log), 入参为空

4.  IOT_DumpMemoryStats    调试函数, 打印内存的使用统计情况, 入参为1-5, 数字越大, 打印越详细
```
### 2. 在mqtt-example测试时会出现subscribe timeout的情况，如何修改：
* 请在mqtt-example中调用IOT_MQTT_Subscribe 之后立刻调用IOT_MQTT_Yield去尝试接收SUBACK，而不是在最后面再调用IOT_MQTT_Yield，有可能这个时候已经超过command timeout了还没有去尝试接收SUBACK导致subscribe超时。

### 3. IOT_MQTT_Yield的作用
* IOT_MQTT_Yield的作用是尝试接收数据，因此在需要接收数据时(subscribe 和 unsubscribe之后，publish QoS1和QoS2 之后，以及希望收到publish 数据时)都需要主动调用该函数。

### 4. IOT_MQTT_Yield参数timeout的意义
* IOT_MQTT_Yield会block住timeout的时间去尝试接收数据，直到timeout才会退出。

### 5. IOT_MQTT_Yield与HAL_SleepMs的区别
* IOT_MQTT_Yield与HAL_SleepMs都是阻塞一段时间，但是IOT_MQTT_Yield实质是去读取数据，而HAL_SleepMs则是系统什么也不做等待timeout。

### 6. 按照阿里云物联网套件开快速开始-设备端快速接入操作，但是设备上线后自动为离线状态。
* example 的代码在最后会调用IOT_MQTT_Destroy，设备最后会变成离线状态。如果希望设备一直处于上线状态，请去掉IOT_MQTT_Destroy的部分。