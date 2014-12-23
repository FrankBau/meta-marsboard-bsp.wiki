You can build U-Boot in serveral ways. 

## From the Yocto build shell

Open a Yocto build shell as described here: 

In the terminal window, enter:

    bitbake virtual/bootloader 

This will build U-boot and the final result **u-boot.imx** can be found in the deployment folder $(BSPDIR)/build/tmp/deploy/images/marsboard/u-boot.imx

You may now
* directly download and execute this file by using [[USB-OTG boot]]
* put the file on a microSD card (lets say to the boot partition), insert the card into the marS Board and [[Update U-Boot in SPI Flash]]
