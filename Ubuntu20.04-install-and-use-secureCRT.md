## website
[secureCRT](https://www.vandyke.com/download/securecrt/download.html)  (ubuntu20 secureCRT >= 9)  
![Download](images/secureCRT.png)
## install
`sudo dpkg -i scrt-9.0.2-2496.ubuntu20-64.x86_64.deb`
## uninstall
`sudo dpkg -P scrt`
## path
`which SecureCRT ` 
## permission
Unable to open serial port /dev/ttyUSB0  
`ls -l /dev/ttyUSB*`  
`sudo usermod -a -G dialout newuser ` 
## config
![Default Serial](images/scrt_default.png)
![Serial Config](images/scrt_default1.png)