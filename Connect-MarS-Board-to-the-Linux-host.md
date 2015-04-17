# Connect using USB

On the Linux host you need a serial console program like **minicom**.

On the host, the user must be a member of the dialout group (or otherwise use sudo) be be allowed to use a serial port. 

Connect the target (MarS Board) to the host with a USB cable. On the target side, use the mini USB _debug_ port which is located next to the network connector. 

Configure minicom (Ctrl+A O) 
* Serial Port Setup to use the correct serial device (/dev/ttyUSB0 in most cases) with 115200 baud and no hw flow control
* Screen and Keyboard to "enable line wrap" (if you like)
* optional: enable the minicom logging option (Ctrl+A L).

Save your setup as default.

Exit minicom by pressing Ctrl+A X and re-open minicom.

on the MarS Board:
* set boot mode switch SW1 to "SPI-NOR boot" position: Jumper 1: OFF, 2: OFF
* insert a microSD card with a Linux image
* press the reset button or power on, the U-Boot boot loader will show-up. 

If U-Boot was configured correctly, it will load the Linux kernel and pass control to it. 
After Linux boot has completed, a login prompt appears on the terminal. 
Login as "root" on the MarS Board. 
No password is required (if the Linux image was configured with debug-tweaks).
When you're done with Linux, issue a halt command for properly unmounting the filesystem.

After board reset, you may interrupt the boot process by quickly pressing any key in the terminal window.
U-Boot stops the boot process and shows a U-Boot shell with many useful commands, especially for
maintenance and configuration.

Two green LEDs on the board (rx and tx) will flash for each symbol which is passed on the serial (debug) port, 
thereby indicating successfull communication.

# Connect using Network

This assumes that you have included a ssh server in the MarS Board image, see [[Configure the Image]].

Connect host and target to the same network with a DHCP server. 

Find target ip v4 address, say x.y.z.t,  e.g. by using a USB connection and the ifconfig command or
checking the DHCP server log. 

On the host use the command

    ssh -l root x.y.z.t

to connect to the target or 

    scp myfile root@x.y.z.t:/home/root

to copy files to or from the target.
