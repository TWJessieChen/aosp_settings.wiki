Android 8 CTS Environment setup
need folder: android-cts && android-cts-media && platform-tools && build-
adb and aapt setup：
add below to .bashrc
 export PATH=/home/davywu/cts_test/tools/adb/platform-tools-adb1.32:/home/davywu/cts_test/tools/sdk/build-tools/27.0.3/:$PATH
 export PATH=/home/davywu/cts_test/android-cts/tools:$PATH
 if [ ! -h /tmp/android-cts-media ];then
 ln -s /home/davywu/cts_test/android-cts-media /tmp/android-cts-media
 fi
 
then run command: 
source .baserc
notes: maybe you need change access of the file ADB or AAPT: 

sudo chmod +x -R ./
adb devices show no permission issue：
sudo usermod -aG plugdev $LOGNAME
sudo wget -O /etc/udev/rules.d/51-android.rules https://raw.githubusercontent.com/NicolasBernaerts/ubuntu-scripts/master/android/51-android.rules
sudo chmod a+r /etc/udev/rules.d/51-android.rules
sudo service udev restart
JDK8.0 install method：
sudo add-apt-repository ppa:openjdk-r/ppa
sudo apt-get update
sudo apt-get install openjdk-8-jdkupdate-java-alternatives -l
sudo update-alternatives --config java
connect Uart
sudo chmod 666 /dev/ttyS0 to set permission
开始测试CTS前，先copy cts需要的media文件到板子。
1. media文件哪里来？
a. 首次需要运行./copy_media.sh all， 会从官网下载media的文件到板子上，
b. 再将板子上的/sdcard/里的内容copy到本地目录进行备份。
c. 后续有重新烧写板子的话只要将本地的内容通过adb shell方式重新copy到/sdcard/里， 这样速度比运行./copy_media.sh all速度快很多。

2. adb shell方式的命令如下：
adb shell
copy /storage/<sdcard_mount_dir>/test /sdcard/

CTS测试过程中，必须插上U盘或者SDCard，不然有一些测试case会失败。