This is based on Ryan Nguyen's blog: http://embeddedarea.com/usb-wifi-with-yocto-on-mars-board/

Under construction - still issues with Edimax Technology Co., Ltd EW-7811Un 802.11n Wireless Adapter [Realtek RTL8188CUS] USB Dongle (USB ID 7392:7811)

There are a few steps necessary on the target after you have installed the WiFi enabled image.

Check with 

    dmesg | grep  wifi

that the WiFi dongle was found and the firmware loaded correctly. 

Use 

    rfkill unblock all

to unblock all wireless network interfaces.

Scan the available networks with

    iwlist wlan0 scan | grep ESSID

Choose your favorite WiFi network and edit `/etc/wpa_supplicant.conf` accordingly:

    ctrl_interface=/var/run/wpa_supplicant
    ctrl_interface_group=0
    update_config=1

    network={
        key_mgmt=WPA-PSK
        ssid="my favorite WiFi network"
        psk="my secret password"
    }

Check/edit `/etc/network/interfaces` to contain the following lines:

    # Wireless interfaces
    auto wlan0
    iface wlan0 inet dhcp
    wpa-conf /etc/wpa_supplicant.conf

## Useful tools

 * bitbake crda - [CRDA](https://wireless.wiki.kernel.org/en/developers/regulatory/crda) (Central Regulatory Domain Agent) database `iw reg set DE`
 * bitbake dhcp - for getting an ip address `dhclient wlan0`

