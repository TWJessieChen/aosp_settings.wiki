AOSP = Android Open Source Project


P4

1qaz2wsx




This is a leanback style tv launcher(minSdkVersion 17)

https://github.com/JackyAndroid/AndroidTVLauncher

=================================================================

Android TV Leanback Support Library sample app

https://github.com/googlesamples/androidtv-Leanback






=================================================================
常用 adb 指令大全

adb devices (顯示目前有多少個模擬器正在執行) 
adb devices -l  (顯示目前有多少個模擬器正在執行, 更詳細的資料)

adb devices

adb -s "<deviceIDfromlist>" install "<path-to-apk>"

adb push  <local> <remote>          - 複製電腦端檔案/資料夾到 SD 卡
adb push J:\software\software\android\download\apk\line.apk  /storage/external_SD/apk

adb push i:\software\software\android\download\apk\gps_map\naviking\NaviKingMap201505\NaviKingMap  /storage/external_SD/Android/data/com.kingwaytek/files/NaviKingMap

adb pull  <remote> [<local>]        - 從SD 卡複製檔案/資料夾到 電腦端
adb pull /sdcard/cwm_6.0.4.7.recovery.img  .\cwm_6.0.4.7.recovery.img

adb reboot (手機重新開機)
adb reboot recovery (手機重新開機，進入recovery 模式)
adb reboot fastboot   (手機重新開機，進入fastboot 模式)


adb shell (進入 Android 系統指令列模式)

常用的shell 指令(跟 linux相同)

dmesg  - 查看 Android Linux Kernel 運作訊息
 ls - 顯示檔案目錄
 cd - 進入目錄
rm - 刪除檔案
 mv - 移動檔案
mkdir - 產生目錄
 rmdir - 刪除目錄
su - 使用 root權限
pwd - 顯示目前路徑名稱
dd - 複製與轉換檔案  copy and convert a file
        if : input file  (輸入檔案)    of :  output file (輸出檔案)
dd if=/sdcard/cwm6.0.4.7.recovery.img of=/dev/block/platform/msm_sdcc.1/by-name/recovery



=================================================================================================================

Dear Dave:
	 Sorry
	帳號已經於5月建置OK

server host     : tpsa11
server ip       : 192.168.201.11
user name       : jessie.chen
passwd          : 1234
sambda passwd   : 1234


Dong 提供 :
repo init -u git://192.168.9.200/mirror/platform/manifest -b refs/tags/android-8.0.0_r4 --repo-url=git://192.168.9.200/mirror/tools/repo.git

TPE
repo init -u git://192.168.201.1/mirror/platform/manifest -b refs/tags/android-8.0.0_r4 --repo-url=git://192.168.201.1/mirror/tools/repo.git

repo sync -j16


make -j8 

chmod 644 
==================================================================================================================================

Uninstall apk (不太需要執行這段command，移除不需要執行的apk用法):

1.adb shell

2.pm list packages | grep '<OEM/Carrier/App Name>

3.pm uninstall -k --user 0 <name of package>

4.exit

(直接換掉apk就可以了,system/priv-app/TvSettingsAli/, 底下的apk)
push apk SOP : 

1.adb remount

2.adb shell

3.cd /system/priv-app

4.rm -r XXX.apk

5.exit

6.adb remount

7.adb push ./XXX_X.apk /system/priv-app

8.adb shell

9.cd  /system/priv-app

10.chmod 777 XXX_X.apk

11.exit

12.adb reboot

///多台的時後
adb -s XXXXXXXXXX remount 

adb -s XXXXXXXXXX shell

adb -s XXXXXXXXXX push ./XXX_X.apk /system/priv-app


==================================================================================================================================

當下command mm -B 回傳有問題的時候，
請麻煩以下command 需要下!!!

註記 : 
Command :
$ source build/envsetup.sh
$ lunch aosp_x86-eng #(or pick your favorite lunch target)
$ make

////// 以下是給android studio使用

$ mmm development/tools/idegen/
$ development/tools/idegen/idegen.sh
Result : 
android.ipr (IntelliJ / Android Studio)
android.iml (IntelliJ / Android Studio)

==================================================================================================================================

repo init -u git://192.168.201.1/aosp/develop/manifest -b android-master --repo-url=git://192.168.201.1/mirror/tools/repo.git

repo init -u git://192.168.201.1/aosp/develop/manifest -b android-8.0.0_r4-ddk7.2-dvb --repo-url=git://192.168.201.1/mirror/tools/repo.git


vim .repo/manifests/default.xml

repo forall -p -c 'git log --oneline -3'

==================================================================================================================================

