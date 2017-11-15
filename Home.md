# 物联网套件设备端SDK

> 物联网套件是阿里云专门为物联网领域的开发人员推出的, 其目的是帮助开发者搭建安全且性能强大的数据通道, 方便终端(如传感器, 执行器, 嵌入式设备或智能家电等等)和云端的双向通信.

具体来说, 物联网套件提供了如下的能力:

- **嵌入式设备快速接入(设备端SDK)**
- 设备管理
- 设备和数据信息安全
- 桥接到阿里云其他产品, 对设备数据存储/计算

![image](http://docs-aliyun.cn-hangzhou.oss.aliyun-inc.com/assets/pic/30523/cn_zh/1499866285440/framework.png)

**在物联网套件场景架构图中, 物联网设备端SDK就是将嵌入式设备连接到阿里云的部分, 也是这组维基页面将要详细介绍的**

# 设备端SDK的概述

## 架构框图

    +---------------------------+         +---------------------------+
    |                           |         |                           | =>  构建完成后产生:
    |  IoT SDK Example Program  |         | sample/mqtt|coap|ota/*.c  |
    |                           |         |                           |     output/release/bin/*-example
    +---------------------------+         +---------------------------+
    |                           |         |                           | =>  SDK提供功能的API, 都在这里声明
    |  IoT SDK Interface Layer  |         | src/sdk-impl/iot_export.h | =>  构建完成后产生:
    |                           |         |                           |
    |     IOT_XXX_YYY() APIs    |         |  Has all APIs' prototype  |     output/release/include/
    |                           |         |                           |         iot-sdk/iot_export.h
    |                           |         |                           |         iot-sdk/exports/*.h
    +---------------------------+         +---------------------------+
    |                           |         |                           | =>  SDK提供功能的API, 都在这里实现
    |                           |         | src/utils: utilities      | =>  构建完成后产生:
    |                           |  +--->  | src/log: logging          |
    |                           |         | src/tls: security         |
    |  IoT SDK Core Implements  |         | src/guider: authenticate  |     output/release/lib/
    |  : =>                     |  <---+  | src/system: device mgmt   |         libiot_sdk.a
    |  : You SHOULD NOT Focus   |         | src/mqtt: MQTT client     |
    |  : on this unless         |         | src/coap: CoAP client     |
    |  : you're debugging bugs  |         | src/http: HTTP client     |
    |                           |         | src/shadow: device shadow |
    |                           |         | src/ota: OTA channel      |
    |                           |         |                           |
    +---------------------------+         +---------------------------+
    |                           |         |                           | =>  SDK仅含有示例代码, 移植时需二次开发
    |  Hardware Abstract Layer  |         | src/sdk-impl/iot_import.h | =>  构建完成后产生:
    |                           |         | : =>                      |
    |     HAL_XXX_YYY() APIs    |         | : HAL_*() declarations    |     output/release/lib/
    |                           |         |                           |         libiot_platform.a
    |  : You MUST Implement     |         | src/platform/*/*/*.c      |     output/release/include/
    |  : this part for your     |         | : =>                      |         iot-sdk/iot_import.h
    |  : target device first    |         | : HAL_*() example impls   |         iot-sdk/imports/*.h
    +---------------------------+         +---------------------------+

## 目录和文件组成

    +-- build-rules             : 编译构建系统, 基于GNU Make和bash脚本
    +-- doc                     : 阿里云产品帮助文档页面(https://help.aliyun.com/product/30520.html)的文档镜像
    +-- layout.mk               : 编译系统配置, 指定SDK的目录排布
    +-- LICENSE                 : 软件许可证, 物联网套件设备端SDK使用的是Apache-2.0版本软件许可证
    +-- makefile                : 基于GNU Make编译SDK的Makefile
    +-- make.settings           : 功能裁剪配置, 可编辑该文件裁剪通信模块如MQTT|CoAP, 或裁剪服务模块如OTA|Shadow
    +-- README.md               : 快速开始导引, 可浏览该文件快速体验如何注册自己的阿里云设备ID, 并结合设备端SDK连接
    +-- sample                  : 例程目录, 演示通信模块和服务模块的使用
    |   +-- mqtt                :     演示如何使用通信模块MQTT的API
    |   +-- coap                :     演示如何使用通信模块CoAP的API
    |   +-- device-shadow       :     演示如何使用服务模块DeviceShadow的API
    |   +-- http                :     演示如何使用通信模块HTTP的API
    |   +-- ota                 :     演示如何使用服务模块OTA的API
    +-- src
        +-- sdk-impl            : SDK的接口层, 提供总体的头文件, 和一些API的接口封装
        +-- sdk-tests           : SDK的单元测试
        +-- mqtt                : 通信模块, 实现以MQTT协议接入
        +-- guider              : 通信模块, 允许以HTTPS+MQTT协议接入, 保持向下兼容
        +-- coap                : 通信模块, 实现以CoAP协议接入
        +-- http                : 通信模块, 实现以HTTP协议接入
        +-- ota                 : 服务模块, 实现基于MQTT|CoAP+HTTP+TLS的固件下载通道
        +-- shadow              : 服务模块, 实现设备影子
        +-- platform            : 硬件平台抽象层, 存放不同嵌入式设备的抽象层接口实现, 支撑以上模块形成跨平台
        +-- import              : 外部输入目录, 存放芯片/模组厂商提供的头文件/二进制库, 如高通NBIoT芯片MDM9206和芯讯通开发板SIM7000C相关文件
        +-- configs             : 硬件平台编译配置, 存放编译系统需要读入的各平台编译方式, 如交叉编译工具链的设置, 软件模块的裁剪等
        +-- scripts             : 编译过程将要外部引用的脚本, 用户不必关注
        +-- packages            : SDK引用的外部软件模块, 用户不必关注
        +-- log                 : 基础模块, 实现运行日志
        +-- system              : 基础模块, 实现全局信息保存, 如预置的TLS/DTLS连接时的阿里云官方根证书, 设备标识ID等
        +-- tls                 : 基础模块, 实现TLS/DTLS, 来自裁剪过的开源软件mbedtls
        +-- utils               : 基础模块, 实现工具函数, 如连接鉴权时的SHA1摘要计算, 或NTP服务器的epoch对时等

# 设备端SDK的更新历史

# 版本V2.02

- 发布日期: 2017/11/20
- 开发语言: C语言
- 开发环境: 64位Linux, GNU Make
- 下载链接: [RELEASED_V2_02_20171120.zip](https://github.com/aliyun/iotkit-embedded/archive/RELEASED_V2_02_20171120.zip)
- 更新内容:
    - **正式的多平台支持:** 使用`make reconfig`可弹出和选择`Ubuntu16.04`以外的已适配平台
    - **新增SIM7000C版本:** 支持用armcc编译`SIM7000C`开发板版本的库, 用于NBIoT通信, 详细可访问页面*[SIM7000C](https://github.com/aliyun/iotkit-embedded/wiki/SIM7000C)*
    - **新增Windows版本:** 支持用mingw32编译`Win7`版本的库和例程, 详细可访问页面*[Windows_mingw32](https://github.com/aliyun/iotkit-embedded/wiki/Windows_mingw32)*
    - **新增OpenSSL适配:** 新增了配合`openssl-0.9.x`+`Windows`版本的HAL参考实现, 详细可访问页面*[Windows_VC60](https://github.com/aliyun/iotkit-embedded/wiki/Windows_VC60)*
    - **优化HTTP接口:** HTTP通道方面接口优化, 支持发送报文而不断开TLS连接
    - **自包含的安全库:** 新增裁剪版本的安全库`mbedtls`, 目前已适配`Linux`和`Windows`平台

# 版本V2.01

- 发布日期: 2017/10/10
- 开发语言: C语言
- 开发环境: 64位Linux, GNU Make
- 下载链接: [RELEASED_V2_01_20171010.zip](https://github.com/aliyun/iotkit-embedded/archive/RELEASED_V2_01_20171010.zip)
- 更新内容:
    - **新增CoAP+OTA:** 允许配置成基于CoAP通知方式的OTA
    - **新增HTTP+TLS:** 在MQTT/CoAP之外, 新增HTTP的通道
    - **细化OTA状态:** 优化OTA部分代码, 使云端可以更细化的区分设备的OTA固件下载状态
    - **ArmCC支持:** 修正了SDK在ArmCC编译器编译时会出现的报错

# 版本V2.00

- 发布日期: 2017/08/21
- 开发语言: C语言
- 开发环境: 64位Linux, GNU Make
- 下载链接: [RELEASED_V2_00_20170818.zip](https://github.com/aliyun/iotkit-embedded/archive/RELEASED_V2_00_20170818.zip)
- 更新内容:
    - **新增MQTT直连:** 支持更快更轻的连接IoT套件, 去掉对HTTPS/HTTP的依赖, 可看[公告](https://help.aliyun.com/document_detail/57164.html?spm=5176.doc53930.6.638.LNVRIp)
    - **新增CoAP通道:** 基于UDP, 在纯上报数据场景更节省资源, 可看[公告](https://help.aliyun.com/document_detail/57566.html?spm=5176.doc57164.6.637.tXyBoU)
    - **新增OTA通道:** 提供一系列OTA相关的API, 可查询/触发/下载用户自主上传的固件
    - **升级构建系统:** 支持更灵活的组织和配置SDK

# 版本V1.0.1

- 发布日期: 2017/06/29
- 开发语言: C语言
- 开发环境: 64位Linux, GNU Make
- 下载链接: [RELEASED_V1_0_1_20170629.zip](https://github.com/aliyun/iotkit-embedded/archive/RELEASED_V1_0_1_20170629.zip)
- 更新内容:
    - **华东2站点:** 第一个正式配合华东2站点的设备端SDK, 全源码发布
    - **新增设备影子功能:** 具体可参看[设备影子介绍页面](https://help.aliyun.com/document_detail/53930.html)

# 设备端SDK的分部介绍

## 编译构建系统

- src/configs
- src/scripts
- layout.mk
- make.settings
- makefile
- build-rules/

## 基础模块

- src/log
- src/tls
- src/utils
- src/system

## 硬件平台抽象层

- src/platform/os
- src/platform/ssl

## 通信模块

- src/mqtt
- src/guider
- src/coap
- src/http

## 服务模块

- src/shadow
- src/ota

## 例子程序

- sample

# 设备端SDK的编译

## 在Ubuntu上编译主机版本

## 交叉编译到已适配硬件平台

## 交叉编译到未适配硬件平台

# 设备端SDK的运行

## SDK提供的API说明

## API的使用方式

# 设备端SDK的FAQ

## 硬件平台相关

## 编译相关

## 运行相关