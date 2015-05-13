h1. Configure iMX6 pads for serial communication (UART)

h2. Prerequisites
* the device tree source file tmp/work/marsboard-poky-linux-gnueabi/linux-marsboard/3.10.17-r0/git/arch/arm/boot/dts/imx6q-marsboard.dts
* the .dtsi files included by that .dts file i.e.:  
   * tmp/work/marsboard-poky-linux-gnueabi/linux-marsboard/3.10.17-r0/git/arch/arm/boot/dts/imx6q.dtsi and
   * tmp/work/marsboard-poky-linux-gnueabi/linux-marsboard/3.10.17-r0/git/arch/arm/boot/dts/imx6qdl.dtsi and
* the MarS Board schematics
 
In the schematics, you ẃill find UART1 which is available on the extension headers. 
The two most important pins are 
* UART1_TX_DATA as J11 pin 11 and
* UART1_RX_DATA as J11 pin 13

The .dts file shows that this uart is already configured in the device tree (if not present for your sources, you must add these lines:)

<pre>
&uart1 {
  pinctrl-names = "default";
  pinctrl-0 = <&pinctrl_uart1_1>;
  status = "okay";
};
</pre>

`pinctrl_uart1_1` decribres the pads actually used for uart1. They can be routed (programmed) in several ways. The `pinctrl_uart1_1` way is described in `imx6qdl.dtsi` as:

<pre>
fsl,pins = <
    MX6QDL_PAD_CSI0_DAT10__UART1_TX_DATA 0x1b0b1
    MX6QDL_PAD_CSI0_DAT11__UART1_RX_DATA 0x1b0b1
>;
</pre>

This is correct, because form the scematics you see that those iMX6 pads are connected to the J1 pin 11 and pin 13. Note that there may be alternative pin definitions because in many cases, the i.MX6 can route the same hardware interface to different IO pads. For example, look at: `pinctrl_uart1_2`.

All serial ports described in the .dts are already mapped by the linux kernel to serial devices. On the target enter:

<pre>
root@marsboard:~# ls -l /dev/ttym*                                              
crw------- 1 root root 207, 16 Dec  9 20:59 /dev/ttymxc0                        
crw------- 1 root tty  207, 17 Dec  9 21:19 /dev/ttymxc1                        
crw------- 1 root root 207, 18 Jan  1  1970 /dev/ttymxc2    
</pre>

Their order corresponds to the .dts file: uart1, uart2, uart3. (uart4 and uart5 are not configured).

uart2 is used by the linux terminal for stdin and stdout. This was done in the linux command line (configured from the U-Boot shell). To print the kernel command line, enter:

<pre>
root@marsboard:~# cat /proc/cmdline                                             
console=ttymxc1,115200 root=/dev/mmcblk0p2 rootwait    
</pre>
  
To check this, enter something on stdin and watch the echon on stdout:

<pre>
root@marsboard:~# echo "Hello from stdin" > /dev/ttymxc1                        
Hello from stdin   
</pre>

Similiar, you can check uart1 (/dev/ttymxc0). 

You may also use the sysfs entry /sys/class/tty/ttymxc0/ and the program *stty* to configure the serial port.
You may use the program *microcom* on the MarS Board to open a serial terminal.  
