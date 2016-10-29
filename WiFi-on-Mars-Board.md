This was tested with Edimax Technology Co., Ltd EW-7811Un 802.11n Wireless Adapter [Realtek RTL8188CUS] USB Dongle (USB ID 7392:7811).

Enable Realtek RTL8192CU/RTL8188CU USB Wireless Network Adapter in the Linux kernel config:

in menuconfig menu enable:

    -> Device Drivers
      -> USB support
         -> USB Wireless Device Management support
           -> Realtek rtlwifi family of devices
             -> Realtek RTL8192CU/RTL8188CU USB Wireless Network Adapter

    -> Device Drivers
      -> Network device support
        -> Wireless LAN

You also need to copy the firmware to the rootfs:

    /lib/firmware/rtlwifi/rtl8192cufw_TMSC.bin

This file can be found on your Linux host in the same folder.

Boot your target and check that the driver is loaded:

    root@marsboard:~#  dmesg | grep  wifi
    [    3.897278] rtl8192cu: Loading firmware rtlwifi/rtl8192cufw_TMSC.bin

Use 

    rfkill unblock all

to unblockwlan2     IEEE 802.11bgn  ESSID:"wlan@bauernoeppel.de"  
          Mode:Managed  Frequency:2.437 GHz  Access Point: 9C:D6:43:2E:5B:80   
          Bit Rate=72.2 Mb/s   Tx-Power=20 dBm   
          Retry short limit:7   RTS thr=2347 B   Fragment thr:off
          Power Management:off
          Link Quality=70/70  Signal level=-38 dBm  
          Rx invalid nwid:0  Rx invalid crypt:0  Rx invalid frag:0
          Tx excessive retries:0  Invalid misc:4   Missed beacon:0
 all wireless network interfaces.

Scan the available networks with

    iw wlan0 scan | grep ESSID

Choose your favorite WiFi network and edit `/etc/wpa_supplicant.conf` accordingly:

    ctrl_interface=/var/run/wpa_supplicant
    ctrl_interface_group=0
    update_config=1

    network={
        key_mgmt=WPA-PSK
        ssid="my favorite WiFi network"
        psk="my secret password"
    }

Note: storing the plaintext password in a file is unsafe! It's just for testing, there are more advanced ways to handle WiFi passwords.
 
Check/edit `/etc/network/interfaces` to contain the following lines:

    # Wireless interfaces
    auto wlan0
    iface wlan0 inet dhcp
        wpa-conf /etc/wpa_supplicant.conf

Now, stop and (re)start the network services:

    /etc/init.d/networking stop
    /etc/init.d/networking start

## Useful tools

 * bitbake crda - [CRDA](https://wireless.wiki.kernel.org/en/developers/regulatory/crda) (Central Regulatory Domain Agent) database `iw reg set DE`
 * bitbake dhcp - for getting an ip address `dhclient wlan0`

Kernel support: https://wireless.wiki.kernel.org/en/users/drivers/rtl819x

### Ubuntu 16.04 for comparison
(connects to WPA2 PSK network) 

    $ lsmod
    rtl8xxxu               73728  0
    rtl8192cu              69632  0
    rtl_usb                20480  1 rtl8192cu
    rtl8192c_common        53248  1 rtl8192cu
    rtlwifi                77824  3 rtl_usb,rtl8192c_common,rtl8192cu
    mac80211              737280  4 rtl8xxxu,rtl_usb,rtlwifi,rtl8192cu
    cfg80211              565248  2 mac80211,rtlwifi

    $ $ modprobe -c | grep -i "7392.7811"
    alias usb:v7392p7811d*dc*dsc*dp*ic*isc*ip*in* rtl8192cu
    alias usb:v7392p7811d*dc*dsc*dp*icFFiscFFipFFin* rtl8xxxu

    $ iwconfig
    wlan2     IEEE 802.11bgn  ESSID:"XXXXXXXXXXXXXXXXX"  
              Mode:Managed  Frequency:2.437 GHz  Access Point: 9C:D6:43:2E:5B:80   
              Bit Rate=72.2 Mb/s   Tx-Power=20 dBm   
              Retry short limit:7   RTS thr=2347 B   Fragment thr:off
              Power Management:off
              Link Quality=70/70  Signal level=-38 dBm  
              Rx invalid nwid:0  Rx invalid crypt:0  Rx invalid frag:0
              Tx excessive retries:0  Invalid misc:4   Missed beacon:0
