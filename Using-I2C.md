Using a I2C device is similar to using a SPI device.

## Check for i2c devices on the target

    ls -l /dev/i2c*

If the i2c device is already present, you may skip the following steps:

### Check/edit the device tree source (.dts file)

### Compile the device tree source to a binary (.dtb file)

### Put the .dtb on the boot partition of the SD card

## Read from/write to I2C devices from userspace

There is a set of convenient tools available for i2c communication from the command line, the [i2c-tools](www.lm-sensors.org/wiki/I2CTools). There is already a bitbake recipe to build these tools, and possibly the i2c- tools
are already included in your image. You can test this from the command line on the target by typing

    i2cget

Which should give you usage instructions.

If this command is not found, you may

### Bitbake i2c-tools

    bitbake i2c-tools

and install the packages built on the target root file system.

### Include i2c-tools in your image 

See [[Configure the Image]], especially the line

    IMAGE_INSTALL_append += " i2c-tools"

Note, that you have to rebuild the image afterwards and install it on the sd card, see [[Prepare SD card]].

## Further Reading
* http://elinux.org/Interfacing_with_I2C_Devices