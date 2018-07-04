Android 6 and Buildroot building guide¶
Edit this section
1 Android 6 buildingEdit this section
1.1 checkout code
xianyu.nie@shsa02:~/work/android/android-6.0.1_r3$ aosp_sync.sh -b android-6.0.1_r3-s3922c
xianyu.nie@shsa02:~/work/android/android-6.0.1_r3$ repo sync
Edit this section
1.2 compile commands
xianyu.nie@shsa02:~/work/android/android-6.0.1_r3$ source build/envsetup.sh  
xianyu.nie@shsa02:~/work/android/android-6.0.1_r3$ lunch 16
xianyu.nie@shsa02:~/work/android/android-6.0.1_r3$  make -j8  
Edit this section
1.3 compile output files
xianyu.nie@shsa02:~/work/android/android-6.0.1_r3$ ls out/target/product/tigerboard/ -l
total 552128
-rw-rw-r--  1 xianyu.nie xianyu.nie         7 Aug 31 18:17 android-info.txt
-rw-rw-r--  1 xianyu.nie xianyu.nie     73497 Sep  7 15:19 clean_steps.mk
drwxrwxr-x  5 xianyu.nie xianyu.nie      4096 Aug 31 18:30 data
drwxrwxr-x  3 xianyu.nie xianyu.nie      4096 Aug 31 18:29 dex_bootjars
drwxrwxr-x  5 xianyu.nie xianyu.nie      4096 Aug 31 18:22 gen
-rw-rw-r--  1 xianyu.nie xianyu.nie     65988 Sep  7 15:20 installed-files.txt
drwxrwxr-x 13 xianyu.nie xianyu.nie      4096 Aug 31 18:35 obj
-rw-rw-r--  1 xianyu.nie xianyu.nie       809 Sep  7 15:19 previous_build_config.mk
-rw-rw-r--  1 xianyu.nie xianyu.nie   1177887 Sep  7 15:20 ramdisk.cpio.gz
-rw-rw-r--  1 xianyu.nie xianyu.nie   1176961 Sep  7 15:20 ramdisk.img
drwxrwxr-x  9 xianyu.nie xianyu.nie      4096 Aug 31 18:30 root
-rw-rw-r--  1 xianyu.nie xianyu.nie   1176897 Sep  7 15:20 rootfs.gzip
drwxrwxr-x  5 xianyu.nie xianyu.nie      4096 Aug 31 18:30 symbols
drwxrwxr-x 15 xianyu.nie xianyu.nie      4096 Aug 31 18:31 system
-rw-r--r--  1 xianyu.nie xianyu.nie 536870912 Sep  7 15:20 system.img
-rw-r--r--  1 xianyu.nie xianyu.nie 536870912 Sep  7 14:41 userdata.img
Edit this section
2. buildroot buildingEdit this section
2.1. checkout code
xianyu.nie@zhsa04:~/buildroots$ git clone git@192.168.9.201:ibu-sdk/buildroot.git buildroot_7.0.0.15_android
xianyu.nie@zhsa04:~/buildroots$ cd buildroot_7.0.0.15_android
xianyu.nie@zhsa04:~/buildroots/buildroot_7.0.0.15_android$ git checkout 7.0.0.15_android6_20170912
Edit this section
2.2. compile commands
xianyu.nie@zhsa04:~/buildroots/buildroot_7.0.0.15_android$ make alim3755_ddk_c2000_emmc_ddr3_1g_android6_defconfig
xianyu.nie@zhsa04:~/buildroots/buildroot_7.0.0.15_android$ make all
Edit this section
2.3. compile output files
xianyu.nie@zhsa04:~/buildroots/buildroot_7.0.0.15_android$ ls output/images/ -l
total 122772
-rwxrwxr-x 1 xianyu.nie xianyu.nie   530016 Sep 12 13:56 ae_bin.abs
-rw-rw-r-- 1 xianyu.nie xianyu.nie     1965 Sep 12 13:56 ALI.ini
-rwxr-xr-x 1 xianyu.nie xianyu.nie   101825 Sep 11 09:08 ALiUpgPackTool
-rw-rw-r-- 1 xianyu.nie xianyu.nie   393216 Sep 11 09:29 bl.in
-rw-rw-r-- 1 xianyu.nie xianyu.nie    65536 Sep 12 13:57 bootenv.bin
-rw-rw-r-- 1 xianyu.nie xianyu.nie  6224397 Sep 12 13:57 bootmedia.ubo
-rw-rw-r-- 1 xianyu.nie xianyu.nie   393216 Sep 11 09:29 boot_total_area.abs
-rwxrwxr-x 1 xianyu.nie xianyu.nie     1788 Sep 11 08:55 C3922_DB_BGA_DDR3_2133Mbps_1024MB.abs
-rwxrwxr-x 1 xianyu.nie xianyu.nie     1788 Sep 11 08:55 C3922_SB_BGA_DDR3_2133Mbps_1024MB.abs
-rw-rw-r-- 1 xianyu.nie xianyu.nie     2364 Sep 12 13:57 deviceinfo.abs
-rw-rw-r-- 1 xianyu.nie xianyu.nie    53812 Sep 12 13:57 dtb.ubo
-rwxrwxr-x 1 xianyu.nie xianyu.nie   761856 Sep 11 08:52 FT Tool.exe
-rwxr-xr-x 1 xianyu.nie xianyu.nie   294655 Sep 11 09:22 linux_FT_Tool
-rw-rw-r-- 1 xianyu.nie xianyu.nie    61001 Sep 12 13:57 logo.ubo
-rw-rw-r-- 1 xianyu.nie xianyu.nie 13919016 Sep 12 13:57 main_bin.ubo
-rw-rw-r-- 1 xianyu.nie xianyu.nie 13919544 Sep 12 13:57 main.ubo
-rwxrwxr-x 1 xianyu.nie xianyu.nie    15228 Sep 11 08:55 NandList_v2.ran
-rwxrwxr-x 1 xianyu.nie xianyu.nie    17408 Sep 11 08:55 primary_gpt_table.bin
-rw-rw-r-- 1 xianyu.nie xianyu.nie 67457024 Sep 12 13:56 rootfs.ext2
lrwxrwxrwx 1 xianyu.nie xianyu.nie       11 Sep 12 13:56 rootfs.ext4 -> rootfs.ext2
-rwxrwxr-x 1 xianyu.nie xianyu.nie    17408 Sep 11 08:55 secondary_gpt_table.bin
-rwxrwxr-x 1 xianyu.nie xianyu.nie  4418236 Sep 12 13:56 see_bin.abs
-rw-rw-r-- 1 xianyu.nie xianyu.nie  4418300 Sep 12 13:57 see_bin.ubo
-rw-rw-r-- 1 xianyu.nie xianyu.nie    51568 Sep 12 13:57 see_bl.ubo
-rw-rw-r-- 1 xianyu.nie xianyu.nie  4418828 Sep 12 13:57 see.ubo
-rwxrwxr-x 1 xianyu.nie xianyu.nie  4585697 Sep 12 13:53 tee_os.bin
-rw-rw-r-- 1 xianyu.nie xianyu.nie  4586033 Sep 12 13:57 tee_os.ubo
-rw-rw-r-- 1 xianyu.nie xianyu.nie   414324 Sep 12 13:57 uboot.ubo
-rwxrwxr-x 1 xianyu.nie xianyu.nie    62884 Sep 11 08:55 updater_arm.abs
-rwxrwxr-x 1 xianyu.nie xianyu.nie   276576 Sep 11 08:55 updater_arm.out
drwxrwxr-x 7 xianyu.nie xianyu.nie     4096 Sep 11 08:55 UpdaterLoader
-rwxr-xr-x 1 xianyu.nie xianyu.nie     1214 Sep 11 09:08 upgpkt.conf
-rw-rw-r-- 1 xianyu.nie xianyu.nie  7017472 Sep 12 13:56 usr.mnt_app.ext2
lrwxrwxrwx 1 xianyu.nie xianyu.nie       16 Sep 12 13:56 usr.mnt_app.ext4 -> usr.mnt_app.ext2
Edit this section
3. the overall files for burning
1.Use the buildroot compile output files as the base
2.add the android6 compile output file:system.img
3.runing the following command to generate file zero128k.bin, add this file also.
dd if=/dev/zero of=zero128k.bin bs=128k count=1

