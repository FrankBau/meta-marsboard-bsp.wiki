Using a I2C device is similar to using a SPI device.

## Check for i2c devices on the target

    ls -l /dev/i2c*

If the i2c device is already present, you may skip the following steps:

### Check/edit the device tree source (.dts file)

### Compile the device tree source to a binary (.dtb file)

### Put the .dtb on the boot partition of the SD card

## Read from/write to I2C devices from userspace

The 