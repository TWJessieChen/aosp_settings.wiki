Android ADB Debug Setting
USB ADB:

Windows Cygwin设置ADB

http://project.alitech.com/projects/learning/wiki/Setting_ADB_in_Cygwin

网络ADB：

在服务器上运行ADB

1. 设置ADB Server port（防止不同用户之间的adb相互干扰）
   export ANDROID_ADB_SERVER_PORT=58654（端口号请用5+个人分机号）

2. adb start-server
   * daemon not running. starting it now at tcp:58654 *
   * daemon started successfully *

3. 确认
   ps -ef |grep adb
   看到tcp端口是你设置的就对了
   davy.wu   8928     1  0 10:38 ?        00:00:00 adb -L tcp:58654 fork-server server --reply-fd 4

Android ADB 端口占用问题解决方案
http://blog.csdn.net/wangyanan829/article/details/37593839