The file list can be used to burn 3755 DB board
xianyu.nie@shsa02:~/android_image/output/images$ ls -l
total 655812
-rwxrwxr-x 1 xianyu.nie xianyu.nie    530016 Sep 11 09:30 ae_bin.abs
-rw-rw-r-- 1 xianyu.nie xianyu.nie      1965 Sep 11 09:30 ALI.ini
-rwxr-xr-x 1 xianyu.nie xianyu.nie    101825 Sep 11 09:08 ALiUpgPackTool
-rw-rw-r-- 1 xianyu.nie xianyu.nie    393216 Sep 11 09:29 bl.in
-rw-rw-r-- 1 xianyu.nie xianyu.nie     65536 Sep 11 09:30 bootenv.bin
-rw-rw-r-- 1 xianyu.nie xianyu.nie   6224397 Sep 11 09:30 bootmedia.ubo
-rw-rw-r-- 1 xianyu.nie xianyu.nie    393216 Sep 11 09:29 boot_total_area.abs
-rwxrwxr-x 1 xianyu.nie xianyu.nie      1788 Sep 11 08:55 C3922_DB_BGA_DDR3_2133Mbps_1024MB.abs
-rwxrwxr-x 1 xianyu.nie xianyu.nie      1788 Sep 11 08:55 C3922_SB_BGA_DDR3_2133Mbps_1024MB.abs
-rw-rw-r-- 1 xianyu.nie xianyu.nie      2364 Sep 11 09:30 deviceinfo.abs
-rw-rw-r-- 1 xianyu.nie xianyu.nie     53812 Sep 11 09:30 dtb.ubo
-rwxrwxr-x 1 xianyu.nie xianyu.nie    761856 Sep 11 08:52 FT Tool.exe
-rwxr-xr-x 1 xianyu.nie xianyu.nie    294655 Sep 11 09:22 linux_FT_Tool
-rw-rw-r-- 1 xianyu.nie xianyu.nie     61001 Sep 11 09:30 logo.ubo
-rw-rw-r-- 1 xianyu.nie xianyu.nie  13919016 Sep 11 09:30 main_bin.ubo
-rw-rw-r-- 1 xianyu.nie xianyu.nie  13919544 Sep 11 09:30 main.ubo
-rwxrwxr-x 1 xianyu.nie xianyu.nie     15228 Sep 11 08:55 NandList_v2.ran
-rwxrwxr-x 1 xianyu.nie xianyu.nie     17408 Sep 11 08:55 primary_gpt_table.bin
-rw-rw-r-- 1 xianyu.nie xianyu.nie  67457024 Sep 11 09:30 rootfs.ext2
lrwxrwxrwx 1 xianyu.nie xianyu.nie        11 Sep 11 09:30 rootfs.ext4 -> rootfs.ext2
-rwxrwxr-x 1 xianyu.nie xianyu.nie     17408 Sep 11 08:55 secondary_gpt_table.bin
-rwxrwxr-x 1 xianyu.nie xianyu.nie   4418236 Sep 11 09:30 see_bin.abs
-rw-rw-r-- 1 xianyu.nie xianyu.nie   4418300 Sep 11 09:30 see_bin.ubo
-rw-rw-r-- 1 xianyu.nie xianyu.nie     51568 Sep 11 09:30 see_bl.ubo
-rw-rw-r-- 1 xianyu.nie xianyu.nie   4418828 Sep 11 09:30 see.ubo
-rw-r--r-- 1 xianyu.nie xianyu.nie 536870912 Sep 12 15:22 system.img
-rwxrwxr-x 1 xianyu.nie xianyu.nie   4585697 Sep 11 09:05 tee_os.bin
-rw-rw-r-- 1 xianyu.nie xianyu.nie   4586033 Sep 11 09:30 tee_os.ubo
-rw-rw-r-- 1 xianyu.nie xianyu.nie    414324 Sep 11 09:30 uboot.ubo
-rwxrwxr-x 1 xianyu.nie xianyu.nie     62884 Sep 11 08:55 updater_arm.abs
-rwxrwxr-x 1 xianyu.nie xianyu.nie    276576 Sep 11 08:55 updater_arm.out
drwxrwxr-x 7 xianyu.nie xianyu.nie      4096 Sep 11 08:55 UpdaterLoader
-rwxr-xr-x 1 xianyu.nie xianyu.nie      1214 Sep 11 09:08 upgpkt.conf
-rw-rw-r-- 1 xianyu.nie xianyu.nie   7017472 Sep 11 09:30 usr.mnt_app.ext2
lrwxrwxrwx 1 xianyu.nie xianyu.nie        16 Sep 11 09:30 usr.mnt_app.ext4 -> usr.mnt_app.ext2
-rw-rw-r-- 1 xianyu.nie xianyu.nie    131072 Sep 12 15:21 zero128k.bin
Edit this section
4. burning the 3755 DB
board:   3775 DB (s3922c chip (acs otp) + eMMC chip)
burning:  
  Jump13-> 1
  Select "Writing to eMMC" 
running:  
  Jump13-> 0