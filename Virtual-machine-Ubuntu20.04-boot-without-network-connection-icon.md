# solution：
## 1.virtual machine settings
virtual machine -> settings -> NAT mode
## 2.stop network-manager service
`sudo service network-manager stop`
## 3.backup file
`sudo sudo cp /var/lib/NetworkManager/NetworkManager.state var/lib/NetworkManager/NetworkManager.state.backup`
## 4.rm file
`sudo rm /var/lib/NetworkManager/NetworkManager.state`
## 5.restart service
`sudo service network-manager start`
(_It may take effect at this point_)
## 6.reboot the system
`reboot`
## 7.modify the manager option to display the network icon
`sudo gedit /etc/NetworkManager/NetworkManager.conf`
`manager=true`