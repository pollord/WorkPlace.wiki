### Question:
`_**/system/bin/sh: awk: not found **_`
***
## Answer：
### 1.Enter the terminal and enter the command to view the CPU system architecture
1.  rk3288:/ # getprop ro.product.cpu.abi
1.  armeabi-v7a
1.  rk3399:/ # getprop ro.product.cpu.abi
1.  arm64-v8a
### 2.Download the busybox version
*   link: https://busybox.net/downloads/binaries/1.28.1-defconfig-multiarch/?C=D;O=D
*   armeabi-v7a： busybox-armv7l
*   arm64-v8a： busybox-armv8l
### 3.install busybox
*    adb push busybox-armv7l(or busybox-armv8l) /mnt/sdcard/busybox
*    adb shell chmod 755 /mnt/sdcard/busybox
*    adb shell cp /mnt/sdcard/busybox /system/xbin
*    adb shell /system/xbin/busybox --install /system/xbin
***
