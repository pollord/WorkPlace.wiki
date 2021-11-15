## Usage:
* adb shell screencap -h
* `usage: screencap [-hp] [-d display-id] [FILENAME]`
*  `-h: this message`
*  `-p: save the file as a png.`
*  `-d: specify the display id to capture, default 0.`
* `If FILENAME ends with .png it will be saved as a png.`
* `If FILENAME is not given, the results will be printed to stdout.`

***

## example1：
* `$ adb shell screencap -p | sed 's/\r$//' > screen.png  （only Linux）`

## example2：
* `$ adb shell screencap -p /sdcard/screen.png`
* `$ adb pull /sdcard/screen.png`
* `$ adb shell rm /sdcard/screen.png`

***

## Exception：
The screenshot file cannot be viewed, or the file size is 0. (Android Version 8.1.0)

***

## solution：
* `adb exec-out screencap -p > screen.png`