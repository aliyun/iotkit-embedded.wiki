以下详细描述如何将IoT-SDK移植到SIM7000C

# SIM7000C开发板介绍

## 产品介绍

![image](https://raw.githubusercontent.com/wiki/aliyun/iotkit-embedded/pics/sim7000c-intro.png)

## 产品文档

[SIM7000C_SPEC_CN-2017-9-21](https://raw.githubusercontent.com/wiki/aliyun/iotkit-embedded/docs/SIM7000C_SPEC_CN-2017-9-21.pdf)

## 二次开发软硬件环境

[软件SDK](https://github.com/SIMComHub/SIM7000C_DAM_demo)

[硬件开发板](https://market.aliyun.com/products/201200001/cmgj022417.html)

# IOT-SDK编译篇
## 第一步:下载IoT-SDK
可以从Github获取设备端SDK(2.02及以后版本)，[https://github.com/aliyun/iotkit-embedded](https://github.com/aliyun/iotkit-embedded)

## 第二步:编译
- 首先需要在`ubuntu16.04`安装交叉编译工具链`armcc`,参考页面[https://github.com/SIMComHub/SIM7000C_DAM_demo](https://github.com/SIMComHub/SIM7000C_DAM_demo), 确保armcc可以运行

        $ armcc
        Warning: C9931W: Your license for feature compiler5 will expire ...
        Product: ARM Compiler 5.06
        Component: ARM Compiler 5.06 update 5 (build 528)
        Tool: armcc [4d3621]
        For evaluation purposes only
        Software supplied by: ARM Limited

        Usage:         armcc [options] file1 file2 ... filen
        Main options:

- 接着新增对应的配置文件

        $ cp -vf doc/config.mdm9206.sim7000c src/configs

- 然后运行`make reconfig`命令选择`config.mdm9206.sim7000c`配置文件并编译 

		SELECT A CONFIGURATION:

		1) config.mdm9206.sim7000c  3) config.win7.mingw32
		2) config.ubuntu.x86
		#? 1
		
		SELECTED CONFIGURATION:
		
		VENDOR :   mdm9206
		MODEL  :   SIM7000C
		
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

- 将编译的产生的`output/release/lib/libiot_sdk.a`二进制库拷贝到SIM7000C的SDK中

# SIM7000C_demo移植篇
## 下载SIM7000C 二次开发包
- [点击此处](https://github.com/SIMComHub/SIM7000C_DAM_demo)下载SIM7000C二次开发包

## SDK移植
- 进入IoT-SDK目录`src/import/mdm9206/example`，将`example/`下所有文件拷贝至SIM7000C开发包`src/app/src/iotkit`目录下
- 将IoT-SDK目录`src/sdk-impl/`及`src/import/mdm9206/include/`所有文件拷贝至SIM7000C开发包`src/app/inc/iotkit`目录下

        目录结构
        └── src
            ├── app
            │   ├── inc
            │   │   ├── iotkit
            │   │   │   ├── exports
            │   │   │   │   ├── iot_export_coap.h
            │   │   │   │   ├── iot_export_errno.h
            │   │   │   │   ├── iot_export_http.h
            │   │   │   │   ├── iot_export_mqtt.h
            │   │   │   │   ├── iot_export_ota.h
            │   │   │   │   └── iot_export_shadow.h
            │   │   │   ├── imports
            │   │   │   │   ├── iot_import_coap.h
            │   │   │   │   ├── iot_import_config.h
            │   │   │   │   ├── iot_import_dtls.h
            │   │   │   │   └── iot_import_ota.h
            │   │   │   ├── iot_export.h
            │   │   │   ├── iot_import.h
            │   │   │   ├── sdk-impl.c
            │   │   │   ├── sdk-impl_internal.h
            |   |   |   ├── qapi_ali_iot_txm_base.h
            |   |   |   ├── qapi_txm_base.h
            |   |   |   ├── qapi_ali_iot.h
            |   |   |   └── txm_module.h 
            │   └── src
            │          ├── iotkit
            │          │   ├── iotkit_demo.c
                           └── iotkit_hal.c

- 修改`src/app/src/pal_module.c`文件,`Initialize_Samples()`函数中初始化`Initialize_IoTKit_Demo()`

		--- a/src/app/src/pal_module.c
		+++ b/src/app/src/pal_module.c
		@@ -101,6 +101,7 @@ void QCLI_Thread(void *Param);
		 static qbool_t PAL_Initialize(void);
		 extern void loc_qcli_iface_init(void);
		 extern void Initialize_PSM_Demo(void);
		+extern void Initialize_IoTKit_Demo(void);
		 /*-------------------------------------------------------------------------
		  * Function Definitions
		  *-----------------------------------------------------------------------*/
		@@ -114,6 +115,7 @@ static void Initialize_Samples(void)
		    //Initialize_Net_Demo();
		    //Initialize_Dss_Netapp_Demo();
		    Initialize_PSM_Demo();
		+   Initialize_IoTKit_Demo();
		 }

- 将`IoT-SDK`生成的`libiot_sdk.a`拷贝至二次开发包`libs/`目录下
- 根据实际环境修改脚本`iot_build.sh`,配置`Local_lincense`及`TOOLCHAIN_PATH`，可参考[ReadMe](https://github.com/SIMComHub/SIM7000C_DAM_demo)
- `iot_build.sh`脚本`export DAM_CPPFLAGS`增加宏`-DSIM7000C_DAM`

                export DAM_CPPFLAGS="-DT_ARM -D__RVCT__ -D_ARM_ASM_ -DQAPI_TXM_MODULE -DTXM_MODULE -DTX_DAM_QC_CUSTOMIZATIONS -DTX_ENABLE_PROFILING -DTX_ENABLE_EVENT_TRACE -DTX_DISABLE_NOTIFY_CALLBACKS -DTX_DAM_QC_CUSTOMIZATIONS -DSIM7000C_DAM"
- 环境配置完成，执行编译脚本`./iot_build.sh`
	
		Application RO base selected = 0x42000000
		+ echo Compiling CustApp application
		Compiling CustApp application
		+ [ ! -d ./src/app/build ]
		+ [ ! -d ./bin ]
		+ /usr/local/ARM_Compiler_5.06u5/bin/armcc -E -g -DT_ARM -D__RVCT__ -D_ARM_ASM_ -DQAPI_TXM_MODULE -DTXM_MODULE -DTX_DAM_QC_CUSTOMIZATIONS -DTX_ENABLE_PROFILING -DTX_ENABLE_EVENT_TRACE -DTX_DISABLE_NOTIFY_CALLBACKS -DTX_DAM_QC_CUSTOMIZATIONS -DSIM7000C_DAM -O1 --diag_suppress=9931 --diag_error=warning --cpu=Cortex-A7 --protect_stack --arm_only --apcs=/interwork ./src/txm_module_preamble.S
		+ /usr/local/ARM_Compiler_5.06u5/bin/armcc -g -c -DT_ARM -D__RVCT__ -D_ARM_ASM_ -DQAPI_TXM_MODULE -DTXM_MODULE -DTX_DAM_QC_CUSTOMIZATIONS -DTX_ENABLE_PROFILING -DTX_ENABLE_EVENT_TRACE -DTX_DISABLE_NOTIFY_CALLBACKS -DTX_DAM_QC_CUSTOMIZATIONS -DSIM7000C_DAM -O1 --diag_suppress=9931 --diag_error=warning --cpu=Cortex-A7 --protect_stack --arm_only --apcs=/interwork txm_module_preamble_pp.S -o ./src/app/build/txm_module_preamble.o
		+ rm txm_module_preamble_pp.S
		+ /usr/local/ARM_Compiler_5.06u5/bin/armcc -g -c -DT_ARM -D__RVCT__ -D_ARM_ASM_ -DQAPI_TXM_MODULE -DTXM_MODULE -DTX_DAM_QC_CUSTOMIZATIONS -DTX_ENABLE_PROFILING -DTX_ENABLE_EVENT_TRACE -DTX_DISABLE_NOTIFY_CALLBACKS -DTX_DAM_QC_CUSTOMIZATIONS -DSIM7000C_DAM -O1 --diag_suppress=9931 --diag_error=warning --cpu=Cortex-A7 --protect_stack --arm_only --apcs=/interwork -DTARGET_THREADX -D__SIMCOM_DAM__ -I ./include -I ./include/threadx_api -I ./include/qapi -I ./src/app/inc -I ./src/app/inc/iotkit ./src/app/src/pal_module.c ./src/app/src/psm_demo.c ./src/app/src/qcli_module.c ./src/app/src/iotkit/iotkit_demo.c ./src/app/src/iotkit/iotkit_hal.c
		+ mv iotkit_demo.o iotkit_hal.o pal_module.o psm_demo.o qcli_module.o ./src/app/build
		+ echo Linking CustApp application
		Linking CustApp application
		+ /usr/local/ARM_Compiler_5.06u5/bin/armlink -d -o ./bin/cust_app.elf --elf --ro 0x42000000 --first txm_module_preamble.o --entry=_txm_module_thread_shell_entry --map --remove --symbols --list ./bin/dam_app.map ./src/app/build/iotkit_demo.o ./src/app/build/iotkit_hal.o ./src/app/build/pal_module.o ./src/app/build/psm_demo.o ./src/app/build/qcli_module.o ./src/app/build/txm_module_preamble.o ./libs/txm_lib.lib ./libs/timer_dam_lib.lib ./libs/libiot_sdk.a
		Finished: 0 information, 1 warning and 0 error messages.
		+ /usr/local/ARM_Compiler_5.06u5/bin/fromelf --bincombined ./bin/cust_app.elf --output ./bin/cust_app.bin
		Finished: 0 information, 1 warning and 0 error messages.
		+ echo CustApp application is built at ./bin/cust_app.bin
		CustApp application is built at ./bin/cust_app.bin

- 将`cust_app.bin `放入烧录工具`SIM7000_EATAPP_DT/Script/`目录下，运行烧录程序替换即可

![image](https://raw.githubusercontent.com/wiki/aliyun/iotkit-embedded/pics/sim7000c-burn.png)

# 使用篇
- 首先确定网络已被激活
- 使用串口工具打开SIM7000C UART3端口

![image](https://raw.githubusercontent.com/wiki/aliyun/iotkit-embedded/pics/sim7000c-sscom32.png)

- 输入4进入`IoTKit`
				
		Command List:
		  Commands:
		     1. Help
		     2. Exit
		
		  Subgroups:
		     3. PSM
		     4. IoTKit

- 输入mqtt 及 http可查看使用说明

		IoTKit> mqtt
		4: mqtt a <key> <name> <secret> or a # auth
	       c <keepalive> <clean> <timeout> or c # config
	       p <topic> <message>  # publish
	       s <topic> # subscribe
	       u <topic> # unsubscribe
	       y # yield
	       d 
	    test mqtt function
	
		IoTKit> http
		5: http # i <key><secret><name><id> or i # init
		       a # auth
		       p <message> # post
		       d # deinit
		    test http function
		
- mqtt 命令

		mqtt a <key> <name> <secret> or a # auth设置鉴权信息
		mqtt c <keepalive> <clean> <timeout> or c # config连接MQTT服务器
		mqtt s <topic> # subscribe 订阅topicName
		mqtt p <topic> <message>  # publish PUBLISH消息
		mqtt u <topic> # unsubscribe 取消订阅
		mqtt y # yield 消息处理
		mqtt d # 销毁mqtt 实例

- http 命令
	
		http # i <key><secret><name><id> or i#inithttp实例初始化
		http a # auth http鉴权
		http p <message> # post post消息
		http d # deinit 销毁http实例
