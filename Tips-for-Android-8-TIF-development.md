Tips for Android 8 TIF development
1. AOSP ALi修改/新增的仓库在哪里可以看到？
2. 如何编译TIF开发的镜像
3. 如何提交修改的代码
4. 如果更新（增、减）了Framework API，该如何操作
5. 查看当前在工作在哪个branch上
Edit this section
1. AOSP ALi修改/新增的仓库在哪里可以看到？
请参考： Android 8 AOSP Repositories

Edit this section
2. 如何编译TIF开发的镜像
请参考： Android_8 AOSP Compilation

请注意我们目前使用 android-8.0.0_r4_m3755_dvb 分支进行开发

Edit this section
3. 如何提交修改的代码
请根据 Android 8 AOSP Repositories 所提供的git地址，克隆代码下来，然后将代码同步到该仓库，commit

Edit this section
4. 如果更新（增、减）了Framework API，该如何操作
正确做法是，更新了Framework API，需要在编译 make all 之前执行 make update-api

为了后续大家编译的方便，我在下面的仓库增加了一个 frameworks/base/api 文件夹的Overlay

device/ali/m3755：
git clone git@10.41.150.236:/aosp/develop/device/ali/m3755    

Branch: android-8.0.0_r4_m3755_dvb
每次有Framework API的更新，请在make update-api之后，将

frameworks/base/api下面的
        current.txt
        removed.txt
        system-current.txt
        system-removed.txt
        test-current.txt
        test-removed.txt

更新到  device/ali/m3755 仓库的 overlay/frameworks/base/api 文件夹下面
这样别人repo sync 代码之后，就不用每次都 make update-api 了。

具体实现的方法，请看 device/ali/m3755/build/tasks/update_framework_api.mk

Edit this section
5. 查看当前在工作在哪个branch上
repo info

Manifest branch: refs/tags/android-8.0.0_r4
Manifest merge branch: refs/heads/android-8.0.0_r4_m3755_dvb
Manifest groups: all,-notdefault