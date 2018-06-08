# How to use(intel 5300 nic)

***


### 1.Sign-Language-Cognition

`You can find a way to install intel 5300 nic(Linux 802.11n CSI Tool) at https://dhalperi.github.io/linux-80211n-csitool/installation.html`

***

intel 5300 nic (Linux 802.11n CSI Tool) has restrictions

* Only Linux
* Linux kernel version between 3.2 (e.g. Ubuntu 12.04) and 4.2 (e.g. Ubuntu 14.04.4)
* High Throughput (802.11n) bitrates
* Doesn't the CSI tool work for encrypted access points(WEP/WPA/WPA2/etc. networks)

***

### 2.Development Environment

* Ubuntu 14.04.4
* Matlab (install signal processing toolbox)
* Arduino
* C, Python(version 3.6.5)

***

### 3.Additional installation(After step 5.Enable Logging and Test)

`sudo ifconfig wlan0 up & sudo ifconfig eth0 up`
`sudo iwlist wlan0 scanning | grep ESSID`
`sudo iwconfig wlan0 essid "AP" //link your router name`
`sudo ls /sys/kernel/debug/ieee80211/phy0/netdev:wlan0/stations/`
`[sudo] password for wens:`
`Mac address`

`echo 0x420A | sudo tee /sys/kernel/debug/ieee80211/phy0/netdev:wlan0/stations/Mac address/rate_scale_table`
`sudo iwconfig wlan0 essid "AP"`
`sudo dhclient wlan0`

***

### 4.Open socket using log_to_server.c

`cd linux-80211n-csitool-supplementary/netlink`
`sudo ./log_to_server <ip> <port>  (ip address can get ifconfig)`

***

### 5.Read socket using read_socket.m
`cd linux-80211n-csitool-supplementary/matlab matlab`
`Run read_socket.m`

***

### 6.Intel 5300 nic recognize structure

![](https://user-images.githubusercontent.com/23091846/41149935-c863f56e-6b47-11e8-83f5-b1fba0071d34.png)
구조 설명!!!!!!!!!

***

### 7.Result

![](https://user-images.githubusercontent.com/23091846/41150210-7047362e-6b48-11e8-9f33-902f6928b6d8.png)

***

### 8.Reference Implementations
* https://github.com/dhalperi/linux-80211n-csitool-supplementary/issues/234
* https://github.com/lubingxian/Realtime-processing-for-csitool

***
