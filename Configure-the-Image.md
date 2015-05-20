There are several ways to configure your Linux distribution for the MarS Board

# edit or change an existing image recipe 

Take $(BSPDIR)/sources/meta-marsboard-bsp/recipes-images/image-multimedia-full/image-multimedia-full.bb as an example.

When you edit/change an existing image recipe you might not be able to commit your changes because you don't have write access to the repository where the recipe is from. You may fork that layer repo, add your own branch or write your own image recipe in your own layer.

### (my) typical customizations

    EXTRA_IMAGE_FEATURES += " ssh-server-openssh tools-sdk package-management" 
    EXTRA_IMAGE_INSTALL += " i2c-tools htop git packagegroup-fslc-gstreamer1.0-full" 
    IMAGE_ROOTFS_EXTRA_SPACE = "1024000" 

This is the easiest way to add more packages to a specific image. The only drawback is, that you probably don't have write access to the repository where the original recipe is stored. So you may be forcd to create your own "Yocto layer":http://www.openembedded.org/wiki/Layers_FAQ .

# edit conf/local.conf

Changes here will affect **all images** that you build. And, because this file is in the build tree, your changes might get lost easily when you clean the build folder. 

# write a new package recipe and build the package

This is quick because only the package is built, not a whole rootfs. You may install the .rpm packages which are generated during by bitbake or even setup your own package server. 
 
There are "Hello World" examples in the Yocto Reference Manual and on your disk $(BSPDIR)/sources/poky/documentation/ref-manual/examples.
