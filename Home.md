# 物联网套件设备端SDK

> 物联网套件是阿里云专门为物联网领域的开发人员推出的, 其目的是帮助开发者搭建安全且性能强大的数据通道, 方便终端(如传感器, 执行器, 嵌入式设备或智能家电等等)和云端的双向通信.

具体来说, 物联网套件提供了如下的能力:

- **嵌入式设备快速接入(设备端SDK)**
- 设备管理
- 设备和数据信息安全
- 桥接到阿里云其他产品, 对设备数据存储/计算

![image](http://docs-aliyun.cn-hangzhou.oss.aliyun-inc.com/assets/pic/30523/cn_zh/1499866285440/framework.png)

**在物联网套件场景架构图中, 物联网设备端SDK就是将嵌入式设备连接到阿里云的部分, 也是这份维基页面将要详细介绍的**

# 设备端SDK的概述

## 组成部分

### 逻辑组成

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

### 目录和文件组成

    +-- build-rules
    +-- doc
    +-- layout.mk
    +-- LICENSE
    +-- makefile
    +-- make.settings
    +-- README.md
    +-- sample
    |   +-- coap
    |   +-- device-shadow
    |   +-- http
    |   +-- mqtt
    |   +-- ota
    +-- src
        +-- coap
        +-- configs
        +-- guider
        +-- http
        +-- import
        +-- log
        +-- mqtt
        +-- ota
        +-- packages
        +-- platform
        +-- scripts
        +-- sdk-impl
        +-- sdk-tests
        +-- shadow
        +-- system
        +-- tfs
        +-- tls
        +-- utils

## 分项介绍

### 编译构建系统

- src/configs
- src/scripts
- layout.mk
- make.settings
- makefile
- build-rules/

### 基础模块

- src/log
- src/tls
- src/utils
- src/system

### 硬件平台抽象层

- src/platform/os
- src/platform/ssl

### 通信模块

- src/mqtt
- src/guider
- src/coap
- src/http

### 服务模块

- src/shadow
- src/ota

### 例子程序

- sample

# 设备端SDK的编译

## 在Ubuntu上编译主机版本

## 交叉编译已适配平台的库

## 交叉编译未适配平台的库

# 设备端SDK的运行

## SDK提供的API说明

## API的使用方式

# 设备端SDK的更新历史

# 设备端SDK的FAQ

## 硬件平台相关

## 编译相关

## 运行相关