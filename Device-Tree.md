The Device Tree describes the hardware (chip and board level). This is especially needed for **platform devices**, i.e. devices which cannot be detected automatically by software (unlike plug-and-play devices like PCI or USB devices). 

For a working example extending the device tree with an additional PWM function, see [[Using PWM]].
  
## Device Tree Structure

The device tree source file for the MarS Board is originally located close to the recipe:

<pre>
ls ../sources/meta-marsboard-bsp/recipes-kernel/linux/linux-marsboard-3.10.53/marsboard/
defconfig  imx6q-marsboard.dts
</pre>

and copied to the build folder during the `bitbake -c unpack virtual/kernel` step:

<pre>
build/tmp/work/marsboard-poky-linux-gnueabi/linux-marsboard/3.10.53-r0/git/arch/arm/boot/dts/imx6q-marsboard.dts
</pre>

It contains **nodes** and node **properties** (key-value pairs). Nodes are hierarchically organized in a tree. At the top level you find the **root node** `/`:

<pre>
/ { 
	model = "Marsboard i.MX6 Dual Board";
	compatible = "embest,imx6q-marsboard", "fsl,imx6q";
	...
};
</pre>

After the root node you may find sections like 

<pre>
&uart1 {
  pinctrl-names = "default";
  pinctrl-0 = <&pinctrl_uart1_1>;
  status = "okay";
};
</pre>


These sections add or modify properties of a node defined elsewhere, often in include files.

For example, `&uart1` designates the node with **label** `uart1`. It is defined in the include file `imx6qdl.dtsi` included by `imx6q.dtsi`. Those include files contain iMX6Q specific on-chip resources:

<pre>
/ {
	...
	soc {
		...
		aips-bus@02000000 { /* AIPS1 */
			...
			spba-bus@02000000 {
				...@
				uart1: serial@02020000 {
					compatible = "fsl,imx6q-uart", "fsl,imx21-uart";
					reg = <0x02020000 0x4000>;
					interrupts = <0 26 0x04>;
					clocks = <&clks 160>, <&clks 161>;
					clock-names = "ipg", "per";
					dmas = <&sdma 25 4 0>, <&sdma 26 4 0>;
					dma-names = "rx", "tx";
					status = "disabled";
				};
				...
</pre>

In this example one can see that the UART resources are defined in the SoC tree, but _disabled_ because the chip vendor does not know whether and how the UART is routed on the board. So the board support packages contains board specific stuff like:

* UART1 is available on the board: `status = "okay";` (which overrides `status = "disabled";`)
* The iMX6Q UART1 function is routed to a specific group of chip pads: `pinctrl-0 = <&pinctrl_uart1_1>;`

Note that `&pinctrl_uart1_1` is another label which is also defined in the include file `imx6qdl.dtsi`

<pre>
&iomuxc {
	...
	uart1 {
		pinctrl_uart1_1: uart1grp-1 {
			fsl,pins = <
				MX6QDL_PAD_CSI0_DAT10__UART1_TX_DATA 0x1b0b1
				MX6QDL_PAD_CSI0_DAT11__UART1_RX_DATA 0x1b0b1
			>;
		};
	};
	...
</pre>

## Device Tree Compilation

The device tree is automatically compiled with `bitbake virtual/kernel`. Or, when you have opened a devshell by typing `bitbake -c devshell virtual/kernel`, simply enter: `make imx6q-marsboard.dtb`  

The output (device tree blob) is

<pre>
build/tmp/work/marsboard-poky-linux-gnueabi/linux-marsboard/3.10.53-r0/build/arch/arm/boot/dts/imx6q-marsboard.dtb
</pre>

which is finally copied to 

<pre>
build/tmp/deploy/images/marsboard/uImage-imx6q-marsboard.dtb
</pre>

and put into the sd card image.

For a faster re-compile cycle open a devshell:

<pre>
bitbake -c devshell virtual/kernel
</pre>

and, in the devshell, enter

<pre>
make imx6q-marsboard.dtb
</pre>

## Device Tree Inspection on the Target

The device tree can be displayed from the target linux shell by typing

`ls /proc/device-tree` 
`find /proc/device-tree/`

etc.. 

(The kernel needs to be configured with CONFIG_PROC_DEVICETREE to enable this.)

## Further Reading

* Device Trees for Dummies http://events.linuxfoundation.org/sites/events/files/slides/petazzoni-device-tree-dummies.pdf
* Device Tree Usage http://www.devicetree.org/Device_Tree_Usage
* devicetree: kernel internals and practical troubleshooting http://events.linuxfoundation.org/sites/events/files/slides/dt_internals.pdf