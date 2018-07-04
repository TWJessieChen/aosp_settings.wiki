How To Add HIDL HAL for Vendor
1. 在合适的目录添加 HAL
2. 为新创建的HAL添加.hal文件
2.1 手动编写，可以参考语法
2.2 自动从c语言头文件生成
3. 生成/更新 makefile
4. 使用hidl-gen工具生成Interface的实现源文件
4.1 配置package和生成文件的目标路径
4.2 生成的命令
4.3 生成编译源文件的makefile执行命令
5. 编写对应的Service.cpp, .rc, 以及修改Android.bp
5.1 编写service.cpp
5.2 增加.rc
5.3 修改makefile （注意）
6. 在device-common.mk中启用
7. Sepolicy的配置
8. 相关的Redmine Item
Edit this section
1. 在合适的目录添加 HAL
1. vendor/ali/hardware 下面

vendor/ali/hardware/
|-- interfaces
`-- libhardware
    |-- include
    `-- modules

2. device/ali/m3755 下面
3. 其他

以 vendor/ali/hardware/interfaces 目录下创建为例
首先，需要给所创建的HAL起名字+合适的版本号

如创建mytest 1.0版本的HAL

vendor/ali/hardware/interfaces/mytest/1.0/default


注意：这里一步需要将所有需要的目录都建立好，不然生成的Makefile可能不会包含到后面新增的目录。
Edit this section
2. 为新创建的HAL添加.hal文件
HIDL HAL的Interface是通过.hal文件来描述的，所以要先给每一个Service写对应的.hal

Edit this section
2.1 手动编写，可以参考语法
具体语法可以参考官方文档。

如这里增加两个Interface

ISampleTest1.hal
ISampleTest2.hal
types.hal

一个.hal里面定一个Service Interface
types.hal 用于定义一些公共的类型（其他.hal公共使用的）

注意：

编写的时候
1. package必须写
2. interface声明的类名一定要是I开头。

如这里几个hal的内容

types.hal 没有定义公共类型

package vendor.ali.mytest@1.0;

ISampleTest1.hal

package vendor.ali.mytest@1.0;

interface ISampleTest1 {

    test1API() generates (int32_t ret);
};

ISampleTest2.hal

package vendor.ali.mytest@1.0;

interface ISampleTest2 {

    test2API() generates (int32_t ret);
};

Edit this section
2.2 自动从c语言头文件生成Edit this section
3. 生成/更新 makefile
hidl-gen工具默认是没有编译的，第一次需要在aosp里面编译

make hidl-gen
这一步需要通过脚本来完成。

官方文档要求，如果不是在hardware/interfaces下面的HAL，需要在HAL的根目录下，参考 hardware/interfaces/update-makefiles.sh 写一个自己的脚本，来完成生成/更新makefile的工作。

如这里在vendor/ali/hardware/interfaces下面增加这个脚本 update-makefiles.sh

#!/bin/bash

source system/tools/hidl/update-makefiles-helper.sh

do_makefiles_update \
  "vendor.ali:vendor/ali/hardware/interfaces" \
  "android.hidl:system/libhidl/transport" 
里面do_makefiles_update 的第一个参数要做修改：

从原来的   
     "android.hardware:hardware/interfaces" \
改成
     "vendor.ali:vendor/ali/hardware/interfaces" \

然后，需要从AOSP 根目录运行这个脚本进行更新

${AOSP}/vendor/ali/hardware/interfaces/update-makefiles.sh

执行之后，mytest/1.0 下就会生成 makefile

interfaces/mytest/Android.bp
interfaces/mytest/1.0/Android.bp
interfaces/mytest/1.0/Android.mk

目录结构如下

