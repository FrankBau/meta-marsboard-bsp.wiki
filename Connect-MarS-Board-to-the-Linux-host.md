# Connect using USB

On the Linux host you need a serial console program like **minicom**.

On the host, the user must be a member of the dialout group (or otherwise use sudo) be be allowed to use a serial port. 

Connect the target (MarS Board) to the host with a USB cable. On the target side, use the mini USB _debug_ port which is located next to the network connector. 

Configure minicom (Ctrl+A O) 
* Serial Port Setup to use the correct serial device (/dev/ttyUSB0 in most cases) with 115200 baud and no hw flow control
* Screen and Keyboard to "enable line wrap" (if you like)

You may also want to use the minicom logging option (Ctrl+A L)

Save your setup as default.

Exit minicom by pressing Ctrl+A X

After pressing the reset button on the MarS Board, the U-Boot boot loader should show-up. You may interrupt the boot process now by quickly pressing any key on the Linux host. 

Two green LEDs on the board (rx and tx) will flash for each symbol which is passed on the serial (debug) port.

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
