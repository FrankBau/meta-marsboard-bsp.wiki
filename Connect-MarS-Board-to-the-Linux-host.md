# Connect MarS Board to the Linux host

On the Linux host you need a serial console program like **minicom**.

On the host, the user must be a member of the dialout group (or otherwise use sudo) be be allowed to use a serial port. 

Connect the target (MarS Board) to the host with a USB cable. On the target side, use the mini USB _debug_ port which is located next to the network connector. 

Configure minicom (Ctrl+A O) 
* Serial Port Setup to use the correct serial device (/dev/ttyUSB0 in most cases) with 115200 baud and no hw flow control
* Screen and Keyboard to enable line wrap (if you like)

You may also want to use the minicom logging option (Ctrl+A L)

Save your setup as default.

Exit minicom by pressing Ctrl+A X

After pressing the reset button on the MarS Board, the U-Boot bootlaoder should show-up. You may interrupt the boot process now by presing any key on the Linux host. 

Two green LEDs on the board (rx and tx) will flash for each symbol which is passed on the serial (debug) port.