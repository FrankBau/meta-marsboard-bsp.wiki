The stock [[U-Boot]] is too old to be used with a newer Linux kernel like 3.10.17 which uses a [[Device Tree Blob]]. Therefore, U-Boot needs to be updated. 

Note: **this voids your warranty**, so be careful. You might want to save the original U-Boot first (extract it form SPI flash and save it on a microSD card)

Note: Only a known-good (tested!) U-Boot should be put in SPI flash because otherwise, the board might not boot at all. Testing means downloading and executing it by using USB Boot or trusting a stranger.

### Prerequisites

* [[MarS Board]] in USB-OTG Bootmode [[USB-OTG Boot]]
* A u-boot.imx file, see [[Build the U-Boot boot loader]]
* The imx_usb_loader tool from Boundary Devices installed on your build host (You can download and build it from https://github.com/boundarydevices/imx_usb_loader)

### Procedure

On the build host:

Copy u-boot.imx on a microSD card. You may use the same card that you might have prepared for the Linux image (see [[Build a Linux image]] and [[Prepare SD card]]).
In the following we assume that the first partition of the micro SD card contains a FAT file system that is mounted as /media/frank/uboot

    sudo cp '.../fsl-community-bsp/build/tmp/deploy/images/marsboard/u-boot.imx' /media/frank/uboot
    sync
    sudo umount /media/frank/uboot

Remove the card and insert it in the target (Mars Board)

Connect MarS Board via USB-OTG and download u-boot.imx via USB (see [[USB-OTG Boot]]) 

    sudo .../imx_usb .../fsl-community-bsp/build/tmp/deploy/images/marsboard/u-boot.imx

Connect to MarS Board using the other mini USB ("debug") port and a terminal program (minicom):

    sudo minicom -D/dev/ttyUSB0
    Welcome to minicom 2.7
    
    OPTIONS: I18n 
    Compiled on Jan  1 2014, 17:13:19.
    Port /dev/ttyUSB1, 11:29:17
    Press CTRL-A Z for help on special keysflashed 
    ==> 

In the terminal, check u-boot version and find the u-boot.imx file on sd-card:

    ==> ver
    ==> fatls mmc 0:1 / 

The device:partion may vary, depending on U-Boot version. If U-Boot "hangs", re-boot and try other device:partition

Load u-boot.imx file into memory, starting at address `0x10800000`. This is the address normally used for the Linux kernel, so we know there is plenty of free memory available. (Advanced: use `bdinfo` to locate memory.)

    ==> fatload mmc 0:1 0x10800000 /u-boot.imx                               
    334848 bytes read in 32 ms (10 MiB/s)   

Note: If u-boot.imx has a different size, you **must adjust the length parameters** in the following commands. In this example we use a size of 334848 = 0x51C00 bytes. 
For U-Boot 2015.07-rc2 the size is 404480 (0x62C00) bytes.

Erase SPI-NOR flash and write u-boot.imx

The last sf write parameter is the size of u-boot.imx in hex

    sf probe 0
    sf erase 0 0xC0000
    sf write 0x10800000 0x400 0x51C00

The sf erase size is the total size reserved for U-Boot. **SPI partitioning** is as follows:
* U-Boot (u-boot.imx) partition: start at offset 0, size 0xC0000
* U-Boot environment partition: start at offset 0xC0000, size 0x2000
* U-Boot splash screen partition: start at offset 0xC2000, size 0x13e000

Switch boot mode to "SPI-NOR boot", remove the micro SD card and reset board. 
The newly updated U-Boot should boot from SPI flash.

Before Linux will boot, you must [[Set U-Boot Environment]].
If you accidentally bricked your board, you may recover it by using [[USB OTG Boot]].