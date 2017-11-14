以下详细描述如何将IoT-SDK移植到SIMCOM7000C

# IOT-SDK编译篇
## 第一步:下载IoT-SDK
可以从Github获取设备端SDK(2.02及以后版本)，[https://github.com/aliyun/iotkit-embedded?spm=5176.doc42648.2.4.GVQOl4](https://github.com/aliyun/iotkit-embedded?spm=5176.doc42648.2.4.GVQOl4)

## 第二步:编译
- 首先需要在`ubuntu16.04`安装交叉编译工具链`armcc`,参考页面[https://github.com/Jumping771001/sim7000c_DAM_demo](https://github.com/Jumping771001/sim7000c_DAM_demo)
- 然后运行`make reconfig`命令选择`config.mdm9206.sim7000c`配置文件并编译 

		SELECT A CONFIGURATION:
	
		1) config.mdm9206.sim7000c  3) config.win7.mingw32
		2) config.ubuntu.x86
		#? 1
		
		SELECTED CONFIGURATION:
		
		VENDOR :   mdm9206
		MODEL  :   sim7000c
		
		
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
- 将编译的产生的`output/release/lib/libiot_sdk.a`二进制库拷贝到SIMCOM的SDK中

# sim7000c_demo移植篇
## 下载SIMCOM 二次开发包
- [点击此处](https://github.com/Jumping771001/sim7000c_DAM_demo)下载SIMCOM7000C二次开发包，

## SDK移植
- 进入IoT-SDK源码`src/import/mdm9206/example`，将`example/`下所有文件拷贝至SIMCOM开发包`src/app/src/ali`目录下
- 将IoT-SDK目录`src/sdk-impl/`所有文件拷贝至SIMCOM开发板`src/app/inc/ali`目录下
	
		目录结构
		└── src
		    ├── app
		    │   ├── inc
		    │   │   ├── ali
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
		    │   │   │   └── sdk-impl_internal.h
		    │   └── src
		    │       ├── ali
		    │       │   ├── ali_iot_demo.c
		                └── ali_iot_hal.c
- 修改`src/app/src/pal_module.c`文件,`Initialize_Samples()`调用`ALI_initialize_IOT_Demo()`
	
		--- a/src/app/src/pal_module.c
		+++ b/src/app/src/pal_module.c
		@@ -101,6 +101,7 @@ void QCLI_Thread(void *Param);
		 static qbool_t PAL_Initialize(void);
		 extern void loc_qcli_iface_init(void);
		 extern void Initialize_PSM_Demo(void);
		+extern void ALI_initialize_IOT_Demo(void);
		 /*-------------------------------------------------------------------------
		  * Function Definitions
		  *-----------------------------------------------------------------------*/
		@@ -114,6 +115,9 @@ static void Initialize_Samples(void)
		    //Initialize_Net_Demo();
		    //Initialize_Dss_Netapp_Demo();
		    Initialize_PSM_Demo();
		+/*Ali Cuijian@2017/11/10 modify for Ali iot demo BEGIN*/
		+   ALI_initialize_IOT_Demo();
		+/*Ali Cuijian@2017/11/10 modify for Ali iot demo END*/
		 }

