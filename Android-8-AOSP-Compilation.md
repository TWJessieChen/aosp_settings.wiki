Android 8 AOSP Compilation
Buildroot daily build:
编译步骤：
1. sync代码
2. AOSP编译
3. Buildroot的编译 (不一定需要)
4. 烧写
Tips
Jack Server 配置
Android 8 AOSP Compilation
关于仓库部分，请参考 Android 8 AOSP Repositories

Edit this section
Buildroot daily build:
这能够拿到最新Buildroot的m3755-kernel images

http://192.168.9.206:8082/view/android-poll-build/job/linux-poll-build-M3755-C2000-DDK7.2-EMMC-DDR4-2G-Android8-Kernel-Image-For-AOSP/

最新的成功构建结果：

http://192.168.9.206:8082/view/android-poll-build/job/linux-poll-build-M3755-C2000-DDK7.2-EMMC-DDR4-2G-Android8-Kernel-Image-For-AOSP/lastSuccessfulBuild/artifact/output/

Edit this section
编译步骤：Edit this section
1. sync代码
如果是sync branch， 如：

cd AOSP_ROOT
aosp_sync.sh -b android-8.0.0_r4_m3755_ali
repo sync -j16
Branch:

android-8.0.0_r4-s3922c     -- SHA Team media player development branch
android-8.0.0_r4-ddk7.2-dvb  -- ZHA Team DVB development branch(C3922 DDR4)
如果是sync tag， 如:

cd AOSP_ROOT
aosp_sync.sh -t ANDROID-8.0.0_R4-0.1.0-20180205
repo sync -j16
Edit this section
2. AOSP编译
source build/envsetup.sh
lunch 9
make all -j16
上面的是user build，对于调试权限限制很大，如果需要调试方便，可以选择 m3755_acs_2x4g-eng

7. m3755_acs_a2x4g-userdebug              2GB RAM x 4GB eMMC, Single System
8. m3755_acs_a2x4g-eng                    2GB RAM x 4GB eMMC, Single System
9. m3755_acs_a2x4g-user                   2GB RAM x 4GB eMMC, Single System
10. m3755_acs_ab2x4g-userdebug            2GB RAM x 4GB eMMC, A/B system
11. m3755_acs_ab2x4g-eng                  2GB RAM x 4GB eMMC, A/B system
12. m3755_acs_ab2x8g-user                 2GB RAM x 8GB eMMC, A/B system
13. m3755_acs_ab2x8g-userdebug            2GB RAM x 8GB eMMC, A/B system
14. m3755_acs_ab2x8g-eng                  2GB RAM x 8GB eMMC, A/B system
15. m3755_acs_ab2x8g-user                 2GB RAM x 8GB eMMC, A/B system
注意：
AOSP 送测 CTS，需要使用 user build，也就是 m3755_acs_ab2x8g-user，RD可以根据自己的需要选择其它编译选项，但必须保证在m3755_acs_ab2x8g-user选项下功能正常。

Edit this section
3. Buildroot的编译 (不一定需要)
目前仓库上已经默认上传了一份Kernel/SEE/TEE/Aliboot/Uboot/DTS相关的 prebuilt images， 如果不需要调试Kernel的话，可以跳过这一步

相关prebuilt images保存在

AOSP_ROOT/device/ali/m3755-kernel
如果只是想拿最新的kernel/see/tee/dts/aliboot/uboot image，可以从Jenkins下载

http://192.168.9.206:8082/view/android-poll-build/job/linux-poll-build-M3755-C2000-DDK7.2-EMMC-DDR4-2G-Android8-Kernel-Image-For-AOSP/lastSuccessfulBuild/artifact/output/

如果需要编译Buildroot：

1. git clone git@zhsa01:ibu-sdk/buildroot.git

2. cd BUILROOT_ROOT
    git checkout -b 7.2.0.21_Android8 origin/7.2.0.21_Android8

3. make alim3755_ddk_c2000_emmc_ddr4_a2x4g_android8_defconfig

4. make all

note:　在buildroot我增加了下面三个配置文件：
alim3755_ddk_c2000_emmc_ddr4_a2x4g_android8_defconfig --->对应lunch m3755_acs_a2x4g
alim3755_ddk_c2000_emmc_ddr4_ab2x4g_android8_defconfig --->对应lunch m3755_acs_ab2x4g
alim3755_ddk_c2000_emmc_ddr4_ab2x8g_android8_defconfig --->对应lunch m3755_acs_ab2x4g
然后更新image到AOSP
1. cp 新生成的image 到
   AOSP_ROOT/device/ali/m3755-kernel

2. 在aosp 中
   make all    (将更新的image install到AOSP_ROOT/out/target/product/m3755)


如果只需要更新kernel,只需将boot.img拷贝到AOSP_ROOT/device/ali/m3755-kernel目录下，然后运行make -j16
需要更新哪些Buildroot生成的文件，可以对比 AOSP_ROOT/device/ali/m3755-kernel 目录中的内容
当然，也可以直接在buildroot/output/images下面烧写相关的kernel、see、tee、dts等分区的内容

Edit this section
4. 烧写
烧写工具，以及所需要的image都在下面的目录中，可以直接在里面烧写

AOSP_ROOT/out/target/product/m3755

FT_Tool.exe
Edit this section
Tips
查看当前在工作在哪个branch上
repo info

Manifest branch: refs/tags/android-8.0.0_r4
Manifest merge branch: refs/heads/android-8.0.0_r4_m3755_dvb
Manifest groups: all,-notdefault
Edit this section
Jack Server 配置
用公司服务器编译Android6.0编译的时候，碰到下面security problem的话

ERROR: Security problem, see Jack server log
这是因为Android编译用了Jack编译工具，多人使用一台服务器编译的时候，默认设置的端口冲突了，需要个人改一下默认端口号

在每个人的home目录下看是否有下面的文件

davy.wu@zhsa14:~.jack
davy.wu@zhsa14:~.jack-settings 
davy.wu@zhsa14:~.jack-server/config.properties 
下面是要修改的端口：

1.    # Server settings
2.    SERVER=true
3.    SERVER_PORT_SERVICE=8072  # 要修改的端口
4.    SERVER_PORT_ADMIN=8073    # 要修改的端口
5.    SERVER_COUNT=1
6.    ...
修改后为：

1.    # Server settings
2.    SERVER=true
3.    SERVER_PORT_SERVICE=16888  # 修改成自己定义的端口号
4.    SERVER_PORT_ADMIN=16889    # 修改成自己定义的端口号
5.    SERVER_COUNT=1
6.    ...
port是在0-65536范围设置，0-1024最好不要用，通常是熟知端口，同一台服务器上每个人要不一样的端口。

附珠海服务器的端口号分配

Roy     16888和16889
Adolph  16890和16891
Comer   16892和16893
Iris    16894和16895
Oncer   16896和16897
Linshan 16898和16899
Davy    16900和16901
Ifan    16902和16903