add jar to aosp build pwd : 

1.AOSP/prebuilts/misc/common/XXX_finder/
2.add Android.mk
3.include $(CLEAR_VARS)
  LOCAL_PREBUILT_STATIC_JAVA_LIBRARIES:=XXX_finder.jar:src/libs/nxpnfclib.jar
  include $(BUILD_MULTI_PREBUILT)

==================================================================================================================================

***repo其實就是管理眾多git與專案的工具，他本身是用python所構成


repo init ……                             -->初始化需要下载的分支  
  
repo sync                                  -->下载整个工程代码  
  
repo sync + git仓路径                      -->只下载某个git仓代码(git仓路径可以参考.repo下的manifest.xml文件)  

repo start + 分支名称 --all                -->为工程里每一个git仓新建一个本地分支，并切换到该分支上  
  
repo status                                -->查看当前工程的每一个git仓的状态，可将结果重定向至一个txt文件，  
  
                                            方便查看：repo status > projectStatus.txt  
  
repo forall -c "git 命令"                 -->为工程里每一个git仓执行相同的git命令  


==================================================================================================================================

git push origin master (branch name)

git remote -v

git remote add origin git@10.41.150.236:/aosp/develop/device/ali/m3755(remote server ip 跟 資料夾位置)

origin  git@10.41.150.236:/aosp/develop/device/ali/m3755 (fetch)
origin  git@10.41.150.236:/aosp/develop/device/ali/m3755 (push)
shsa01-git      git://192.168.9.200/aosp/develop/device/ali/m3755 (fetch)
shsa01-git      git://192.168.9.200/aosp/develop/device/ali/m3755 (push)

git push origin

==================================================================================================================================

Git: Merge a single commit from another branch
This is called "cherry-picking".

COPY
git cherry-pick commit_sha1

==================================================================================================================================

git status                                 -->查看当前git仓的状态，是否有文件被更新、修改等  
  
git log                                    -->查看当前git仓的所有提交log  
  
repo sync .                                -->同步当前git仓，如果当前仓工作区的某个文件有未提交的修改，则以当  
  
                                            前文件为准，不会强制与服务器同步该文件。该命令与在工程根目录下执  
  
                                            行：repo sync + git仓路径 效果一样,注意 repo sync 后面带一个'.'  
  
git branch + 分支名称                      -->新建一个本地分支  
  
git branch -a                              -->查看所有分支，包括本地分支和远程分支，不加-a，只查看本地分支  
  
git checkout + 本地分支名称                -->切换到某个本地分支上  
  
git branch -D + 本地分支名称               -->删除某个本地分支  
  
git add .                                  -->提交当前git仓下的所有修改  
  
git commit -am "修改记录"                  -->将修改提交至缓冲区，并为修改添加修改记录  
  
repo upload .                              -->将修改提交至gerrit服务器评审  
[plain] view plain copy


git tag                                   -->显示当前git仓里的所有tag列表。  
  
git tag -n<num>                           -->显示tag列表的同时，显示说明，<num>为需要显示多少行说明内容。  
  
git tag -l v2*                            -->使用通配符对tag列表进行过滤，比如只显示以“v2”开头的tag。  
  
git tag -a  <tagname> [<commitID>]        -->为git仓打一个tag（版本号），commitID如果不指定，会基于最新的提交  
  
                                             创建tag；如果给定某个commit ID，则会以该提交创建tag。该命令运行  
  
                                             后，会弹出一个编辑窗口，用于输入对该tag的说明。  
  
git tag -m <msg> <tagname> [<commitID>]   -->同上一个命令，区别在于tag的说明直接在命令行中给出<msg>,运行后不  
  
                                             会弹出编辑窗口。  
  
git tag -d <tagname>                      -->删除已创建的tag，不可恢复，慎用！  



adb -s 7f1c864e shell

input text "XXXX"




==================================================================================================================================

如何include .jar檔(第三方jar包) 到專案中，
以下這段不是走prebuilts/misc/common/底下模式，
而是在各自apk底下include .jar檔

//引用的jar包不只有一個的時候，寫法以下!!!

LOCAL_STATIC_JAVA_LIBRARIES := okhttp okio



include $(BUILD_PACKAGE) 

***以下這段一定要在include $(BUILD_PACKAGE) 之後寫才行!!!

##################################################

include $(CLEAR_VARS)

LOCAL_PREBUILT_STATIC_JAVA_LIBRARIES := okhttp:libs/okhttp.jar \
                                        okio:libs/okio.jar

include $(BUILD_MULTI_PREBUILT)

include $(call all-makefiles-under,$(LOCAL_PATH))


