# 用Linux主机交叉编译Windows版本SDK

## 安装工具链

在`Ubuntu16.04`上, 运行如下命令安装交叉编译工具链

    $ sudo apt-get install gcc-mingw-w64-i686

## 选择配置文件

    $ make reconfig
    SELECT A CONFIGURATION:

    1) config.mdm9206.sim7000c  3) config.win7.mingw32
    2) config.ubuntu.x86
    #? 3

    SELECTED CONFIGURATION:

    VENDOR :   win7
    MODEL  :   mingw32


    CONFIGURE .............................. [sample]
    CONFIGURE .............................. [src/coap]
    CONFIGURE .............................. [src/guider]
    CONFIGURE .............................. [src/http]
    CONFIGURE .............................. [src/log]
    CONFIGURE .............................. [src/mqtt]
    CONFIGURE .............................. [src/ota]
    CONFIGURE .............................. [src/platform]
    CONFIGURE .............................. [src/sdk-impl]
    CONFIGURE .............................. [src/sdk-tests]
    CONFIGURE .............................. [src/shadow]
    CONFIGURE .............................. [src/system]
    CONFIGURE .............................. [src/tfs]
    CONFIGURE .............................. [src/tls]
    CONFIGURE .............................. [src/utils]

    $ make

## 编译成功后, 获取编译产物

![image](https://raw.githubusercontent.com/wiki/aliyun/iotkit-embedded/pics/mingw-release-bin.png)

## 在Windows上运行样例程序

![image](https://raw.githubusercontent.com/wiki/aliyun/iotkit-embedded/pics/mingw-mqtt-example.png)
