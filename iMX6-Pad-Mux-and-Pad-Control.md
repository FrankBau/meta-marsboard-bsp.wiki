## Pad Control

The **electrical behaviour** of most iMX6 pads can be controlled by pad control registers. This is described in detail in the "IOMUX Controller (IOMUXC)" chapter of the [[iMX6 Reference Manual]]. 

Control capabilities include:
* optional hysteresis (Schmitt-Trigger input)
* optional pull-down or pull-up resistors
* optional open-drain output
* pad speed and slew-rate settings
* output driver strength

## Device Tree settings

The [[Device Tree]] allows to express pad multiplexing and pad control.

Example:

    &iomuxc {
    	pinctrl-names = "default";
    	pinctrl-0 = <&pinctrl_hog>;
    
    	hog {
    		pinctrl_hog: hoggrp {
    		fsl,pins = < 
    			/* gpio-leds */
    			MX6QDL_PAD_EIM_D28__GPIO3_IO28 0x80000000
    			MX6QDL_PAD_EIM_A25__GPIO5_IO02 0x80000000
    
    			/* J11 pins 32, 34, 36, 38 */
    			MX6QDL_PAD_CSI0_DAT8__GPIO5_IO26	8
    			MX6QDL_PAD_CSI0_DAT9__GPIO5_IO27	8
    			MX6QDL_PAD_KEY_COL1__GPIO4_IO08		8
    			MX6QDL_PAD_KEY_ROW1__GPIO4_IO09		8
    		>;
    		};
    	};
    };

Lets take pin 38 of MarS Board header J11 as an example. In the MarS Board schematics, this pin is connected to net `I2C1_SDA`. The other end of this net is iMX6 pad `CSI0_DAT8`. Lets say, for example, we don't want to use neither the I²C nor the CSI (display) function of this pad. It should function as a general purpose output. This is done by the line  `MX6QDL_PAD_CSI0_DAT8__GPIO5_IO26	8`.

### Pad Muxing

The first macro `MX6QDL_PAD_CSI0_DAT8__GPIO5_IO26` does the pad multiplexing. The substring `CSI0_DAT8` after the prefix `MX6QDL_PAD_` and before the double underscore refers to the iMX6 pad name and the substring after the double underscore refers to the desired pad function: `GPIO5_IO26`.

All these mystical macros are defined in file `imx6q-pinfunc.h` in the `build/tmp/work/marsboard-poky-linux-gnueabi/linux-marsboard/3.10.53-r0/git/arch/arm/boot/dts` folder. 

### pad Control

The number `8` after the pad muxing macro refers to the pad control. To understand this value, you may check the [[iMX6 Reference Manual]] for register `IOMUXC_SW_PAD_CTL_PAD_CSI0_DATA08`. The `8` is a bitwise composition of the following:

* (0<<0) : slow slew rate
* (1<<3) : output drive strength of 150 Ohm at 3.3 V
* (0<<6) : low speed (<50 MHz)

Besides the [[iMX6 Reference Manual]] there is a recent application note "AN5078":http://cache.freescale.com/files/32bit/doc/app_note/AN5078.pdf
describing the versatile pad control options. 

There are two special values. 

* 0x80000000 means: pad already configured, e.g. by the boot loader
* Bit 30 set to 1 means: software input on (SION) whcih means that the logical value of an output can be read back (see this post for discussion: http://permalink.gmane.org/gmane.linux.ports.arm.kernel/295260)   
