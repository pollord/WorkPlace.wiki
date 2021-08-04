## Question:
  _`/system/bin/sh: awk: not found `_

## Answer：
### 1.Enter the terminal and enter the command to view the CPU system architecture
*  _`rk3288:/ # getprop ro.product.cpu.abi`_
*  _`armeabi-v7a`_
*  _`rk3399:/ # getprop ro.product.cpu.abi`_
*  _`arm64-v8a`_
### 2.Download the busybox version
*   link: _https://busybox.net/downloads/binaries/1.28.1-defconfig-multiarch/?C=D;O=D_
*   armeabi-v7a： busybox-armv7l
*   arm64-v8a： busybox-armv8l
### 3.install busybox
*   `adb push busybox-armv7l(or busybox-armv8l) /mnt/sdcard/busybox`
*   `adb shell chmod 755 /mnt/sdcard/busybox`
*   `adb shell cp /mnt/sdcard/busybox /system/xbin`
*   `adb shell /system/xbin/busybox --install /system/xbin`

