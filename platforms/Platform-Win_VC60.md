# 用Linux和Visual Studio 6.0编译Windows版本SDK

主要解决了几个问题:

* HAL层接口的实现
* SSL库的选择与编译
* 在linux上交叉编译windows平台的object文件，以及打包成一个windows下的lib库
* 集成编译

# HAL层实现
* 已经存放在`src/platform/os/win7`目录

# SSL库选择与编译
* 选择openSSL：由于mbedtls比较新，依赖了C99与GNU C的一些特性，导致老软件`VC6.0`无法直接编译
* 安装用于构建的脚本解析器perl：ActivePerl（版本v5.x）
* 下载SSL库，[openssl 0.9.x](https://www.openssl.org/source/old/0.9.x/) (VC6不能完全编译最新版本)
* 配置编译环境：windows控制台运行批处理脚本：在VC6安装目录(VC98\Bin\VCVARS32.BAT)
* 执行如下命令：

        perl Configure VC-WIN32
        ms\do_ms
        nmake -f ms\nt.mak  // 编译静态库

命令执行后，在out32目录下生成两个SSL的库文件：`libeay32.lib`、`ssleay32.lib`，到此OpenSSL库文件编译完成

# 在linux上交叉编译windows下的object文件及打包lib库
* 安装交叉工具链：Ubuntu下运行: `apt install gcc-mingw-w64`

* 执行以下命令:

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

执行完成后，将`.O/libiotx-sdk-c.objs/src/`下, 除了`tls/*.o`之外的`*/*.o`文件拷贝到windows下（注意要将所有的`.o`文件平放在一级目录下）

* 利用window下的LIB命令将object打包成lib库，进入到`.o`所在的目录，执行命令：`LIB /out:iot_sdk.lib *.o`，即会在当前目录生成库文件`iot_sdk.lib`

# VC6.0编译
## 集成编译
* 将以下组件集合:

    - window下LIB工具生成的iot_sdk.lib
    - 从openSSL编出的libeay32.lib与ssleay32.lib
    - HAL层代码
    - 在linux下编译输出的`.O/usr/include/iot-sdk/`头文件
    - 以及sample代码

等5部分在VC6.0下集成编译

## 其它
* VC6.0编译工具链较老（C99出来之前的编译器），因而需要解决一些编译问题
* getaddrinfo等较新的接口不能用，bool、uintptr_t等在C99定义而在C89没有定义的函数和数据类型不能使用
* 在代码块的中间不能定义变量等
