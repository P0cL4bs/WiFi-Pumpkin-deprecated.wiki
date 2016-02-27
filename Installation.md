### Installation wiki
It is recommended that list OS is used as it already has most tools installed. also we recommend to use VM(Virtual Machine)

* Kali 2.0/WifiSlax 4.11.1/Parrot 2.0.5

```sh
 git clone https://github.com/P0cL4bs/WiFi-Pumpkin.git
 cd WiFi-Pumpkin
 chmod +x installer.sh
 ./installer.sh --install
```
#####OBS:
kali linux run with sudo command to load the default theme gtk [like this](https://github.com/P0cL4bs/WiFi-Pumpkin#screenshots):
```sh
sudo ./wifi-pumpkin.py
```
### Hardware
#### Wireless Adapters
* we recommended to use [Alfa AWUS036H](http://www.amazon.com/gp/product/B003YI4HRM/?tag=won00-20) 

Your USB WIFI adapter must have support AP/monitor mode. how to check this ? 
execute this command on terminal:
``` sh
 iw list
```
If there is 'AP' in the list of "Supported interface modes" your device will support.
 The adapter needs to have drivers for GNU/Linux.
* another website list devices supported [here](http://elinux.org/RPi_USB_Wi-Fi_Adapters)
* check kernel drive [wireless.wiki](https://wireless.wiki.kernel.org/en/users/drivers)


### To install Another linux distro
---
however would most likely also work in debian based systems.

#### dependencies softwares
- hostapd
- isc-dhcp-server
- php5-cli 
- Linux require soft: 
     * rfkill , iptables , nmcli

To Install [Pyqt4](http://pythoncentral.io/install-pyside-pyqt-on-windows-mac-linux/)


Install the dependencies:
```sh
pip install -r requirements.txt
```

### How To install DHCP
---
#### install DHCP in  Debian-based

##### Ubuntu

```sh
$ sudo apt-get install isc-dhcp-server
```

##### Kali 2.0
----script.sh----
```sh
check_arch=$(uname -m)
if [ "$check_arch" = "i686" ]; then
    wget http://http.kali.org/kali/pool/main/i/isc-dhcp/isc-dhcp-server_4.3.1-6_i386.deb
    dpkg -i isc-dhcp-server_4.3.1-6_i386.deb
elif [ "$check_arch" = "x86_64" ]; then
    wget http://http.kali.org/kali/pool/main/i/isc-dhcp/isc-dhcp-server_4.3.1-6_amd64.deb
    dpkg -i isc-dhcp-server_4.3.1-6_amd64.deb
fi
```

##### Fedora

```sh
$ sudo yum install dhcp
```
##### Blackarch or Arch Assault and Arch Linux
```sh
$ sudo pacman -S dhcp
```