interfaces/
|-- mytest
|   |-- 1.0
|   |   |-- Android.bp            <--------------------
|   |   |-- Android.mk            <--------------------
|   |   |-- ISampleTest1.hal
|   |   |-- ISampleTest2.hal
|   |   `-- types.hal
|   `-- Android.bp                <--------------------
`-- update-makefiles.sh
这些生成的makefile不要改动。

Edit this section
4. 使用hidl-gen工具生成Interface的实现源文件
hidl-gen工具默认是没有编译的，第一次需要在aosp里面编译

make c2hal ?
Edit this section
4.1 配置package和生成文件的目标路径
通常设置PACKAGE变量名和LOC变量名即可

如在SHELL中直接设置

PACKAGE=vendor.ali.mytest@1.0
LOC=vendor/ali/hardware/interfaces/mytest/1.0/default
注意：

PACKAGE名字一般就是前面定义的package名字，这个一定要匹配。

目标路径，一般指定为default
Edit this section
4.2 生成的命令
hidl-gen -o $LOC -Lc++-impl -rvendor.ali:vendor/ali/hardware/interfaces -randroid.hidl:system/libhidl/transport $PACKAGE

参数说明

usage: hidl-gen -o output-path -L <language> (-r interface-root)+ fqname+
         -o output path
         -L <language> (one of c++ c++-headers c++-sources export-header c++-impl java java-constants vts makefile androidbp androidbp-impl hash)
         -r package:path root (e.g., android.hardware:hardware/interfaces)
执行之后，在mytest/1.0/default目录下生成对应的文件

interfaces/mytest/1.0/default/SampleTest1.h
interfaces/mytest/1.0/default/SampleTest1.cpp
interfaces/mytest/1.0/default/SampleTest2.h
interfaces/mytest/1.0/default/SampleTest2.cpp

目录结构如下

interfaces/
|-- mytest
|   |-- 1.0
|   |   |-- Android.bp
|   |   |-- Android.mk
|   |   |-- default
|   |   |   |-- SampleTest1.cpp                              <--------------------
|   |   |   |-- SampleTest1.h                                <--------------------
|   |   |   |-- SampleTest2.cpp                              <--------------------
|   |   |   `-- SampleTest2.h                                <--------------------
|   |   |-- ISampleTest1.hal
|   |   |-- ISampleTest2.hal
|   |   `-- types.hal
|   `-- Android.bp
`-- update-makefiles.sh
Edit this section
4.3 生成编译源文件的makefile
执行命令
hidl-gen -o $LOC -Landroidbp-impl -rvendor.ali:vendor/ali/hardware/interfaces -randroid.hidl:system/libhidl/transport $PACKAGE

生成了makefile

interfaces/mytest/1.0/default/Android.bp

Edit this section
5. 编写对应的Service.cpp, .rc, 以及修改Android.bpEdit this section
5.1 编写service.cpp
工具不会生成Service.cpp，需要自己编写，可以参考现有的service.cpp。

如这里添加service.cpp

#define LOG_TAG "vendor.ali.mytest@1.0-service" 

#include <vendor/ali/mytest/1.0/ISampleTest1.h>
#include <vendor/ali/mytest/1.0/ISampleTest2.h>
#include <hidl/LegacySupport.h>

using vendor::ali::mytest::V1_0::ISampleTest1;
using vendor::ali::mytest::V1_0::ISampleTest2;
using android::hardware::configureRpcThreadpool;
using android::hardware::joinRpcThreadpool;
using android::hardware::registerPassthroughServiceImplementation;
using android::sp;
using android::status_t;
using android::OK;

int main() {
    status_t status = OK;

    configureRpcThreadpool(10, true);

    status = registerPassthroughServiceImplementation<ISampleTest1>();

    LOG_ALWAYS_FATAL_IF(status != OK, "Could not register ISampleTest1");

    status = registerPassthroughServiceImplementation<ISampleTest2>();

    LOG_ALWAYS_FATAL_IF(status != OK, "Could not register ISampleTest1");

    joinRpcThreadpool();
    return 0;
}

这里将多个Service添加到这个进程中。

Edit this section
5.2 增加.rc
增加文件

interfaces/mytest/1.0/default/vendor.ali.mytest@1.0-service.rc
内容为（这个文件会被安装在平台的vendor/etc/init下）

service mytest-hal-1-0 /vendor/bin/hw/vendor.ali.mytest@1.0-service
    class hal
    user system
    group system

Edit this section
5.3 修改makefile （注意）
首先，需要在interfaces/mytest/1.0/defaultAndroid.bp中添加编译service.cpp的部分

cc_binary {
    proprietary: true,
    defaults: ["hidl_defaults"],
    relative_install_path: "hw",
    name: "vendor.ali.mytest@1.0-service",
    init_rc: ["vendor.ali.mytest@1.0-service.rc"],
    srcs: ["service.cpp"],

    cflags: [
        "-Wall",
        "-Werror",
    ],

    shared_libs: [
        "libbase",
        "libcutils",
        "liblog",
        "libdl",
        "libutils",
        "libhardware",
        "libhidlbase",
        "libhidltransport",
        "libutils",
        "vendor.ali.mytest@1.0_vendor",
    ],

}
注意： _vendor

这里的 shared_libs 里面，设置依赖的package是  vendor.ali.mytest@1.0_vendor

同时应该将这个Android.bp中，编译 "vendor.ali.mytest@1.0-impl",的部分，也将依赖package从  vendor.ali.mytest@1.0 改为 vendor.ali.mytest@1.0_vendor
原因：

interfaces/mytest/1.0/Android.bp Makefile生产的时候，因为不是android.hardware的package，里面设置了可以编译两种类型的so库

- vendor.ali.mytest@1.0          如果interfaces/mytest/1.0/default/Android.bp 中使用这个，则编译的时候，就生成vendor.ali.mytest@1.0.so， 并且会被安装到system/lib下面
- vendor.ali.mytest@1.0_vendor   如果interfaces/mytest/1.0/default/Android.bp 中使用这个，则编译的时候，就生成vendor.ali.mytest@1.0_vendor.so， 并且会被安装到vendor/lib下面

显然，对于vendor的hal，应该被安装到vendor/lib下面才对。
Edit this section
6. 在device-common.mk中启用
编辑 device/ali/m3755/在device-common.mk中启用，增加

PRODUCT_PACKAGES += \
        vendor.ali.mytest@1.0-impl \
        vendor.ali.mytest@1.0-service

这样来选中编译这个hal

Edit this section
7. Sepolicy的配置
在device/ali/m3755/sepolicy目录下配置

这是alitvinput例子的相关sepolicy配置

device/ali/m3755/sepolicy/private/hwservice_contexts:vendor.ali.mytest::ISampleTest1                  u:object_r:hal_mytest_hwservice:s0
device/ali/m3755/sepolicy/private/hwservice_contexts:vendor.ali.mytest::ISampleTest2                  u:object_r:hal_mytest_hwservice:s0
device/ali/m3755/sepolicy/private/system_server.te:hal_client_domain(system_server, hal_mytest)
device/ali/m3755/sepolicy/public/hwservice.te:type hal_mytest_hwservice, hwservice_manager_type;
device/ali/m3755/sepolicy/public/hal_mytest.te:binder_call(hal_mytest_client, hal_mytest_server)
device/ali/m3755/sepolicy/public/hal_mytest.te:binder_call(hal_mytest_server, hal_mytest_client)
device/ali/m3755/sepolicy/public/hal_mytest.te:add_hwservice(hal_mytest_server, hal_mytest_hwservice)
device/ali/m3755/sepolicy/public/hal_mytest.te:allow hal_mytest_client hal_mytest_hwservice:hwservice_manager find;
device/ali/m3755/sepolicy/public/hal_mytest.te:allow platform_app hal_mytest_hwservice:hwservice_manager find;
device/ali/m3755/sepolicy/public/attributes:attribute hal_mytest;
device/ali/m3755/sepolicy/public/attributes:attribute hal_mytest_client;
device/ali/m3755/sepolicy/public/attributes:attribute hal_mytest_server;
device/ali/m3755/sepolicy/vendor/hal_mytest_default.te:type hal_mytest_default, domain;
device/ali/m3755/sepolicy/vendor/hal_mytest_default.te:hal_server_domain(hal_mytest_default, hal_mytest)
device/ali/m3755/sepolicy/vendor/hal_mytest_default.te:type hal_mytest_default_exec, exec_type, vendor_file_type, file_type;
device/ali/m3755/sepolicy/vendor/hal_mytest_default.te:init_daemon_domain(hal_mytest_default)
device/ali/m3755/sepolicy/vendor/hal_mytest_default.te:allow platform_app hal_mytest_default:binder {call transfer};
device/ali/m3755/sepolicy/vendor/hal_mytest_default.te:allow hal_mytest_default sysfs:dir open;
device/ali/m3755/sepolicy/vendor/hal_mytest_default.te:allow hal_mytest_default sysfs:dir read;
device/ali/m3755/sepolicy/vendor/hal_mytest_default.te:allow hal_mytest_default sysfs:file read;
device/ali/m3755/sepolicy/vendor/hal_mytest_default.te:allow hal_mytest_default sysfs:file open;
device/ali/m3755/sepolicy/vendor/hal_mytest_default.te:allow hal_mytest_default sysfs:file write;
device/ali/m3755/sepolicy/vendor/hal_mytest_default.te:allow hal_mytest_default sysfs:file getattr;
device/ali/m3755/sepolicy/vendor/file_contexts:/(vendor|system/vendor)/bin/hw/vendor\.ali\.mytest@1\.0-service             u:object_r:hal_mytest_default_exec:s0
Edit this section
8. 相关的Redmine Item
HIDL的callback #88276
HIDL的返回值，多个返回值，传出参数问题 #88275

Edit attached files
sample_hal.rar (9.92 KB) Delete davy.wu, 12/14/2017 11:06 AM