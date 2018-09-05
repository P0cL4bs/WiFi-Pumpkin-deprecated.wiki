### Installation wiki
you will have to have an Ethernet as well as one Wifi adapter (support AP mode) available for WiFi-Pumpkin to work.It is recommended that list OS is used as it already has most dependencies installed. also we recommend to use VM(Virtual Machine).

| OS | Version | 
|:-----------|:------------|
Kali Linux | 2.0
Kali Linux | Rolling Edition 
WifiSlax | 4.11.1/4.12
Parrot OS | 2.0.5/3.0
Ubuntu  | 15.10/16.04
Pentoo | Rolling Edition 

```sh
 git clone https://github.com/P0cL4bs/WiFi-Pumpkin.git
 cd WiFi-Pumpkin
 chmod +x installer.sh
 sudo ./installer.sh --install
```
or [download](https://github.com/P0cL4bs/WiFi-Pumpkin/releases) .deb file to install
``` sh
sudo dpkg -i wifi-pumpkin-0.8.4-all.deb 
```

##### 2 wifi wireless adapter
> I wanna use 2 wireless(1 for connected internet/2 for WiFi-Pumpkin AP) adapter because cable(ethernet) network is not usefull how can i do this?

since the version 0.7.5 has been added support to use AP mode with wireless connection for this is necessary have to have one Wifi adapter and OS on real Machine. just this SO listed below has been tested this feature.
* support Kali Linux (work in version 0.8.5 ) 
* support Kubuntu 15.10 (tested)
* support Parrot - 2.0.5/3.0.1 (tested)
* support Wifislax - 4.11.1 (coming soon)
* support Ubuntu 16.04/16.10 (tested)

### Hardware
Wifi adapter (support AP/monitor mode) available for WiFi-Pumpkin to work.
#### Wireless Adapters

Your USB WIFI adapter must have support AP/monitor mode. how to check this ? 
execute this command on terminal:
``` sh
 iw list
```
If there is 'AP' in the list of "Supported interface modes" your device will support.

#### Another method:
* Find your kernel driver module in use by issuing the below command:
``` sh
 lspci -k | grep -A 3 -i network
```
(example module: ath9k)
next, use the below command to find out your wifi capabilities (replace ath9k by your kernel driver):
``` sh
modinfo ath9k | grep depend
```
If the above output includes “mac80211” then it means your wifi card will support the AP mode.

 The adapter needs to have drivers for GNU/Linux.
* another website list devices supported [here](http://elinux.org/RPi_USB_Wi-Fi_Adapters)
* check kernel drive [wireless.wiki](https://wireless.wiki.kernel.org/en/users/drivers)


### To install Another linux distro
---
however would most likely also work in debian based systems.

#### dependencies softwares
- hostapd
- isc-dhcp-server (optional)
- php5-cli (optional)
- Linux require soft: 
     * rfkill , iptables , nmcli

To Install [Pyqt4](http://pythoncentral.io/install-pyside-pyqt-on-windows-mac-linux/)


Install the dependencies:
```sh
pip install -r requirements.txt
```
### Installation on Pentoo or Gentoo (or related Distros) 
https://gpo.zugaina.org/net-wireless/wifi-pumpkin (overlay search @ gpo.zuggania.org) 

 ` layman -S && layman -L && layman -a pentoo if not added.. `
newer : `` eselect  repository add pentoo git https://github.com/pentoo/pentoo-overlay.git``
``` emerge -av net-wireless/wifi-pumpkin ```
Y/N

###**Sabayon Linux** , May be in pentest(built-from-pentoo etc) bin-repo via enman , 

or likeise emerged however 

**equo i net-wireless/wifi-pumpkin** is often the best option for optimal results.

#### wiki Resoruces.. for Gentoo tools mentioned. 
* https://github.com/pentoo/pentoo-overlay
* https://wiki.gentoo.org/wiki/Layman
* https://github.com/Sabayon/enman
* https://wiki.gentoo.org/wiki/Eselect/Repository
* https://wiki.sabayon.org/index.php?title=HOWTO:_Safely_mix_Entropy_and_Portage

refer to the wiki for [Installation](https://github.com/P0cL4bs/WiFi-Pumpkin/wiki/Installation)