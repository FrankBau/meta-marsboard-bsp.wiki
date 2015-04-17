Prerequisites:

* [[Build a Linux image]] say core-image-minimal (the first "hello world" image you have built)
* a microSD card: 2 GB minimum for tiny images, 4 GB or more recommended
* MarS Board with a boot loader (U-Boot) that is configured to boot Linux from microSD card, see [[Build the U-Boot boot loader]] and [[Update U-Boot in SPI Flash]]

[[Build a Linux image]] builds the image in the subfolder `$(BSPDIR)/build/tmp/deploy/images/marsboard`.
The `core-imageminimal-marsboard.sdcard` file is a sector by sector copy of a bootable microSD card containing two partitions:
* a boot (FAT) partition containing the Linux Kernel (uImage) and Device Tree Blob (*.dtb) 
* a root (ext) partition containing the root file system.

Insert a microSD card into the Linux host. 
Note: all content (files, file systems, partition table,...) will be overwritten!
Be sure that you use the correct device, e.g. by removing and re-inserting the card and checking the disks by entering `lsblk` or `ls -l /dev/disk/by-label/` or `blkid`.

The card should not auto-mount because this might confuse you (resp. Linux) when you make changes like overwriting the partition table etc.. 

Locate the microSD card device by using the above commands like `lsblk`
Lets say, the microSD card is device /dev/sdx (x stands for the letter on your system)
Do not use partitions, i.e. no device names like /dev/sdx1 etc..
 
Copy the .sdcard image to the microSD card device (change sdx to the correct device name!)

    sudo dd if=fsl-community-bsp/build/tmp/deploy/images/marsboard/core-image-minimal-marsboard.sdcard of=/dev/sdx bs=4M conv=fsync

Remove the card from the host. You may re-insert it on the host for checking or better insert in the MarS board and watch it booting, see [[Boot Linux]].

