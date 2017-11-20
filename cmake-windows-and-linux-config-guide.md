# 使用cmake编译iotx-sdk-c项目 #

## cmake概述 ##
CMake是一种高级编译配置工具，它可以根据不同平台和编译器，依据用户的配置生成相应的Makefile或者visual studio项目文件等。
请阅读官方[在线帮助](https://cmake.org/documentation/)获得更多资讯。

- **IDE环境支持**：
  - visual studio community 2017
  - qt creator
  - 以上两种IDE均已经集成cmake支持，可以直接解析CMakeLists.txt配置文件，支持cmake工程的配置，编译，在线debug等功能。
- **命令行支持：**
  - linux shell
  - windows cmd
- 其他
  - cmake-gui图形配置界面

## iotx-sdk-c的cmake支持 ##
- 支持平台：**windows** 及 **linux**
- windows支持环境+编译器：
  - visual studio community 2017: 
    - cmake + MinGW
    - visual studio solution + cl.exe
  - QT Creator: 
    - cmake + MinGW
  - cmd + cmake + MinGW
- linux支持环境+编译器
  - shell + cmake + make
  - QT Creator: 
    - cmake + MinGW

## iotx-sdk-c的windows平台编译指南 ##
### 1 环境安装 ###
- cmake官网[下载](https://cmake.org/download/)较新release版本并安装
- git官网[下载](https://git-scm.com/download/win)较新版本并安装
- 确保cmake及git加入**windows环境变量**

  - visual studio版：下载[visual studio community 2017版](https://www.visualstudio.com/zh-hans/downloads/)

  - qt creator版：下载[qt-opensource-windows-x86-5.9.2](http://download.qt.io/archive/qt/5.9/5.9.2/)or newer
### 2 配置/编译 ###
- visual studio community 2017:
  - 打开工程->cmake->选择iotx-sdk-c目录下CMakeLists.txt文件，编译和调试均在IDE执行

    ![vs_openproj](http://git.cn-hangzhou.oss-cdn.aliyun-inc.com/uploads/yusheng.yx/iotkit-mirror/4b3b351ce776d7cc4eaede205b3478c6/image.png)

- qt creator:

  - 选择Open Project->选择iotx-sdk-c目录下CMakeList.txt文件并打开，编译和调试均在IDE执行

    ![qt_openproj](http://git.cn-hangzhou.oss-cdn.aliyun-inc.com/uploads/yusheng.yx/iotkit-mirror/f807b701dba6f4e1e827ae8d2f7ca6cf/image.png)

- cmake-gui
  - 点击Brouse Source选择iotx-sdk-c目录，并新建folder如vs_mingw_build点击Brouse Build选择之，点击Configure，例如选择MinGW Makefiles(Use default native compilers)，之后点击generate按钮开始生成。如果选择的是visual studio 2017工程，可以点击Open Project按钮打开。编译方法参见cmd或者visual studio community 2017方式

    ![cmake-gui_openproj](http://git.cn-hangzhou.oss-cdn.aliyun-inc.com/uploads/yusheng.yx/iotkit-mirror/b86014671656d16515ff1bd1ac9cdf2b/image.png)

    generator选择界面，选择native compiler即可

    ![cmake-gui-MinGW_Makefilse](http://git.cn-hangzhou.oss-cdn.aliyun-inc.com/uploads/yusheng.yx/iotkit-mirror/b0daf5ed6ef28f1f04319fc0a62c7bf6/image.png)

- cmd
  - win+r打开cmd窗口，进入工程目录，新建build folder并进入，输入命令cmake -G"MinGW Makefiles" ../

    ![win_cmd_gen_mingwproj](http://git.cn-hangzhou.oss-cdn.aliyun-inc.com/uploads/yusheng.yx/iotkit-mirror/f52e9d9dfa5b7d91f364fc0605f85030/image.png)

  - 输入mingw32-make并回车，开始编译生成项目target，请耐心等待

    ![win_cmd_make_mingwproj](http://git.cn-hangzhou.oss-cdn.aliyun-inc.com/uploads/yusheng.yx/iotkit-mirror/c5068e66704b71cc52f5df04dec62250/image.png)

  - 生成结果如图，lib_iot_sdk.a及各examples.exe

    ![win_cmd_make_result_mingwproj](http://git.cn-hangzhou.oss-cdn.aliyun-inc.com/uploads/yusheng.yx/iotkit-mirror/a6709cd164bb09f8c6f616a98c95fab5/image.png)

### 3 在线debug ###
- 以qt creator，target http-example为例，visual studio community 2017类似，不再赘述
- 在项目配置中，选择运行配置http-example

  ![qt_run_config](http://git.cn-hangzhou.oss-cdn.aliyun-inc.com/uploads/yusheng.yx/iotkit-mirror/ea2f174a4a492903fd94a22e6fdc919c/image.png)

- 可以设置断点，点击开始调试并使程序中断，并可以在右侧查看变量值等

  ![qt_debug](http://git.cn-hangzhou.oss-cdn.aliyun-inc.com/uploads/yusheng.yx/iotkit-mirror/414718a1aba0756a1528f108ddfc9e0e/image.png)

## iotx-sdk-c的linux平台编译指南 ##
### 1 环境安装 ###
- 建议使用ubuntu16.04
- 确保已经安装git, cmake
- 可选安装qt creator，推荐qt-opensource-linux-x64-5.9.2.run，下载地址同windows
### 2 配置/编译 ###
- 使用shell方式
  - 新建build folder并进入，键入cmake ../开始配置过程

```
  wenlong@wenlong-ubuntu:~/source_code/iotx-sdk-c$ cd build
  wenlong@wenlong-ubuntu:~/source_code/iotx-sdk-c/build$ cmake ../
  -- The C compiler identification is GNU 5.4.0
  -- The CXX compiler identification is GNU 5.4.0
  -- Check for working C compiler: /usr/bin/cc
  -- Check for working C compiler: /usr/bin/cc -- works
  -- Detecting C compiler ABI info
  -- Detecting C compiler ABI info - done
  -- Detecting C compile features
  -- Detecting C compile features - done
  -- Check for working CXX compiler: /usr/bin/c++
  -- Check for working CXX compiler: /usr/bin/c++ -- works
  -- Detecting CXX compiler ABI info
  -- Detecting CXX compiler ABI info - done
  -- Detecting CXX compile features
  -- Detecting CXX compile features - done

  -- project name：iotx-sdk-c
  -- source dir：/home/wenlong/source_code/iotx-sdk-c
  -- binary dir：/home/wenlong/source_code/iotx-sdk-c/build
  -- system processor: x86_64
  -- c compiler: /usr/bin/cc
  -- system platform: Linux-4.10.0-38-generic
  -- c compiler options:  -march=native -Wall -Wno-comment -Wno-write-strings -Wno-format-extra-args -Winline -Wno-unused-result -Wno-format
  -- linux compiling...
  -- iotx sdk version: 1.1.0

  Cloning into '/home/wenlong/source_code/iotx-sdk-c/src/packages/LITE-log'...
  done.
  Cloning into '/home/wenlong/source_code/iotx-sdk-c/src/packages/LITE-utils'...
  done.
  Cloning into '/home/wenlong/source_code/iotx-sdk-c/src/packages/mbedtls-in-iotkit'...
  done.
  -- Configuring done
  -- Generating done
  -- Build files have been written to: /home/wenlong/source_code/iotx-sdk-c/build
```

输入make，开始编译

```
wenlong@wenlong-ubuntu:~/source_code/iotx-sdk-c/build$ make
Scanning dependencies of target iot_http
[  1%] Building C object src/http/CMakeFiles/iot_http.dir/iotx_http_api.c.o
[  1%] Built target iot_http
Scanning dependencies of target platform_os_linux
[  2%] Building C object src/platform/os/ubuntu/CMakeFiles/platform_os_linux.dir/HAL_OS_linux.c.o
[  3%] Building C object src/platform/os/ubuntu/CMakeFiles/platform_os_linux.dir/HAL_TCP_linux.c.o
[  4%] Building C object src/platform/os/ubuntu/CMakeFiles/platform_os_linux.dir/HAL_UDP_linux.c.o
[  4%] Built target platform_os_linux
Scanning dependencies of target platform_ssl_mbedtls
[  5%] Building C object src/platform/ssl/mbedtls/CMakeFiles/platform_ssl_mbedtls.dir/HAL_TLS_mbedtls.c.o
[  6%] Building C object src/platform/ssl/mbedtls/CMakeFiles/platform_ssl_mbedtls.dir/HAL_DTLS_mbedtls.c.o
[  6%] Built target platform_ssl_mbedtls
Scanning dependencies of target utils_digest
 ---------------------省略---------------------------
Scanning dependencies of target iot_sdk
[ 86%] Linking C static library libiot_sdk.a
[ 86%] Built target iot_sdk
Scanning dependencies of target http-example
[ 87%] Building C object sample/http/CMakeFiles/http-example.dir/http-example.c.o
[ 88%] Linking C executable http-example
[ 88%] Built target http-example
Scanning dependencies of target mqtt_rrpc-example
[ 90%] Building C object sample/mqtt/CMakeFiles/mqtt_rrpc-example.dir/mqtt_rrpc-example.c.o
[ 91%] Linking C executable mqtt_rrpc-example
[ 91%] Built target mqtt_rrpc-example
Scanning dependencies of target mqtt-example
[ 92%] Building C object sample/mqtt/CMakeFiles/mqtt-example.dir/mqtt-example.c.o
[ 93%] Linking C executable mqtt-example
[ 93%] Built target mqtt-example
Scanning dependencies of target ota_mqtt-example
[ 94%] Building C object sample/ota/CMakeFiles/ota_mqtt-example.dir/ota_mqtt-example.c.o
[ 95%] Linking C executable ota_mqtt-example
[ 95%] Built target ota_mqtt-example
Scanning dependencies of target shadow-example
[ 96%] Building C object sample/device-shadow/CMakeFiles/shadow-example.dir/shadow-example.c.o
[ 97%] Linking C executable shadow-example
[ 97%] Built target shadow-example
Scanning dependencies of target coap-example
[ 98%] Building C object sample/coap/CMakeFiles/coap-example.dir/coap-example.c.o
[100%] Linking C executable coap-example
[100%] Built target coap-example
```
​       可以看到编译结果libiot_sdk.a和各example可执行文件

- 使用qt creator方式，与windows类似，请参考windows编译方式介绍，此处不再重复


### 3 在线debug

使用qt creator可以在线调试，请参考windows系统，不再赘述