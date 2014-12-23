# Yocto built Linux image

There are many ways to build a Linux image, we use the [[Yocto]] approach with which you can tailor your own embedded Linux distribution.

The user on the Linux host must be able to get root access for 
* installing software (sudo apt-get install ...)
* [[Preparing SD card]] (dd, mount, fdisk, ...)

For testing, a Ubuntu 14.04 on a machine with 64-Bit i7 quad-core CPU, 32 GB memory and fast SDD disks were used. Expect 30 to 90 GB of disk space for a clean build which may last 2 hours or more. But: it's really worth it.

## First Setup

Check the [[Yocto]] [documentation](http://www.yoctoproject.org/docs/1.7/mega-manual/mega-manual.html) and install some basic tools:

    $ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm

Use the "meta" sources from the online repo: https://github.com/Freescale/fsl-community-bsp-platform/tree/dizzy

Read and follow the README from the repo website on how to set up repo tool.

Now, get the "meta" sources:

    repo init -u https://github.com/Freescale/fsl-community-bsp-platform -b daisy
    repo sync 

You may repeat repo sync later to stay in touch with remote updates. But, be careful not to loose your work!

## adding the MarS Board layer

The fsl-community-bsp-platform supports a number of boards, but not the MarS Board. So, before building an image you need to install a little more stuff:

## Bitbake shell

Yocto uses the OpenEmbedded **bitbake** mechanism to build things (images, packages, ...)

## Building an image

For the first time, you might want to build a tiny image because you quickly see the results. 

open a bitbake shell and enter:

    $ bitbake core-image-minimal

Go, have a coffee or two and "after a while" the image is built.
