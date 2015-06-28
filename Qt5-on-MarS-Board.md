In a bitbake shell, enter the command 

    bitbake image-multimedia-full-with-qt

This includes Qt5 in the image together with some examples like [cinemeticexperience](http://quitcoding.com/?page=work), see recipe.

# Cross Compilation of Qt5 Apps

It is possible to cross-compile Qt5 Apps on the Linux Build Host from the QtCreator, a comfortable IDE:

## Build the SDK

The Software Development Kit (SDK) is targeted to users which simply want to develop apps without using yocto.
In a bitbake shell, enter the command 

    bitbake meta-toolchain-qt5

The result is an about 800 MB large .sh file in `build-open/tmp-glibc/deploy/sdk`. 
This file can be shipped to interested 3rd parties or used on the build host itself. 

## Install the SDK

    sudo sh tmp-glibc/deploy/sdk/angstrom-glibc-x86_64-cortexa9hf-vfp-neon-v2014.12-toolchain.sh
    You are about to install the SDK to "/usr/local/oecore-x86_64". Proceed[Y/n]?Y
    Extracting SDK...done
    Setting it up...done
    SDK has been successfully set up and is ready to be used.

## Install and Setup QtCreator

For testing, we installed Qt Creator 3.0.1 Based on Qt 5.2.1 (GCC 4.8.2, 64 bit) Built on Apr 9 2014 at 09:12:59 which is available on the download page https://www.qt.io/download/.

A Ubuntu 14.4.10 64-bit host was used for installation. It needed two fixes:
### Python Path 
needed fixing:

    export PYTHONPATH='/usr/lib/python3.4/:/usr/lib/python3.4/plat-x86_64-linux-gnu/'

### gdb-multiarch Debugger 
had to be installed because the host is 64-bit but the target 32-bit: 

    sudo apt-get install gdb-multiarch

