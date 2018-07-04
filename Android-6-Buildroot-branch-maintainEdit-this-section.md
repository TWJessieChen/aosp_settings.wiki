Android 6 Buildroot branch maintainEdit this section
1. 请特别注意：提交代码时需要确保编译ok，不能对现有功能造成影响。否则，相关联的代码应该同时提交。Edit this section
2. Redmine
http://project.alitech.com/issues/80477
Edit this section
3. PIC
Android team RD:
谁在boot/AUI/PDK等branch上提交代码，谁负责在该branch上打tag，并更新到buildroot对应的mk文件中。

Other team RD：
只需要提供commit，由Android team与这个问题相关的PIC打tag，并更新到buildroot对应的mk文件中。
如果修改了AUI/ALIPLATFORM，则由Android team PIC负责porting到Android AUI branch。

Tag management PIC: John.Chen
如果找不到打branch tag的PIC，则由该Tag management PIC负责。如有必要，负责buildroot打tag，比如送测。
Edit this section
4. Branch and tag management
Tag 命名规则：xxxxxxxx为年月日，比如20170930，如果当天有多个版本，则后续跟大写的字母，比如aliboot第一个tag为BL4.1.0-ANDROID6-20170930，第二个tag为BL4.1.0-ANDROID6-20170930A，以此类推。

Packet             Branch                                                                      Tag management
buildroot          git@zhsa01:ibu-sdk/buildroot.git, 7.0.0.15_android6 branch                  7.0.0.15_ANDROID6_xxxxxxxx   

aliboot            git@zhsa01:stu-pdk/aliboot.git, 4.1-android6 branch                         BL4.1.0-ANDROID6-xxxxxxxx, buildroot/boot/aliboot/aliboot.mk
uboot              git@zhsa01:stu-pdk/u-boot-ali.git, 4.1-android6 branch                      BL4.1.0-ANDROID6-xxxxxxxx, buildroot/boot/uboot/uboot.mk

linux              git@zhsa01:stu-pdk/android-4.4.git, android6 branch                         PDK2.0.0-ANDROID6-xxxxxxxx, buildroot/linux/linux.mk, 注意修改的是else ifeq ($(BR2_LINUX_KERNEL_ANDROID_ALI),y), LINUX_VERSION = 
alisee             git@zhsa01:stu-pdk/tds-see.git, PDK2.0.0-20170729A-Android6 branch          PDK2.0.0-ANDROID6-xxxxxxxx, buildroot/linux/alisee/alisee.mk
aliae              git@zhsa01:stu-pdk/tds-see.git, PDK2.0.0-20170729A-Android6 branch          PDK2.0.0-ANDROID6-xxxxxxxx, buildroot/linux/aliae/aliae.mk
alicommon          git@zhsa01:stu-pdk/alicommon.git, PDK2.0.0-20170728B-Android6 branch        PDK2.0.0-ANDROID6-xxxxxxxx, buildroot/linux/alicommon/alicommon.mk   
dts                git@zhsa01:ibu-sdk/dts.git, PDK2.0.0-20170728B-Android6 branch              PDK2.0.0-ANDROID6-xxxxxxxx, buildroot/package/ali/dts/dts.mk

ci                 git@zhsa01:ibu-sdk/ci.git, android6 branch                                  CI-1.0-ANDROID6-xxxxxxxx, buildroot/package/ali/alici/alici.mk
aui                git@zhsa01:ibu-sdk/aui.git, android6 branch                                 2.7.L7.0.0-ANDROID6-xxxxxxxx, buildroot/package/ali/aui/aui.mk
aliplatform        git@zhsa01:ibu-sdk/aliplatform.git, android6 branch                         2.0.L7.0.0-ANDROID6-xxxxxxxx, buildroot/package/ali/aliplatform/aliplatform.mk
Edit this section
5. 更详细的信息请参考\\alinet\sh\STB\STB_SW\S3000\Misc\Android DDK maintain\DDK7.0\Android DDK7.0 branch.xlsx中的7.0.0.15_android6 branch。
Edit attached files
Android DDK7.0 branch_20171010.xlsx (12.9 KB) Delete john.chen, 10/10/2017 10:06 AM