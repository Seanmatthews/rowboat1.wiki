The purpose of these instructions is to configure the GL-MT300N so that it piggybacks off of an existing wireless network and creates a local network that includes itself and any devices connected through the LAN and WAN ethernet ports. This configuration allows us to access the system's computers and devices, and use the external network's internet access to pull updates. During normal development, we need not change networks to access the sub. During field development, when the sub surfaces, the router can latch onto the mobile network without exposing the hull to moisture.

# Two LAN Port Mode
On fresh reset:

0. [Optional] Check & download current firmware version [here](http://www.gl-inet.com/firmware/mt300n/).
1. Connect device to computer via the device's labeled LAN port. This is easier on a PC with dual LAN ports because the default IP address will be 192.168.8.1.
2. In a browser, go to **192.168.8.1**. The default password is **admin**.
3. In the router config page, go to Settings > WAN Settings > Repeater.
4. Set the SSID to your wireless network, set your password, and use mode WISP.
5. Go to Settings > Access port and password to set the Access Password for the next step.
5. `ssh root@192.168.8.1`
6. Edit `/etc/config/network` such the first line of `config interface 'lan'` is `option ifname 'eth0.1 eth0.2'`
7. Under `config interface 'wan'`, delete the line starting with **ifname**
8. Power-cycle your device

Now, both the LAN and WAN ethernet ports will act as LAN ports.

# Client Bridge Using Relayd



# References
* https://wiki.openwrt.org/toh/gl-inet/gl.inet_gl-mt300n_v1
* http://www.dd-wrt.com/wiki/index.php/Repeating_Mode_Comparisons