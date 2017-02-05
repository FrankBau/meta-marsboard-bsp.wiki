Using a I2C device is similar to using a SPI device.

## Check for i2c Devices on the Target

    root@marsboard:~# ls -l /dev/i2c-*
    crw------- 1 root root 89, 0 Jan  1  1970 /dev/i2c-0
    crw------- 1 root root 89, 1 Jan  1  1970 /dev/i2c-1
    crw------- 1 root root 89, 2 Jan  1  1970 /dev/i2c-2

If the i2c device is not yet present, you must execute the following three steps:

### Check/edit the device tree source (.dts file)

### Compile the device tree source to a binary (.dtb file)

### Put the .dtb on the boot partition of the SD card

## Accessing I2C Devices from the Command Line

There is a set of convenient tools available for i2c communication from the command line, the [i2c-tools](www.lm-sensors.org/wiki/I2CTools). There is already a bitbake recipe to build these tools, and possibly the i2c-tools
are already included in your image. You can test this from the command line on the target by typing

    root@marsboard:~# i2cdetect -y 1

Which gives you an overview over the attached I2C devices:

         0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f

    00:          -- -- -- -- -- -- -- -- -- -- -- -- --

    10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --

    20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --

    30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --

    40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --

    50: UU -- -- -- -- -- -- -- -- -- -- -- -- -- -- --

    60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --

    70: -- -- -- -- -- -- -- --


If this command is not found, you may

### Bitbake i2c-tools

    bitbake i2c-tools

and install the packages built on the target root file system.

### Include i2c-tools in your image 

See [[Configure the Image]], especially the line

    IMAGE_INSTALL_append += " i2c-tools"

Note, that you have to rebuild the image afterwards and install it on the sd card, see [[Prepare SD card]].

## Accessing I2C Devices from a C Program

```C
    #include <stdio.h>
    #include <linux/i2c.h>
    #include <linux/i2c-dev.h>
    #include <fcntl.h>
    #include <stdlib.h>
    #include <unistd.h>
    #include <sys/ioctl.h>
    #include <string.h>
    ...

    int file = open( "/dev/i2c-0", O_RDWR);
    if (file < 0) perror("open"); //TODO: error handling 

    unsigned char inbuf
    unsigned char outbuf;
    struct i2c_rdwr_ioctl_data packets;
    struct i2c_msg msg[2];

    msg[0].addr  = addr;
    msg[0].flags = 0;
    msg[0].len   = sizeof(outbuf);
    msg[0].buf   = &outbuf;

    /* The data will get returned in this structure */
    msg[1].addr  = addr;
    msg[1].flags = I2C_M_RD/* | I2C_M_NOSTART*/;
    msg[1].len   = sizeof(inbuf);
    msg[1].buf   = &inbuf;

    /* Send the request to the kernel and get the result back */
    packets.msgs      = msg;
    packets.nmsgs     = 2;
    if(ioctl(file, I2C_RDWR, &packets) < 0) perror("ioctl"); 
    ...
    close(file);
```

## Further Reading
* https://www.kernel.org/doc/Documentation/i2c/dev-interface
* http://elinux.org/Interfacing_with_I2C_Devices