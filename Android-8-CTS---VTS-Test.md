Android 8 CTS / VTS Test
1. CTS 测试
1.1 CTS 测试套件
1.1.1 测试套件介绍
1.1.2 CTS测试套件的准备
1.2 测试板子的设置
1.3 CTS测试命令
2. VTS测试
Information about VTShttps://codelabs.developers.google.com/codelabs/android-vts/
其他vts测试plan
如何在User版本中开启root权限
Android 8 CTS / VTS Test
//depot/Documents/ZH_Android/Documents/TataElxsi/Doc/ReleaseDoc/Phase1_M2_Release/Test/ALi_Android_VTS_CTS_Setup.docx

Edit this section
1. CTS 测试
注意： CTS测试，平台需要使用 user 版本的软件。

Edit this section
1.1 CTS 测试套件Edit this section
1.1.1 测试套件介绍
https://source.android.google.cn/compatibility/cts/

Edit this section
1.1.2 CTS测试套件的准备
可以直接下载
https://source.android.google.cn/compatibility/cts/downloads#android-80

如果不能下载，可以自己编译出来。

编译方法：

$ source build/envsetup.sh
$ lunch aosp_m3755-userdebug  
$ make cts -j16
编译结果在目录：

aosp/out/host/linux-x86/cts/android-cts
Edit this section
1.2 测试板子的设置
https://source.android.google.cn/compatibility/cts/setup

Edit this section
1.3 CTS测试命令
https://source.android.google.cn/compatibility/cts/run#using-cts-v2

运行前記得先將User_data_Patrition重新燒錄 以免影響VTS CTS驗證結果.

运行
直接在AOSP根目录下运行(要先source source build/envsetup.sh lunch aosp_m3755-userdebug)

$ cts-tradefed
> run cts

这个命令运行所有的测试cases
列出所有模块名字

>list m
测试某个模块

> run cts -m module_name
测试某个用例

>run cts -m module_name --test test_case_name
加上--skip-preconditions --disable-reboot选项：

CTS测试需要连接外网，并且访问Google网站，

加上这个选项，使cts不会去检查运行的先决条件，运行cts的单项测试会加快很多。

如：
> run cts --module CtsSimpleperfTestCases --test IOEventLoop#periodic --skip-preconditions --disable-reboot
测试之前需要确认，平台端的Developer选项中，USB ADB的所有选项打开。

可通过USB ADB测试
也可以通过Ethernet ADB测试，设置与平常使用ADB相同

Edit this section
2. VTS测试Edit this section
Information about VTS
https://codelabs.developers.google.com/codelabs/android-vts/
VTS 测试，平台需要使用 userdebug 版本的软件。

VTS测试环境配置见附件：

VTS测试套件:

手动编译，与CTS类似

$ source build/envsetup.sh
$ lunch aosp_m3755-userdebug  
$ make vts -j16
编译结果目录

aosp/out/host/linux-x86/cts/android-vts
进行VTS测试
cd 到android-vts/tools目录，运行vts
./vts-tradefed
运行全部模块

run vts
运行单个模块

run vts -m mode_name
run vts -m VtsKernelLtp
Edit this section
其他vts测试plan
vts test plan cannot run issue

CTS需要一个打的存储空间存储媒体文件，他使用的默认路径是/sdcard,这个目录默认链接到内置存储卡，
因为内置内存卡空间比较小，需要连接到usb/或则mmc，需要修改ramdisk的sdcard链接路径，
然后重新制作ramdisk

删除root目录下的sdcard文件，
ln -s sdcard /storage/6165-3734(mmc或u盘每个都关在目录都不一样，需要根据对应的设备制作链接文件）
运行单个模块单个case

run vts -m mode_name -t test_case_name
run vts -m VtsKernelLtp -t mm.thp01_32bit
出现adb异常问题，可通过串口查看错误信息，ubuntu设置串口输出：
1，安装模拟软件

sudo apt-get install minicom
2，配置方法
1)进入minicom

sudo minicom -s

2)选择Serial port setup，然后按enter键
3)输入A，修改为/dev/ttyUSB0
4)输入E，修改波特率（根据串口特性修改），我的默认ok(115200 8N1)
5)输入F，设为NO,取消硬件控制
6)输入G，设备YES，使用软件控制，然后按enter键
7)步骤5),6)两步的作用就是能在串口输出的终端能输入命令
8)选择Save setup as dlf，按enter键后需要有保存成功的提示
9)选择exit，这样就进入minicom串口终端了，可以看到串口输出的信息
3，在串口终端使用ls命令，可以查看设备的文件结构

Edit this section
如何在User版本中开启root权限
https://blog.csdn.net/qq_1223113455/article/details/52873474

注意事项：

测试vts时，需要修改两个地方：

1.需要更新vts测试套件testcases里边的config文件,即：

把\\alinet\zh\TMP\iris_chen\vts-test-reminder-tips\vts_testcases_config_update\这个目录下的4个config文件拷贝替换到：测试vts电脑中的android-vts/testcases/这个目录下；

2.把\\alinet\zh\TMP\iris_chen\vts-test-reminder-tips\vts_pypi 这个文件夹 拷贝到 测试vts电脑的home目录下，

然后更新 测试vts电脑的home目录下的文件： .bashrc ， 加入 export VTS_PYPI_PATH = ~/vts_pypi 这句话。

Edit attached files
ALi_Android_VTS_Setup.docx (57.8 KB) Delete Ifan.Zhou, 03/08/2018 10:42 AM