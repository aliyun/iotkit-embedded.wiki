# 设备端SDK的使用

对设备端SDK代码的使用分为如下几步:

- 修改编译配置, 选择已适配平台的配置文件或创建新适配平台的配置文件, 详见[设备端SDK的编译](https://github.com/aliyun/iotkit-embedded/wiki/SDK-Build)页面
- 交叉编译SDK, 详见[设备端SDK的编译](https://github.com/aliyun/iotkit-embedded/wiki/SDK-Build)页面
- 获取编译好的SDK, 如成功存放在`output/release/lib/libiot_sdk.a`
- 将`libiot_sdk.a`配合`output/release/include/`目录下的头文件, 加入您自己的工程使用

## SDK提供的编译产物说明

根据所编译目标硬件平台的不同, SDK编译的产物也会不同, 但是大体上都一致的呈现如下的结构

    output/release/
    +-- bin
    +-- include
    |   +-- exports
    |   |   +-- iot_export_coap.h
    |   |   +-- iot_export_errno.h
    |   |   +-- iot_export_http.h
    |   |   +-- iot_export_mqtt.h
    |   |   +-- iot_export_ota.h
    |   |   +-- iot_export_shadow.h
    |   +-- imports
    |   |   +-- iot_import_coap.h
    |   |   +-- iot_import_config.h
    |   |   +-- iot_import_dtls.h
    |   |   +-- iot_import_ota.h
    |   +-- iot_export.h
    |   +-- iot_import.h
    +-- lib
    |   +-- libiot_sdk.a
    +-- src
        +-- coap-example.c
        +-- http-example.c
        +-- Makefile
        +-- mqtt-example.c

**概要说明如下:**

- `include/iot_import.h`: 这个头文件中列出为SDK适配新硬件平台时, 需要实现的平台抽象层函数, 以`HAL_*()`的方式命名; 编写平台抽象层实现时, 包含此头文件即可
- `include/imports/iot_import_*.h`: 这组头文件按功能模块分列各模块依赖的平台抽象层函数, 例如`iot_import_coap.h`中列出用CoAP协议通信需要实现的那些, 若不使用CoAP, 可直接忽略该文件
- `include/iot_export.h`: 这个头文件中列出SDK能提供的所有用户级别API, 也就是供用户调用编写业务应用程序的函数
- `include/exports/iot_export_*.h`: 这组头文件按功能模块分列各模块提供的用户级别API, 例如`iot_export_coap.h`中列出用CoAP协议通信时可用的那些, 若不使用CoAP, 可直接忽略该文件
- `lib/libiot_sdk.a`: 这个二进制的压缩库文件就是编译好的所谓**"物联网套件设备端SDK"**, 它配合上面的`include/iot_export.h`文件, 分别提供API的接口实现和接口声明, 供用户link到自己的业务应用程序中
- `src/Makefile`: 示例用Makefile, 演示得到`lib/libiot_sdk.a`之后, 如何在SDK之外链接它使用起来

## SDK提供的API说明

以下为华东2站点V2.0+版本的C-SDK提供的功能和对应的API, 用于让用户编写业务逻辑, 封装AT命令时, 也是基于这些API

具体的API列表和对每个API的说明如下:

更加准确详细和权威的描述, 以代码`output/release/include/iot_export.h`, 以及`output/release/include/exports/*.h`中的注释为准

如何使用这些API编写应用逻辑, 以代码`sample/*/*.c`的示例程序为准

### **API列表**
用如下命令, 可以列出当前SDK代码提供的所有面向用户的API函数:

    $ cd src/sdk-impl
    $ grep -o "IOT_[A-Z][_a-zA-Z]*[^_]\> *(" iot_export.h exports/*.h|sed 's!.*:\(.*\)(!\1!'|cat -n

     1  IOT_OpenLog
     2  IOT_CloseLog
     3  IOT_SetLogLevel
     4  IOT_DumpMemoryStats
     5  IOT_SetupConnInfo
     6  IOT_SetupConnInfoSecure
     7  IOT_CoAP_Init
     8  IOT_CoAP_Deinit
     9  IOT_CoAP_DeviceNameAuth
    10  IOT_CoAP_Yield
    11  IOT_CoAP_SendMessage
    12  IOT_CoAP_GetMessagePayload
    13  IOT_CoAP_GetMessageCode
    14  IOT_HTTP_Init
    15  IOT_HTTP_DeInit
    16  IOT_HTTP_DeviceNameAuth
    17  IOT_HTTP_SendMessage
    18  IOT_HTTP_Disconnect
    19  IOT_MQTT_Construct
    20  IOT_MQTT_ConstructSecure
    21  IOT_MQTT_Destroy
    22  IOT_MQTT_Yield
    23  IOT_MQTT_CheckStateNormal
    24  IOT_MQTT_Subscribe
    25  IOT_MQTT_Unsubscribe
    26  IOT_MQTT_Publish
    27  IOT_OTA_Init
    28  IOT_OTA_Deinit
    29  IOT_OTA_ReportVersion
    30  IOT_OTA_ReportProgress
    31  IOT_OTA_IsFetching
    32  IOT_OTA_IsFetchFinish
    33  IOT_OTA_FetchYield
    34  IOT_OTA_Ioctl
    35  IOT_OTA_GetLastError
    36  IOT_Shadow_Construct
    37  IOT_Shadow_Destroy
    38  IOT_Shadow_Yield
    39  IOT_Shadow_RegisterAttribute
    40  IOT_Shadow_DeleteAttribute
    41  IOT_Shadow_PushFormat_Init
    42  IOT_Shadow_PushFormat_Add
    43  IOT_Shadow_PushFormat_Finalize
    44  IOT_Shadow_Push
    45  IOT_Shadow_Push_Async
    46  IOT_Shadow_Pull

### **必选API**

| 序号  | 函数名                       | 说明                                                               |
|-------|------------------------------|--------------------------------------------------------------------|
|  1    | IOT_OpenLog                  | 开始打印日志信息(log), 接受一个const char *为入参, 表示模块名字    |
|  2    | IOT_SetLogLevel              | 设置打印的日志等级, 接受入参从1到5, 数字越大, 打印越详细           |
|  3    | IOT_CloseLog                 | 停止打印日志信息(log), 入参为空                                    |
|  4    | IOT_DumpMemoryStats          | 调试函数, 打印内存的使用统计情况, 入参为1-5, 数字越大, 打印越详细  |

### **CoAP功能相关**

| 序号  | 函数名                       | 说明                                                                           |
|-------|------------------------------|--------------------------------------------------------------------------------|
|  1    | IOT_CoAP_Init                | CoAP实例的构造函数, 入参为`iotx_coap_config_t`结构体, 返回创建的CoAP会话句柄   |
|  2    | IOT_CoAP_Deinit              | CoAP实例的摧毁函数, 入参为`IOT_CoAP_Init()`所创建的句柄                        |
|  3    | IOT_CoAP_DeviceNameAuth      | 基于控制台申请的`DeviceName`, `DeviceSecret`, `ProductKey`做设备认证           |
|  4    | IOT_CoAP_GetMessageCode      | CoAP会话阶段, 从服务器的`CoAP Response`报文中获取`Respond Code`                |
|  5    | IOT_CoAP_GetMessagePayload   | CoAP会话阶段, 从服务器的`CoAP Response`报文中获取报文负载                      |
|  6    | IOT_CoAP_SendMessage         | CoAP会话阶段, 连接已成功建立后调用, 组织一个完整的CoAP报文向服务器发送         |
|  7    | IOT_CoAP_Yield               | CoAP会话阶段, 连接已成功建立后调用, 检查和收取服务器对`CoAP Request`的回复报文 |

### **MQTT功能相关**

| 序号  | 函数名                       | 说明                                                                           |
|-------|------------------------------|--------------------------------------------------------------------------------|
|  1    | IOT_SetupConnInfo            | MQTT连接前的准备, 基于`DeviceName + DeviceSecret + ProductKey`产生MQTT连接的用户名和密码等 |
|  2    | IOT_MQTT_CheckStateNormal    | MQTT连接后, 调用此函数检查长连接是否正常                                       |
|  3    | IOT_MQTT_Construct           | MQTT实例的构造函数, 入参为`iotx_mqtt_param_t`结构体, 连接MQTT服务器, 并返回被创建句柄 |
|  4    | IOT_MQTT_Destroy             | MQTT实例的摧毁函数, 入参为`IOT_MQTT_Construct()`创建的句柄                     |
|  5    | IOT_MQTT_Publish             | MQTT会话阶段, 组织一个完整的`MQTT Publish`报文, 向服务端发送消息发布报文       |
|  6    | IOT_MQTT_Subscribe           | MQTT会话阶段, 组织一个完整的`MQTT Subscribe`报文, 向服务端发送订阅请求         |
|  7    | IOT_MQTT_Unsubscribe         | MQTT会话阶段, 组织一个完整的`MQTT UnSubscribe`报文, 向服务端发送取消订阅请求   |
|  8    | IOT_MQTT_Yield               | MQTT会话阶段, MQTT主循环函数, 内含了心跳的维持, 服务器下行报文的收取等         |

### **OTA功能相关(模组实现时的可选功能)**

| 序号  | 函数名                       | 说明                                                                                   |
|-------|------------------------------|----------------------------------------------------------------------------------------|
|  1    | IOT_OTA_Init                 | OTA实例的构造函数, 创建一个OTA会话的句柄并返回                                         |
|  2    | IOT_OTA_Deinit               | OTA实例的摧毁函数, 销毁所有相关的数据结构                                              |
|  3    | IOT_OTA_Ioctl                | OTA实例的输入输出函数, 根据不同的命令字可以设置OTA会话的属性, 或者获取OTA会话的状态    |
|  4    | IOT_OTA_GetLastError         | OTA会话阶段, 若某个`IOT_OTA_*()`函数返回错误, 调用此接口可获得最近一次的详细错误码     |
|  5    | IOT_OTA_ReportVersion        | OTA会话阶段, 向服务端汇报当前的固件版本号                                              |
|  6    | IOT_OTA_FetchYield           | OTA下载阶段, 在指定的`timeout`时间内, 从固件服务器下载一段固件内容, 保存在入参buffer中 |
|  7    | IOT_OTA_IsFetchFinish        | OTA下载阶段, 判断迭代调用`IOT_OTA_FetchYield()`是否已经下载完所有的固件内容            |
|  8    | IOT_OTA_IsFetching           | OTA下载阶段, 判断固件下载是否仍在进行中, 尚未完成全部固件内容的下载                    |
|  9    | IOT_OTA_ReportProgress       | 可选API, OTA下载阶段, 调用此函数向服务端汇报已经下载了全部固件内容的百分之多少         |

### **HTTP功能相关**

| 序号  | 函数名                       | 说明                                                                                   |
|-------|------------------------------|----------------------------------------------------------------------------------------|
|  1    | IOT_HTTP_Init                | Https实例的构造函数, 创建一个HTTP会话的句柄并返回                                      |
|  2    | IOT_HTTP_DeInit              | Https实例的摧毁函数, 销毁所有相关的数据结构                                            |
|  3    | IOT_HTTP_DeviceNameAuth      | 基于控制台申请的`DeviceName`, `DeviceSecret`, `ProductKey`做设备认证                   |
|  4    | IOT_HTTP_SendMessage         | Https会话阶段, 组织一个完整的HTTP报文向服务器发送,并同步获取HTTP回复报文               |
|  5    | IOT_HTTP_Disconnect          | Https会话阶段, 关闭HTTP层面的连接, 但是仍然保持TLS层面的连接                           |

### **设备影子相关(模组实现时的可选功能)**

| 序号  | 函数名                          | 说明                                                                            |
|-------|---------------------------------|---------------------------------------------------------------------------------|
|  1    | IOT_Shadow_Construct            | 建立一个设备影子的MQTT连接, 并返回被创建的会话句柄                              |
|  2    | IOT_Shadow_Destroy              | 摧毁一个设备影子的MQTT连接, 销毁所有相关的数据结构, 释放内存, 断开连接          |
|  3    | IOT_Shadow_Pull                 | 把服务器端被缓存的JSON数据下拉到本地, 更新本地的数据属性                        |
|  4    | IOT_Shadow_Push                 | 把本地的数据属性上推到服务器缓存的JSON数据, 更新服务端的数据属性                |
|  5    | IOT_Shadow_Push_Async           | 和`IOT_Shadow_Push()`接口类似, 但是异步的, 上推后便返回, 不等待服务端回应       |
|  6    | IOT_Shadow_PushFormat_Add       | 向已创建的数据类型格式中增添成员属性                                            |
|  7    | IOT_Shadow_PushFormat_Finalize  | 完成一个数据类型格式的构造过程                                                  |
|  8    | IOT_Shadow_PushFormat_Init      | 开始一个数据类型格式的构造过程                                                  |
|  9    | IOT_Shadow_RegisterAttribute    | 创建一个数据类型注册到服务端, 注册时需要`*PushFormat*()`接口创建的数据类型格式  |
| 10    | IOT_Shadow_DeleteAttribute      | 删除一个已被成功注册的数据属性                                                  |
| 11    | IOT_Shadow_Yield                | MQTT的主循环函数, 调用后接受服务端的下推消息, 更新本地的数据属性                |

## SDK提供的裁剪开关说明

SDK顶层目录的`make.settings`文件, 列出了对功能进行裁剪时可以选择打开或者关闭的开关, 可以说明如下:

    $ cat make.settings 
    FEATURE_MQTT_COMM_ENABLED   = y
    FEATURE_MQTT_DIRECT         = y
    FEATURE_MQTT_DIRECT_NOTLS   = n
    FEATURE_COAP_COMM_ENABLED   = y
    FEATURE_HTTP_COMM_ENABLED   = y

它们的含义是:

| 配置选项                    | 含义                                                            |
|-----------------------------|-----------------------------------------------------------------|
| FEATURE_MQTT_COMM_ENABLED   | 是否使能MQTT通道功能的总开关                                    |
| FEATURE_MQTT_DIRECT         | 是否用MQTT直连模式代替HTTPS三方认证模式做设备认证               |
| FEATURE_MQTT_DIRECT_NOTLS   | 使用MQTT直连模式做设备认证时, 是否要关闭MQTT over TLS           |
| FEATURE_COAP_COMM_ENABLED   | 是否使能CoAP通道功能的总开关                                    |
| FEATURE_HTTP_COMM_ENABLED   | 是否使能Https通道功能的总开关                                   |

可以编辑`make.settings`文件, 把不需要的功能模块关闭, 来减小最终编译出`output/release/lib/libiot_sdk.a`库文件的大小, 来节省嵌入式设备上的资源

例如只需要以`MQTT`的方式连接, 不需要`CoAP`和`HTTP`的通道, 可以将默认的`make.settings`改动为:

    FEATURE_MQTT_COMM_ENABLED   = y
    FEATURE_MQTT_DIRECT         = y
    FEATURE_MQTT_DIRECT_NOTLS   = n
    FEATURE_COAP_COMM_ENABLED   = n
    FEATURE_HTTP_COMM_ENABLED   = n

又比如所使用的嵌入式硬件平台资源非常有限, 不能够运行`TLS`加密通道甚至根本没有`TLS/DTLS`加解密库, 打算以`MQTT over TCP`的方式连接, 则可改动为:

    FEATURE_MQTT_COMM_ENABLED   = y
    FEATURE_MQTT_DIRECT         = y
    FEATURE_MQTT_DIRECT_NOTLS   = y

以上列出的只是功能开关的其中一部分, SDK被编译完成之后, 会显示所有的功能开关和当前配置, 以`y`表示打开, 以`n`表示关闭, 例如:

    $ make
    ...
    ...
    =========================================================================
    o BUILD COMPLETE WITH FOLLOWING SWITCHES:
    ----
        FEATURE_MQTT_COMM_ENABLED    : y
        FEATURE_MQTT_SHADOW          : y
        FEATURE_MQTT_DIRECT          : y
        FEATURE_MQTT_DIRECT_NOTLS    : n
        FEATURE_COAP_COMM_ENABLED    : y
        FEATURE_COAP_DTLS_SUPPORT    : y
        FEATURE_OTA_ENABLED          : y
        FEATURE_OTA_SIGNAL_CHANNEL   : MQTT
        FEATURE_OTA_FETCH_CHANNEL    : HTTP
        FEATURE_MQTT_ID2_AUTH        : n
        FEATURE_MQTT_ID2_CRYPTO      : n
        FEATURE_MQTT_ID2_ENV         : online
        FEATURE_HTTP_COMM_ENABLED    : y
