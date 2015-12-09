A desktop Linux **build host** is needed for cross-compilation and building all packages and the embedded Linux image. For reference, Ubuntu 14.04 on a 64-Bit machine with i7 quad-core CPU, 32 GB of main memory and two fast SDDs was used. Expect 30 to 90 GB of disk space for a clean build which may last 2 hours or more on this machine.

Using a fast laptop is also possible. Using a *virtual machine* is nearly impossible because the build process needs fast CPUs, lots of memory and a fast disk.  

Sudo access is not needed for the Yocto build process, but the user on the build host must be able to **sudo** for 
* installing software packages (sudo apt-get install ...)
* [[Prepare SD card]] (dd, mount, fdisk, ...)
* open a system console on the target via a terminal program (recommended: minicom) 

## Setup Linux Build Host

Check the [[Yocto]] [documentation](http://www.yoctoproject.org/docs/1.7/mega-manual/mega-manual.html) and install some basic tools:

    $ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm

In addition, you need to install the `repo` utiliy:

    mkdir ~/bin
    curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
    chmod a+x ~/bin/repo 

## Get the Freescale Community BSP Source Code

The source code from the Freescale Community BSP located at https://github.com/Freescale/fsl-community-bsp-platform/tree/master will be used for development plus a tiny board specific layer (meta-marsboard) from this repository. 

Read and follow the README from https://github.com/Freescale/fsl-community-bsp-platform/tree/master.
The last instructions will setup the fsl-community-bsp (meta-)source code:

    mkdir mars
    cd mars
    repo init -u https://github.com/Freescale/fsl-community-bsp-platform -b fido
    repo sync 

The top level directory (in this example: mars) is called **BSPDIR** in yocto.

Note that one cannot move the directory tree to another top level directory later, because the absolute path will be hardcoded in neaarly every build artefact. Choose BSPDIR carefully.

You may repeat `repo sync` later to stay in touch with remote updates. But, be careful not to loose your current work! You may also change to a newer branch as they become available.

## Add the MarS Board layer

It's assumed you are in BSPDIR.

    cd sources
    git clone -b fido https://github.com/FrankBau/meta-marsboard-bsp

(Use the same branch as for the Freescale Community BSP)

This will create a `meta-marsboard-bsp` folder parallel to the existing `meta-*` folders. 

Now, return to the BSPDIR and enter

      MACHINE=marsboard source setup-environment build

This will create a `build` folder where all build artefacts will be created. That folder also contains
some configuration fiiles which need to be adapted next.

Goto the `build` folder and edit the `bblayers.conf` file in the `conf` subfolder. In the `bblayers.conf` file, add a last line to the list of layer describing the `meta-marsboard-bsp` layer as follows:

      ${BSPDIR}/sources/meta-fsl-arm \
      ${BSPDIR}/sources/meta-fsl-arm-extra \
      ${BSPDIR}/sources/meta-fsl-demos \  
      ${BSPDIR}/sources/meta-marsboard-bsp \
    "

There is another important file in the `conf` subfolder: `local.conf`. It contains many settings (like the `MACHINE` name) and may also be used to add more packages to images. 

Check resp. change the machine definition in `local.conf`. It should be:

      MACHINE ??= 'marsboard'

This is also the right moment to change DISTRO_FEATURES. This depends on your project.
For example, I prefer to use a plain framebuffer for HDMI output, not a windowing system.
to achieve this, add a line:

    # we are using framebuffer but no windowing system
    DISTRO_FEATURES_remove = "x11 wayland"

You may change DISTRO_FEATURES later. But, after changing it, a clean build of all packages is required because certain DISTRO_FEATURES trigger reconfiguration of many packages.

Now you are ready to build a first Linux image from the build folder:

    bitbake core-image-minimal 

Further Reading:

* [[Build the U Boot boot loader]] or
* [[Build a Linux image]]
