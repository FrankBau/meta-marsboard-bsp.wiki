## Device Tree

You must enable a SPI bus and route it to the MarS board headers in the device tree:

### edit/check kernel config 

from a bitbake shell:

    bitbake -c menuconfig virtual/kernel

in the kernel config menu enable (if not already enabled:

    Device Drivers
        [*] SPI support
            <*>   Freescale i.MX SPI controllers


### Device Tree

within iomuxc/imx6q-marsboard block add a new block:

		pinctrl_ecspi2: ecspi2grp {
			fsl,pins = <
				MX6QDL_PAD_EIM_CS0__ECSPI2_SCLK		0x100b1
				MX6QDL_PAD_EIM_CS1__ECSPI2_MOSI		0x100b1
				MX6QDL_PAD_EIM_OE__ECSPI2_MISO		0x100b1
				MX6QDL_PAD_EIM_LBA__GPIO2_IO27		0x000b1	/* CS0 */
				MX6QDL_PAD_EIM_A17__GPIO2_IO21		0x000b1	/* IRQ */
			>;
		};

at global level at the very end add a block:

    &ecspi2 {
	fsl,spi-num-chipselects = <1>;
	cs-gpios = <&gpio1 27 GPIO_ACTIVE_LOW>;
	pinctrl-names = "default";
	pinctrl-0 = <&pinctrl_ecspi2>;
	status = "okay";

	spidev@0x00 {
		compatible = "spidev";
		spi-max-frequency = <20000000>;
		reg = <0>;
	};
   };

The `spidev@0x00` subblock loads the spidev driver which creates a /dev tree entry:


## Userland Tools

* https://github.com/scottellis/spiloop