- 修改编译脚本`build.sh`,增加宏`TS_ALI_SRC_PATH`及`TS_ALI_INC_PATH`,并连接IoT-SDK库`libiot_sdk.a`

		  1 8,9c8,9
		  2 < Local_lincense=/home/cuijian/samba_dir/ARMCompiler_506_Linux_x86_b528/license.dat
		  3 < TOOLCHAIN_PATH="/usr/local/ARM_Compiler_5.06u5/bin"
		  4 ---
		  5 > Local_lincense=@172.21.1.76
		  6 > TOOLCHAIN_PATH="/opt/QualComm/RVCT5.05b106/bin"
		  7 22,23d21
		  8 < TS_ALI_SRC_PATH="./src/app/src/ali"
		  9 < TS_ALI_INC_PATH="./src/app/inc/ali"
		 10 51c49
		 11 < export DAM_INCPATHS="-I $DAM_INC_BASE -I $DAM_INC_BASE/threadx_api -I $DAM_INC_BASE/qapi -I $TS_APP_INC_PATH  -I $TS_ALI_INC_PATH"
		 12 ---
		 13 > export DAM_INCPATHS="-I $DAM_INC_BASE -I $DAM_INC_BASE/threadx_api -I $DAM_INC_BASE/qapi -I $TS_APP_INC_PATH"
		 14 73c71
		 15 < $TOOLCHAIN_PATH/armcc -g -c $DAM_CPPFLAGS $DAM_CFLAGS $APP_CFLAGS $DAM_INCPATHS $TS_APP_SRC_PATH/*.c $TS_ALI_SRC_PATH/*.c
		 16 ---
		 17 > $TOOLCHAIN_PATH/armcc -g -c $DAM_CPPFLAGS $DAM_CFLAGS $APP_CFLAGS $DAM_INCPATHS $TS_APP_SRC_PATH/*.c
		 18 79c77
		 19 < $TOOLCHAIN_PATH/armlink -d -o $DAM_OUTPUT_PATH/$DAM_ELF_NAME --elf --ro $D    AM_RO_BASE --first txm_module_preamble.o --entry=_txm_module_thread_shell_entry --map --remove --symbols --list $DAM_OUTPUT_PATH/dam_app.map $TS_APP_OUTPUT_PATH/*.o  $DAM_LIB_PATH/$DAM_LIBNAME $DAM_LIB_PATH/$TIMER_LIBNAME $DAM_LIB_PATH/libiot_sdk.a
		 20 ---
		 21 > $TOOLCHAIN_PATH/armlink -d -o $DAM_OUTPUT_PATH/$DAM_ELF_NAME --elf --ro $DAM_RO_BASE --first txm_module_preamble.o --entry=_txm_module_thread_shell_entry --map --remove --symbols --list $DAM_OUTPUT_PATH/dam_app.map $TS_APP_OUTPUT_PATH/*.o  $DAM_LIB_PATH/$DAM_LIBNAME $DAM_LIB_PATH/$TIMER_LIBNAME

- 将`IoT-SDK`生成的`libiot_sdk.a`拷贝至二次开发包`libs/`下
- 执行编译脚本`./buidsh.sh`,即可生成可执行文件
	
		Application RO base selected = 0x42000000
		+ echo Compiling CustApp application
		Compiling CustApp application
		+ [ ! -d ./src/app/build ]
		+ [ ! -d ./bin ]
		+ /usr/local/ARM_Compiler_5.06u5/bin/armcc -E -g -DT_ARM -D__RVCT__ -D_ARM_ASM_ -DQAPI_TXM_MODULE -DTXM_MODULE -DTX_DAM_QC_CUSTOMIZATIONS -DTX_ENABLE_PROFILING -DTX_ENABLE_EVENT_TRACE -DTX_DISABLE_NOTIFY_CALLBACKS -DTX_DAM_QC_CUSTOMIZATIONS -O1 --diag_suppress=9931 --diag_error=warning --cpu=Cortex-A7 --protect_stack --arm_only --apcs=/interwork ./src/txm_module_preamble.S
		+ /usr/local/ARM_Compiler_5.06u5/bin/armcc -g -c -DT_ARM -D__RVCT__ -D_ARM_ASM_ -DQAPI_TXM_MODULE -DTXM_MODULE -DTX_DAM_QC_CUSTOMIZATIONS -DTX_ENABLE_PROFILING -DTX_ENABLE_EVENT_TRACE -DTX_DISABLE_NOTIFY_CALLBACKS -DTX_DAM_QC_CUSTOMIZATIONS -O1 --diag_suppress=9931 --diag_error=warning --cpu=Cortex-A7 --protect_stack --arm_only --apcs=/interwork txm_module_preamble_pp.S -o ./src/app/build/txm_module_preamble.o
		+ rm txm_module_preamble_pp.S
		+ /usr/local/ARM_Compiler_5.06u5/bin/armcc -g -c -DT_ARM -D__RVCT__ -D_ARM_ASM_ -DQAPI_TXM_MODULE -DTXM_MODULE -DTX_DAM_QC_CUSTOMIZATIONS -DTX_ENABLE_PROFILING -DTX_ENABLE_EVENT_TRACE -DTX_DISABLE_NOTIFY_CALLBACKS -DTX_DAM_QC_CUSTOMIZATIONS -O1 --diag_suppress=9931 --diag_error=warning --cpu=Cortex-A7 --protect_stack --arm_only --apcs=/interwork -DTARGET_THREADX -D__SIMCOM_DAM__ -I ./include -I ./include/threadx_api -I ./include/qapi -I ./src/app/inc -I ./src/app/inc/ali ./src/app/src/pal_module.c ./src/app/src/psm_demo.c ./src/app/src/qcli_module.c ./src/app/src/ali/ali_iot_demo.c ./src/app/src/ali/ali_iot_hal.c
		+ mv ali_iot_demo.o ali_iot_hal.o pal_module.o psm_demo.o qcli_module.o ./src/app/build
		+ echo Linking CustApp application
		Linking CustApp application
		+ /usr/local/ARM_Compiler_5.06u5/bin/armlink -d -o ./bin/cust_app.elf --elf --ro 0x42000000 --first txm_module_preamble.o --entry=_txm_module_thread_shell_entry --map --remove --symbols --list ./bin/dam_app.map ./src/app/build/ali_iot_demo.o ./src/app/build/ali_iot_hal.o ./src/app/build/pal_module.o ./src/app/build/psm_demo.o ./src/app/build/qcli_module.o ./src/app/build/txm_module_preamble.o ./libs/txm_lib.lib ./libs/timer_dam_lib.lib ./libs/libiot_sdk.a
		Finished: 0 information, 1 warning and 0 error messages.
		+ /usr/local/ARM_Compiler_5.06u5/bin/fromelf --bincombined ./bin/cust_app.elf --output ./bin/cust_app.bin
		Finished: 0 information, 1 warning and 0 error messages.
		+ echo CustApp application is built at ./bin/cust_app.bin
		CustApp application is built at ./bin/cust_app.bin
- 将`cust_app.bin `放入烧录工具`SIM7000_EATAPP_DT/Script/`目录下，运行烧录程序替换即可

# 使用篇
- 首先确定网络已被激活
- 使用串口工具打开`Shell`端口，输入4进入`ALI_IOT`
				
		Command List:
		  Commands:
		     1. Help
		     2. Exit
		
		  Subgroups:
		     3. PSM
		     4. ALI_IOT

- 输入`mqtt` 及 `http`可查看使用说明

		ALI_IOT> mqtt
		4: mqtt a <key> <name> <secret> or a #auth
	       c <keepalive> <clean> <timeout> or c #config
	       p <topic> <message>  #publish
	       s <topic> #subscribe
	       u <topic> #unsubscribe
	       y #yield
	       d 
	    test mqtt function
	
		ALI_IOT> http
		5: http #i <key><secret><name><id> or i#init
		       a #auth
		       p <message> #post
		       d #deinit
		    test http function
		
- mqtt 命令

		mqtt a <key> <name> <secret> or a #auth设置鉴权信息
		mqtt c <keepalive> <clean> <timeout> or c #config连接MQTT服务器
		mqtt s <topic> #subscribe 订阅topicName
		mqtt p <topic> <message>  #publish PUBLISH消息
		mqtt u <topic> #unsubscribe 取消订阅
		mqtt y #yield 消息处理
		mqtt d销毁mqtt 实例

- http 命令
	
		http #i <key><secret><name><id> or i#inithttp实例初始化
		http a #auth http鉴权
		http p <message> #post post消息
		d #deinit 销毁http实例