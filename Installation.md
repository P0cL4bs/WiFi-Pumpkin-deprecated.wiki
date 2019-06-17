### Requirements
You will need to have an Ethernet connection as well as a Wi-Fi adapter that supports Access-Point (Master) mode. The following list of OSes represents recommended environments to run WiFi-Pumpkin, as most of required dependencies are pre-installed. VMs are also recommended.

| OS | Version | 
|:-----------|:------------|
Kali Linux | 2.0
Kali Linux | Rolling Edition 
WifiSlax | 4.11.1/4.12
Parrot OS | 2.0.5/3.0
Ubuntu  | 15.10/16.04
Pentoo | Rolling Edition 

### Installation procedure

```sh
 git clone https://github.com/P0cL4bs/WiFi-Pumpkin.git
 cd WiFi-Pumpkin
 sudo pip2 install -r requirements.txt
 chmod +x installer.sh
 sudo ./installer.sh --install
```
or grab a Debian `*.deb` package from GitHub [Releases](https://github.com/P0cL4bs/WiFi-Pumpkin/releases)
``` sh
sudo dpkg -i wifi-pumpkin-0.8.4-all.deb 
```

##### About the issue with 2 WiFi-adapter for different purposes
> I want to use two wireless adapters, one for WiFi-Pumpkin and other to get an Internet connection. Ethernet isn't an available option.

Version 0.7.5 has added support for this feature. The following OSes are tested to work:

* Kali Linux (version 0.8.5) 
* Kubuntu 15.10 (tested)
* Parrot - 2.0.5/3.0.1 (tested)
* Wifislax - 4.11.1 (coming soon)
* Ubuntu 16.04/16.10 (tested)

### About wireless adapters
Your wireless adapter and your kernel driver must support AP mode. In order to check this, execute this shell command:
``` sh
 iw list
```
If there is 'AP' in the list of "Supported interface modes", your card has support for the desired mode.

##### Another method:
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