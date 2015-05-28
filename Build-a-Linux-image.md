# Build a Linux image (using Yocto)

There are many ways to build a Linux image, we use the [[Yocto]] approach with which you can tailor your own embedded Linux distribution.

A desktop Linux **build host** is needed for cross-compilation and building all packages and the embedded Linux image. For reference, Ubuntu 14.04 on a 64-Bit machine with i7 quad-core CPU, 32 GB of main memory and two fast SDDs was used. Expect 30 to 90 GB of disk space for a clean build which may last 2 hours or more on this machine.

Using a fast laptop is also possible. Using a *virtual machine* is nearly impossible because the build process needs fast CPUs, lots of memory and a fast disk.  

The user on the build host must be able to **sudo** for 
* installing software (sudo apt-get install ...)
* [[Prepare SD card]] (dd, mount, fdisk, ...)
* open a system console on the target via a terminal program (recommended: minicom) 

## Setup Linux Build Host

Check the [[Yocto]] [documentation](http://www.yoctoproject.org/docs/1.7/mega-manual/mega-manual.html) and install some basic tools:

    $ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm

## Get the Freescale Community BSP Source Code

The source code from the Freescale Community BSP located at https://github.com/Freescale/fsl-community-bsp-platform/tree/master will be used for development plus a tiny board specific layer (meta-marsboard) from this repository. 

Read and follow the README from https://github.com/Freescale/fsl-community-bsp-platform/tree/master.
The last instructions will setup the fsl-community-bsp (meta-)source code:

    repo init -u https://github.com/Freescale/fsl-community-bsp-platform -b fido
    repo sync 

You may repeat `repo sync` later to stay in touch with remote updates. But, be careful not to loose your current work! You may also change to a newer branch as they become available.

## Add the MarS Board layer

The fsl-community-bsp-platform supports a number of boards, but not the MarS Board. So, before building an image you need to install the MarS Board layer from https://github.com/FrankBau/meta-marsboard-bsp :

Open a [[bitbake shell]] (which puts you in the `build` folder of the whole tree), enter:

    cd ../sources
    git clone https://github.com/FrankBau/meta-marsboard-bsp
    cd meta-marsboard-bsp
    git checkout fido

(Use the same branch as for the Freescale Community BSP)

This will create a `meta-marsboard-bsp` folder parallel to the existing `meta-*` folders. Now, return to the `build` folder and edit the `bblayers.conf` file in the `conf` subfolder. In the `bblayers.conf` file, add a last line to the list of layer describing the `meta-marsboard-bsp` layer as follows:

      ${BSPDIR}/sources/meta-fsl-arm \
      ${BSPDIR}/sources/meta-fsl-arm-extra \
      ${BSPDIR}/sources/meta-fsl-demos \  
      ${BSPDIR}/sources/meta-marsboard-bsp \
    "

There is another important file in the `conf` subfolder: `local.conf`. It contains many settings (like the `MACHINE` name) and may also be used to add more packages to images. 

Check resp. change the machine definition in `local.conf`. It should be:

      MACHINE ??= 'marsboard'

## Building a first image

For the first time, you might want to build a tiny image because you quickly see the results. 

open a [[bitbake shell]] and enter:

    $ bitbake core-image-minimal

This is a tiny "hello world" type of image. Later you might want to use more involved images like `fsl-image-multimedia-full` and [[Configure the Image]] to your needs.

While bitbake is baking your image, have a coffee or two and read [[Build the U-Boot boot loader]] because the bootloader on the MarS Board needs to updated before you Linux image can boot.  
You may also want to read more about [[bitbake]].
