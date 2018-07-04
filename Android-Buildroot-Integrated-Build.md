Android-Buildroot Integrated Build
Compile Steps：
1. Download ALI AOSP source code
2. AOSP Compilation
3. Output Directory
Android-Buildroot Integrated Build
The Android-Buildroot Integrated Build system consist of AOSP and Buildroot build system. The operation is the same as 
android build steps. The ALI build targets listed in AOSP target menu will setup the corresponding Buildroot 
defconfigures. During AOSP's post image build, these deconfigures will pass to Buildroot and generate target boot.img. 
Finally, the images from Buildroot output will be made a copy to the output folder of android build system.

Edit this section
Compile Steps：Edit this section
1. Download ALI AOSP source code
cd YOUR_AOSP_ROOT_FOLDER
aosp_sync.sh -b android-master
repo sync -j8
Branch:
android-master          -The main branch for developing

Edit this section
2. AOSP Compilation
Set up environment:
> source build/envsetup.sh

Choose a target: (ex: number nine -> m3755_acs_a2x4g-user )
> lunch 9                        or
> lunch m3755_acs_a2x4g-user     or
> lunch          (This command will show all the options and selecte the target number 9) 

Build the code:
> make all -j16 2>&1 | tee build.log
Note: The Android build variaint

Buildtype	Use	Details
eng	This is the default flavor.	Installs modules tagged with: eng and/or debug.
Installs modules according to the product definition files, in addition to tagged modules.
ro.secure=0
ro.debuggable=1
ro.kernel.android.checkjni=1
adb is enabled by default
user	This is the flavor intended to be the final release bits.
Limited access; suited for production	Installs modules tagged with user.
Installs modules according to the product definition files, in addition to tagged modules.
ro.secure=1
ro.debuggable=0
adb is disabled by default.
userdebug	like user but with root access and debuggability; preferred for debugging	Also installs modules tagged with debug.
ro.debuggable=1
adb is enabled by default.
7. m3755_acs_a2x4g-userdebug              2GB RAM x 4GB eMMC, Single System
8. m3755_acs_a2x4g-eng                    2GB RAM x 4GB eMMC, Single System
9. m3755_acs_a2x4g-user                   2GB RAM x 4GB eMMC, Single System
10. m3755_acs_ab2x4g-userdebug            2GB RAM x 4GB eMMC, A/B system
11. m3755_acs_ab2x4g-eng                  2GB RAM x 4GB eMMC, A/B system
12. m3755_acs_ab2x8g-user                 2GB RAM x 8GB eMMC, A/B system
13. m3755_acs_ab2x8g-userdebug            2GB RAM x 8GB eMMC, A/B system
14. m3755_acs_ab2x8g-eng                  2GB RAM x 8GB eMMC, A/B system
15. m3755_acs_ab2x8g-user                 2GB RAM x 8GB eMMC, A/B system
Attention：
For CTS validation，this test require user build version，(ex: m3755_acs_ab2x8g-user); RD could build different version for feature developing but he/she has to make sure its function also work in the "user" build。

Edit this section
3. Output Directory
Flash tool (FT_Tool.exe) and all the target images all place in the following output folder


AOSP_ROOT/out/target/product/m3755
