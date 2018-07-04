Android Buildroot and Kernel Upgrade Steps
Android Buildroot and Kernel Upgrade Steps
1. 开Branch
2. 升级Kernel
3. 升级User space的仓库
4. 升级Buildroot 和 Kernel的配置文件
5. 检查
6. 编译验证
以Android 8 为例

Linux SDK team 会定期更新Linux DDK 版本，Android Team根据自己的需要，选择更新哪个版本的DDK到Android的相关仓库。

给Android项目升级DDK， 大的流程如下：

1. 给Buildroot，以及下面的相关PDK模块开分支(Branch)
2. 升级Kernel中的Ali Driver到Android Kernel 仓库
3. 升级User space的相关模块(AUI/Aliplatform/alipvr/alihld/alidvbstack/alitee/...)，将相关的代码更新到Android8分支
4. 更新Buildroot/configs 下面的配置，更新Kernel的配置
5. 编译验证
Edit this section
1. 开Branch
需要开分支的仓库，请参考 Android 8 Buildroot branch maintain

这个Wiki里面，描述了所有与Android相关的仓库，以及branch、tag的命名规则

注意：在开branch之前，需要确认从Linux DDK Release的tag来开仓库。

Edit this section
2. 升级Kernel
Android所用的Linux Kernel与Linux项目所用的Kernel是不一样的。

Android的Kernel是来自Google的Android common Kernel ： http://zhsa01/gitweb/?p=stu-pdk/android-4.4.git

Linux的Kernel是Linux标准的Kernel： http://zhsa01/gitweb/?p=stu-pdk/linux-kernel-4.4.git

Ali原则上对这两个Kernel的代码，都不会有改动，Ali的Driver，都放在这个目录下面

linux-PDK-xxxx/drivers/alidrivers

所以升级的时候， 只需要在Android Kernel中，用新DDK的alidrivers替换掉这个目录的内容即可。

注意：

替换需要注意，Android Team是否在这个目录下做了特殊的修改，如果有的话，则需要逐个确认。
原则上Android Team的改动，都需要合并会Linux Kernel仓库，这样保证下次更新的时候，不会漏掉重要功能。
Edit this section
3. 升级User space的仓库
PDK下面的仓库，会根据DDK的版本，开对应的branch。

但是User space的仓库，如下，之前讨论的结果，并不会根据DDK的版本来开branch，只是固定用 android8 分支作为master， 所以升级DDK ，需要合并Release tag的代码到这个分支。

ci                 git@zhsa01:ibu-sdk/ci.git, android branch

aui                git@zhsa01:ibu-sdk/aui.git, android8 branch
aliplatform        git@zhsa01:ibu-sdk/aliplatform.git, android8 branch

alispvr               git@zhsa01:ibu-sdk/alipvr.git, android8 branch
alihld-sl          git@zhsa01:ibu-sdk/alihld.git, android8 branch
alidvbstack        git@zhsa01:ibu-sdk/alidvbstack.git, android8 branch
alitee-client-api  git@zhsa01:stu-pdk/alitee-client-api.git, android8 branch
alitee-supplicant  git@zhsa01:stu-pdk/alitee-supplicant.git, android8 branch
注意：

alihld-sl/src/inc/sys_config.h  这个头文件，要从buildroot/output/staging/usr/include/alihld-sl/inc 目录同步


注意，下面的仓库需要手动同步，并且提交到对应的branch
git clone git@10.41.150.236:aosp/develop/platform/vendor/ali/alidroid.git    

alidroid/
|-- Android.bp
|-- Android.mk-
`-- include
    |-- alidrivers
    |   `-- include
    |       |-- alidefinition
    |       |-- linux
    `-- alitee
        `-- include
这个仓库里面的内容是PDK对应的头文件，分别来自：

linux-PDK-xxxx/drivers/alidrivers/include
alicommon-PDK-xxxx/alidefinition
alitee-PDK-xxxx/include
需要手动比较，同步过来。

Edit this section
4. 升级Buildroot 和 Kernel的配置文件
关于Buildroot 和 Kernel的配置文件，可以参考 Android Buildroot and Kernel config file naming rule

Buildroot的配置文件，在Buildroot/configs下面，应该按照这个命名规则，生成给Android用的defconfig， 并且将那些给Android做的改动，同步到新的defconfig中。
Kernel的配置文件，在android8_buildroot/board/ali/c3922-demo 下面， 应该按照这个命名规则，生成给Android用的config 并且将那些给Android做的改动，同步到新的config中。
各仓库，如果打了新的tag，也应该更新到新的Buildroot分支中。

Edit this section
5. 检查
之前有一些模块，如果SEE、Bootloader，有做过改动的，需要检查新的DDK中是否已经包含了这些改动，如果没有，则需要重新提交到新开的分支上。

Edit this section
6. 编译验证
编译验证是否可以跑起来。

New file

