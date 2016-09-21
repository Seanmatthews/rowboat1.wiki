We use the [Odroid Wifi Module 4](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G141630348024) to connect a computer directly to the GoPro Hero 4 Black that's mounted to the outside of the sub. However, since the computer is running Ubuntu server, it does not have run network-manager like the desktop version, and does not automatically bring up the wifi module on the wlan0 interface. Connect to an existing wifi network with the following instructions:

1. Ensure that the computer has internet access
1. `apt-get install wpasupplicant`
1. `ip link set wlan0 up`
1. `wpa_passphrase <SSID> <password>` where _SSID_ is the name of the wireless network and _password_ is the network's password
1. Copy the resultant string of characters from `psk=...`
1. Add the following interface to your **/etc/network/interfaces** file:
```
auto wlan0
iface wlan0 inet dhcp
  wpa-ssid <SSID>
  wpa-psk <copied psk string>
```

The interface will come up when the computer boots. To start it immediately, perform the command `ifup wlan0`.

# References
* https://wiki.debian.org/WiFi/HowToUse