==================================================================================================================================


Dear Jessie
若是沒有WIFI/BT的DONGLE
BlueTooth相關設定:拿掉.....

Part 1
	
  X:\dvb_branch\dvbaosp\device\ali\m3755\BoardConfigCommon.mk (3 hits)
	Line 19: BOARD_HAVE_BLUETOOTH := true
	Line 20: BOARD_HAVE_BLUETOOTH_RTK := true
	Line 21: BOARD_BLUETOOTH_BDROID_BUILDCFG_INCLUDE_DIR := device/ali/m3755/rtkbt/include/

Part 2	
  X:\dvb_branch\dvbaosp\device\ali\m3755\ali_atv_base.mk (1 hit)
	Line 83:     Bluetooth \

Part 3
  X:\dvb_branch\dvbaosp\device\ali\m3755\device-common.mk (8 hits)
	Line 240: # Bluetooth
	Line 243:     android.hardware.bluetooth@1.0-service \
	Line 244:     android.hardware.bluetooth@1.0-impl \
	Line 248:     device/ali/m3755/rtkbt/bt_vendor.conf:vendor/etc/bluetooth/bt_vendor.conf \
	Line 251:     frameworks/native/data/etc/android.hardware.bluetooth_le.xml:system/etc/permissions/android.hardware.bluetooth_le.xml \
	Line 251:     frameworks/native/data/etc/android.hardware.bluetooth_le.xml:system/etc/permissions/android.hardware.bluetooth_le.xml \
	Line 252:     frameworks/native/data/etc/android.hardware.bluetooth.xml:system/etc/permissions/android.hardware.bluetooth.xml \
	Line 252:     frameworks/native/data/etc/android.hardware.bluetooth.xml:system/etc/permissions/android.hardware.bluetooth.xml \	
	
另外若有WIFI DONGLE
下面可以不要印WIFI的LOG
1. su
2. dmesg -n 1


==================================================================================================================================


git am --directory=LINUX/android/frameworks/av 9ad03116.diff


//遇到冲突，换成传统方式 patch -p no. < XXX.diff

patch -p1 -i 9ad03116.diff

//查看patch 生成的冲突

cat media/libstagefright/MPEG4Extractor.cpp.rej

//查看文件的状态

git status

//手动修改

vim MPEG4Extractor.cpp

//解决冲突后运用这个patch

git apply 9ad03116.diff

//告诉git老人家，冲突我已经解决了

git am --resolved

//查看log，你会看到已经有提交记录了

git log

//如果提交信息不对，自己再修改

git commit --amend

//patch合并完毕，大功告成

git push origin HEAD:refs/for/s_baseline


==================================================================================================================================


adb 下command 關閉airplane mode!!!

To disable the Airplane mode, you have to chnage the setting to 0 and broadcast the intent again:

adb shell settings put global airplane_mode_on 0
adb shell am broadcast -a android.intent.action.AIRPLANE_MODE

==================================================================================================================================

***ALOGD

在Android native c 層用printf 是無法顯示出來的, 要用Android 的debug 機制:

1. 要使用__android_log_print

source code xxx.c 要加入

#include <android/log.h>

#define TAG "MYDEBUG"
#ifdef DEBUG
#  define  D(x...)  __android_log_print(ANDROID_LOG_INFO, TAG , x)
#else
#  define  D(x...) do {} while (0)
#endif

#  define  W(x...)  __android_log_print(ANDROID_LOG_WARN, TAG , x)
#  define  E(x...)  __android_log_print(ANDROID_LOG_ERROR, TAG , x)

/* 使用 */

E("error occurred here!!");

Android.mk 要加入:

LOCAL_SHARED_LIBRARIES := liblog
(否則會出現 error: undefined reference to '__android_log_print' )
 
2. 若要使用 ALOGD, ALOGI, ALOGW

source code xxx.c 要加入

#define LOG_TAG "MYDEBUG"
#include <utils/Log.h>

Android.mk 要加入:

LOCAL_SHARED_LIBRARIES := liblog

Note: 此法只適用於跟BSP 一起build 的情況. 因utils/Log.h 實際的路徑為

./frameworks/native/include/utils/Log.h

Note: Android 4.4 又有些變化:

source code xxx.c 要加入

#define LOG_TAG "MYDEBUG"

#include <utils/Log.h> //宣告 ALOGD
#include <android/log.h> //宣告__android_log_print

Android.mk 同上

==================================================================================================================================



frameworks

#include <memory>
#include <utils/Log.h>
#include <utils/Errors.h>
#include <utils/ProcessCallStack.h>
#include <utils/Printer.h>






















































