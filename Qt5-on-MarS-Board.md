In a bitbake shell, enter the command `bitbake image-multimedia-full-with-qt`.

This includes Qt5 in the image together with some examples like [cinemeticexperience](http://quitcoding.com/?page=work), see recipe.

# Cross Compilation of Qt5 Apps

It is possible to cross-compile Qt5 Apps on the Linux Build Host from the QtCreator, a comfortable IDE:

## Build the SDK

The Software Development Kit (SDK) is targeted to users which simply want to develop apps without using yocto.
In a bitbake shell, enter the command `bitbake meta-toolchain-qt5`. 
The result is an about 800 MB large .sh file in build-open/tmp-glibc/deploy/sdk. This file can be shipped to interested 3rd parties or used on the build host itself. 

## Install the SDK

    sudo sh tmp-glibc/deploy/sdk/angstrom-glibc-x86_64-cortexa9hf-vfp-neon-v2014.12-toolchain.sh
    You are about to install the SDK to "/usr/local/oecore-x86_64". Proceed[Y/n]?Y
    Extracting SDK...done
    Setting it up...done
    SDK has been successfully set up and is ready to be used.
