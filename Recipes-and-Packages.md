# Recipe

A recipe is, in it simplest form, a text file with a syntax understood by the [[bitbake]] command. 

A simple example is `can-utils_git.bb` in folder `$BSPDIR/sources/meta-openembedded/meta-oe/recipes-extended/socketcan`:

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


## Further Reading
* https://blogs.mentor.com/chrishallinan/blog/2012/04/27/more-on-yocto-terminology-recipes-and-packages/