The stock [[U-Boot]] is too old to be used with a newer Linux kernel like 3.10.17 which uses a [[Device Tree Blob]]. Therefore, U-Boot needs to be updated. 

Note: **this voids your warranty**, so be careful. You might want to save the original U-Boot first (extract it form SPI flash and save it on a microSD card)

Note: Only a known-good (tested!) U-Boot should be put in SPI flash because otherwise, the board might not boot at all. Testing means downloading and executing it by using USB Boot or trusting a stranger.

Prerequisites: 
* [[MarS Board]] in USB-OTG Bootmode [[USB-OTG Boot]]
* A u-boot.imx file, see [[Build the U-Boot boot loader]]

On the build host:

Copy u-boot.imx on a microSD card (ext2 compatible or fat file system partition)

    sudo cp '.../fsl-community-bsp/build/tmp/deploy/images/marsboard/u-boot.imx' /media/...
    sync
    lsblk
    sudo umount /dev/...

Remove the card and insert it in the target (Mars Board)

Connect MarS Board via USB-OTG and download u-boot.imx via USB (see [[USB-OTG Boot]]) 

    sudo .../imx_usb .../fsl-community-bsp/build/tmp/deploy/images/marsboard/u-boot.imx

Connect to MarS Board using the othe mini USB ("debug") port and a terminal program minicom

    sudo minicom -D/dev/ttyUSB0
    Welcome to minicom 2.7
    
    OPTIONS: I18n 
    Compiled on Jan  1 2014, 17:13:19.
    Port /dev/ttyUSB1, 11:29:17
    Press CTRL-A Z for help on special keysflashed 
    ==> 

In the terminal, check u-boot version and find the u-boot.imx file on sd-card:

    ==> ver
    ==> ext2ls mmc 0:2 / 

The device:partion may vary, depending on U-Boot version. If U-Boot "hangs", re-boot and try other device:partition

Note: U-Boot could also be on partition 1 (FAT). In that case use fatload mmc 0:1

Load u-boot.imx file into memory, starting at address 0x10800000

This is the address normally used for the Linux kernel, so we know there is plenty of free memory available. (Advanced: use bdinfo to locate memory.)

    ==> ext2load mmc 0:2 0x10800000 /u-boot.imx                               
    295172 bytes read in 133 ms (2.1 MiB/s)   

Note: If u-boot.imx has a different size, you **must adjust the length parameters** (_0x50000_) in the following commands. 

Erase SPI-NOR flash and write u-boot.imx

The sf len parameter is the rounded-up size of u-boot.imx in hex

    sf probe
    sf erase 0 +0x50 mig000  
    sf write 0x10800000 0x400 0x50000   

Switch boot mode to "SPI-NOR boot", reset board and the newly updated U-Boot should boot.

Before Linux will boot, you must [Set U-Boot Environment].
If you bricked your board, you may recover it by using [[USB OTG Boot]].