# Recipe

A **recipe** is, in it simplest form, a single text file with a syntax understood by the [[bitbake]] command. 

A simple example is a recipe for [CAN bus](https://en.wikipedia.org/wiki/CAN_bus) related utility programs  
`can-utils_git.bb` in folder `$BSPDIR/sources/meta-openembedded/meta-oe/recipes-extended/socketcan`:

    SUMMARY = "Linux CAN network development utilities"
    DESCRIPTION = "Linux CAN network development"
    LICENSE = "GPLv2 & BSD-3-Clause"
    LIC_FILES_CHKSUM = "file://include/linux/can.h;endline=43;md5=390a2c9a3c5e3595a069ac1436553ee7"
    
    DEPENDS = "libsocketcan"
    
    SRC_URI = "git://github.com/linux-can/${BPN}.git;protocol=git;branch=master"
    SRCREV = "67a2bdcd336e6becfa5784742e18c88dbeddc973"

    PV = "0.0+gitr${SRCPV}"

    S = "${WORKDIR}/git"
    
    inherit autotools pkgconfig

A recipe describes the ingredients ("take the source code from the mentioned git repository") and build instructions ("bitbake it using autotools and pkgconfig").

With few exceptions, the result of `bitbake` are one or more **packages**. 
`bitbake can-utils` builds three packages: One contining debug info (dbg), one for further software development on the target (dev) and, most importantly, the package containing the CAN utilities themselves.

The bitbake process takes place in a work folder below `$BSPDIR/build/tmp/work`. In the example, that is `$BSPDIR/build/tmp/work/cortexa9hf-neon-poky-linux-gnueabi/can-utils/`. The work folder contains several subfolders. A typical folder structure is:

* git/: the downloaded sources
* temp/: log files of the bitbake stages 
* build/: intermediate files like compiled object files and libraries
* deploy-rpms/: thee packages built
* image/: the files form the packages as deployed on the target (i.e. you will find `/usr/bin/candump` etc. in the root file system of the target if the recipe is included in the image recipe.)

# Package

A **package** is a binary file containing a piece of software plus metadata for a Linux distribution. 
The metadata contains information about the context in which a package may be installed, e.g. names of other
packages on which a package depends. There are different package formats like `.rpm` or `.ipk`. 

Packages are installed on the target using a (package manager)[https://en.wikipedia.org/wiki/Package_manager] like `rpm`, `opkg`, or `smart`.

Packages are either copied to the target and then installed or, better, provided in a network on a [[Package Server]].

# Further Reading
* https://blogs.mentor.com/chrishallinan/blog/2012/04/27/more-on-yocto-terminology-recipes-and-packages/
* http://www.yoctoproject.org/docs/latest/mega-manual/mega-manual.html