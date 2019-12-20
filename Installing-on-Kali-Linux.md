# Install wifibroadcast_bridge on Kali Linux

Once you have the latest version of Kali installed and fully updated, these are the steps required to install [wifibroadcast_bridge](https://github.com/webbbn/wifibroadcast_bridge):

## Install the rtl8812au driver

I have only tested the rtl8812au driver on Kali Linux, and it works very well as a receive-only ground station. If you need transmit or ar9271 wifi, you may have do to more work on modifying the drivers.

To install the aircrack rtl8812au driver perform the following steps:

```
git clone https://github.com/aircrack-ng/rtl8812au.git
cd rtl8812`
sudo apt-get install dkms
sudo ./dkms-install.sh
```

## Install wifibroadcast_bridge

Install dependencies:

```
sudo apt-get install libboost-all-dev python3-pyudev python3-pip
sudo pip3 install pyric
```

Either download the latest release from the [release section](https://github.com/webbbn/wifibroadcast_bridge/releases) (doesn't exits as of the writing of these instructions), or download the latest artifact from the [github actions page](https://github.com/webbbn/wifibroadcast_bridge/actions) and install the .deb file.

Once the file is installed you can edit the configuration files in /etc/default. The files consist of:
1. /etc/default/wifi_config, which contains parameters for changing the wifi configuration parameters (frequency, etc).
2. /etc/default/wfb_bridge, which contains detailed parameters for each link over the wifibroadcast link. With this you can control the fine detail of what local ports connect to what remote ports, what data rate each link is set to, FEC parameters, etc.
3. Somehow prevent the network subsystem from messing with your wifi cards. Some of the methods you can try are:



