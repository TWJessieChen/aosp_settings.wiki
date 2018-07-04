Android systraceEdit this section
Start up
In linux console, enter the buildroot path:

type "make linux-menuconfig" to enter the linux kernel configuration.

type "/", enter "FTRACE" to see if FTRACE is enabled.

If not, enable the "DEBUG_KERNEL" option first, then enable "Tracers" in

Kernel hacking > Tracers

[*] Kernel Function Tracer

Edit this section
install & run systrace
https://developer.android.com/studio/command-line/systrace
https://developer.android.google.cn/studio/command-line/systrace

platform-tool download
https://developer.android.com/studio/releases/platform-tools
https://developer.android.google.cn/studio/releases/platform-tools

Edit this section
UI performance analysis
CSDN
https://blog.csdn.net/yuzaipiaofei/article/details/50898788

http://androiddoc.qiniudn.com/tools/debugging/systrace.html#analysis

Edit this section
Supported categories:
gfx - Graphics
input - Input
view - View System
webview - WebView
wm - Window Manager
am - Activity Manager
sm - Sync Manager
audio - Audio
video - Video
camera - Camera
hal - Hardware Modules
app - Application
res - Resource Loading
dalvik - Dalvik VM
rs - RenderScript
bionic - Bionic C Library
power - Power Management
pm - Package Manager
ss - System Server
database - Database
network - Network
adb - ADB
sched - CPU Scheduling
irq - IRQ Events
freq - CPU Frequency
idle - CPU Idle
disk - Disk I/O
sync - Synchronization
workq - Kernel Workqueues
memreclaim - Kernel Memory Reclaim
regulators - Voltage and Current Regulators
binder_driver - Binder Kernel driver
binder_lock - Binder global lock trace

Edit this section
Setp by step to run systrace: target: check if support, FTRACE is enable
ls -al /sys/kernel/debug/tracing
host pc: run systrace
1. cd platform-tools/systrace
2. python systrace.py -l
3. python systrace.py -t 20 gfx view hal pm irq freq disk input
4. Use chrome to open the trace.html



Edit this section
FAQ
Edit attached files
systrace_setup.png View (244 KB) Delete Patrick.Chung, 05/23/2018 01:49 PM

systrace_result.png View (185 KB) Delete Patrick.Chung, 05/23/2018 01:50 PM

New file