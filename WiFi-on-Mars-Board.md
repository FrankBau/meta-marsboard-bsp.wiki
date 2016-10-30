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

You also need to copy the firmware to the SD card (e.g. from the Linux host):

    sudo cp '/lib/firmware/rtlwifi'/rtl81* '/media/...

Boot your target and check that the WiFi Dongle is present 

    root@marsboard:~# lsusb
    Bus 001 Device 003: ID 7392:7811  --> EW-7811Un 802.11n Wireless Adapter
    Bus 001 Device 002: ID 1a40:0101  --> on-board USB hub
    Bus 001 Device 001: ID 1d6b:0002  --> Linux root hub

Check that driver is loaded (rtl chipset used in this example):

    root@marsboard:~# dmesg | grep  rtl
    [    3.370008] rtl8192cu: Chip version 0x10
    [    3.509996] rtl8192cu: MAC address: 74:da:38:64:34:6f
    [    3.513928] rtl8192cu: Board Type 0
    [    3.516484] rtl_usb: rx_max_size 15360, rx_urb_num 8, in_ep 1
    [    3.521339] rtl8192cu: Loading firmware rtlwifi/rtl8192cufw_TMSC.bin
    [    3.582235] ieee80211 phy0: Selected rate control algorithm 'rtl_rc'
    [    3.583606] usbcore: registered new interface driver rtl8192cu

Unblock RF transmission and check for networks:
 
    root@marsboard:~# rfkill unblock all

    root@marsboard:~# ifconfig wlan0
    wlan0     Link encap:Ethernet  HWaddr 74:DA:38:64:34:6F  
              UP BROADCAST MULTICAST  MTU:1500  Metric:1
              RX packets:0 errors:0 dropped:0 overruns:0 frame:0
              TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:1000 
              RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

Scan the available networks with

    root@marsboard:~# iw wlan0 scan | grep SSID

Choose your favorite WiFi network and edit `/etc/wpa_supplicant.conf` accordingly:

    ctrl_interface=/var/run/wpa_supplicant
    ctrl_interface_group=0
    update_config=1

    network={
        key_mgmt=WPA-PSK
        ssid="my favorite WiFi network"
        psk="my favorite WiFi networks secret password"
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

For the first time, you will start wpa_supplicant manually and watch the output.
So, first kill existing wpa_supplicant processes:

    root@marsboard:~# killall wpa_supplicant

And run it from the command line as a background process:

    root@marsboard:~# wpa_supplicant -iwlan0 -c/etc/wpa_supplicant.conf &

The oputput will be like:

    Successfully initialized wpa_supplicant
    rtl8192cu: MAC auto ON okay!
    rtl8192cu: Tx queue select: 0x05
    IPv6: ADDRCONF(NETDEV_UP): wlan0: link is not ready
    wlan0: SME: Trying to authenticatwlan0: authenticate with 9c:d6:43:xx:xx:xx (SSID='my favorite WiFi network' freq=2437 MHz)
wlan0: send auth to 9c:d6:43:xx:xx:xx (try 1/3)
wlan0: authenticated
wlan0: Trying to associate with 9c:d6:43:xx:xx:xx (SSID='my favorite WiFi network' freq=2437 MHz)
wlan0: associate with 9c:d6:43:xx:xx:xx (try 1/3)
wlan0: RX AssocResp from 9c:d6:43:xx:xx:xx (capab=0x431 status=0 aid=1)
IPv6: ADDRCONF(NETDEV_CHANGE): wlan0: link becomes ready
wlan0: associated
wlan0: Associated with 9c:d6:43:xx:xx:xx
wlan0: WPA: Key negotiation completed with 9c:d6:43:xx:xx:xx [PTK=CCMP GTK=TKIP]
wlan0: CTRL-EVENT-CONNECTED - Connection to 9c:d6:43:xx:xx:xx completed [id=0 id_str=]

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
    wlan2     IEEE 802.11bgn  ESSID:"my favorite WiFi network"  
              Mode:Managed  Frequency:2.437 GHz  Access Point: 9C:D6:43:XX:XX:XX   
              Bit Rate=72.2 Mb/s   Tx-Power=20 dBm   
              Retry short limit:7   RTS thr=2347 B   Fragment thr:off
              Power Management:off
              Link Quality=70/70  Signal level=-38 dBm  
              Rx invalid nwid:0  Rx invalid crypt:0  Rx invalid frag:0
              Tx excessive retries:0  Invalid misc:4   Missed beacon:0
