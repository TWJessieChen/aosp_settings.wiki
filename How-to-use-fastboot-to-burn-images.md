How to use fastboot to burn images
1 Fastboot 与 FT Tool的关系
2 使用Fastboot进行image烧写
2.1 使用 FT Tool 烧写基本分区
2.2 开机进入Fastboot mode
2.3 获取 IP 地址
2.4 使用fastboot烧写image
附录
编译buildroot
fasboot server的实现方式
修改aosp编译sparse image
How to use fastboot to burn images
Fastboot 是Android提供的一种用来烧写各分区image的协议。 实现时，分HOST 的Client(fastboot 命令，AOSP已经提供)和Device端的Server(需要各厂家自己实现).

ALi平台上，目前只实现了基于TCP 的Fastboot Server(通过USB、UDP协议的Fastboot没有实现)。

Edit this section
1 Fastboot 与 FT Tool的关系
Fastboot 不是用来替代FT Tool的，是一种补充工具。

首先，烧写平台的时候，先要对平台的flash/eMMC进行分区；

然后才能烧写各分区的image。

FT Tool 具有对flash/eMMC进行分区、并且烧写的功能，但是烧写大image（如system、userdata分区）速度很慢.

Fastboot 不具备对flash/eMMC进行分区的功能，只能在FT Tool分区之后，用来烧写各分区的image，烧写速度很快.

Edit this section
2 使用Fastboot进行image烧写
烧写步骤：

首次必须使用FT Tool 进行分区和烧写基本分区
开机进入Fastboot mode
获取 IP 地址
使用命令烧写
Edit this section
2.1 使用 FT Tool 烧写基本分区
下列的情况，需要使用 FT Tool 烧写基本分区（需要到目录：aosp/out/target/product/m3755）

第一次使用平台
平台的分区发生了变化（个数、大小）
基本分区是指除了
system_a, system_b,
userdata_a, userdata_b,
vendor_a, vendor_b
分区之外的所有分区。

如下面截图的分区都要先烧写，总之就是M3755 DDK使用的分区第一次都要先烧写，保证能够正常跑起来并挂载rootfs分区（Fastboot server存在于rootfs中）。

注意： 烧写时必须输入自己的 MAC 地址，不然开机无法获取网络IP.



Edit this section
2.2 开机进入Fastboot mode
按住USB_UPGRADE键重开机，直到打印出kernel的打印即可松开。

uboot中会检测这个按键，来判断是启动android还是进入fastboot。

按住开机 进入Fastboot
不按开机，进入Android


Edit this section
2.3 获取 IP 地址
系统完全起来后在串口输入:

ifconfig

串口输出如下：

eth0      Link encap:Ethernet  HWaddr DE:AD:BE:EF:82:18  
          inet addr:10.8.5.42  Bcast:10.8.5.255  Mask:255.255.255.0
          inet6 addr: fe80::dcad:beff:feef:8218/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:195 errors:0 dropped:0 overruns:0 frame:0
          TX packets:8 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:15378 (15.0 KiB)  TX bytes:1192 (1.1 KiB)
          Interrupt:54 
Edit this section
2.4 使用fastboot烧写image
平台获取到正确的IP地址后，可以使用fastboot进行image烧写

烧写必须在下面目录进行：

aosp/out/target/product/m3755

单个分区烧写：

使用fastboot烧写程序的命令是下面格式：

fastboot -s tcp:<ip>:<port> flash <partition name> <image file>

如烧写system A分区：

fastboot -s tcp:10.8.5.42:5554 flash system_a system.img
或者省略默认的端口号
fastboot -s tcp:10.8.5.42 flash system_a system.img

全部分区烧写

脚本 flash_image.sh 已经将常用的分区的烧写命令写好了，运行脚本可以烧写除了 aliboot, deviceinfo, rootfs以外的所有分区。

格式如：

./flash_image.sh IP

如

./flash_image.sh 10.8.5.42

烧写完重新开机即可。
由于目前fastboot 有一个erase 命令没有实现，可能烧完第一次开机会起不来，再次重启就可以了（概率性问题，后续查看）。

Edit this section
附录Edit this section
编译buildroot
make alim3755_ddk_c2000_emmc_ddr4_ab2x8g_android8_defconfig
make all

目前下面这三个配置，编出来的rootfs带有fastboot_server:
alim3755_ddk_c2000_emmc_ddr4_a2x4g_android8_defconfig 
alim3755_ddk_c2000_emmc_ddr4_ab2x4g_android8_defconfig
alim3755_ddk_c2000_emmc_ddr4_ab2x8g_android8_defconfig

aosp的ali branch已经包含fastboot工具。

Edit this section
fasboot server的实现方式
fastboot是实现在userspace，在buidroot编译出一个rootfs,编译的时候会将fastboot_server的服务程序拷贝到rootfs的/usr/bin/fastboot_server,

并拷贝一个启动脚本文件到/etc/init.d/SFastbootserver,启动脚本文件的内容是fastboot_server 5558&，系统起来之后，启动fastboot_server并监听端口5558，

主机上的fastboot和它是通过tcp协议通信，fastboot_server是server端，主机上的fastboot是client端。

Edit this section
修改aosp编译sparse image
编辑aosp/device/ali/m3755/m3755/BoardConfig.mk，删除下面代码

TARGET_USERIMAGES_SPARSE_EXT_DISABLED := true （最新已经默认删除）

运行下面命令重新生成image：

make -j16

Edit attached files
ScreenHunter_14.jpg View (39.7 KB) Delete adolph.liu, 05/21/2018 03:09 PM

ScreenHunter_15.jpg View (38.4 KB) Delete adolph.liu, 05/21/2018 03:09 PM

ScreenHunter_16.jpg View (35.7 KB) Delete adolph.liu, 05/21/2018 03:09 PM

ScreenHunter_17.jpg View (22.6 KB) Delete adolph.liu, 05/21/2018 03:09 PM

ScreenHunter_18.jpg View (135 KB) Delete adolph.liu, 05/21/2018 03:09 PM

ScreenHunter_19.jpg View (91.1 KB) Delete adolph.liu, 05/21/2018 03:09 PM