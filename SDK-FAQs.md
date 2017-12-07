# 设备端SDK的FAQ

## 硬件平台相关

## 编译相关

## 运行相关
### 1.如何打开 SDK 日志
* 请在需要打开日志的地方调用IOT_OpenLog开始打印log，具体说明如下：
```
1.  IOT_OpenLog            开始打印日志信息(log), 接受一个const char *为入参, 表示模块名字

2.  IOT_SetLogLeve         设置打印的日志等级, 接受入参从1到5, 数字越大, 打印越详细

3.  IOT_CloseLog           停止打印日志信息(log), 入参为空

4.  IOT_DumpMemoryStats    调试函数, 打印内存的使用统计情况, 入参为1-5, 数字越大, 打印越详细
```
### 2. 在