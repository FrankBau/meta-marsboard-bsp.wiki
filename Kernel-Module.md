A loadable kernel module (LKM) is a file (with extension .ko for "kernel object") containing code that will be executed in Linux **kernel mode**. In many cases a kernel module is a **driver**, i.e. it controls a piece of hardware (a LED, a servo motor,...) and exposes an **API** (applications programmer interface) to other software running in **user mode**.

A **loadable** kernel module is not integrated in the kernel, but can be loaded and unloaded during runtime. 
This greatly simplifies the development process.

## Compiling a Kernel Module

The Linux Kernel comes with its own build system [kbuild](https://www.kernel.org/doc/Documentation/kbuild/). 
For starting, you don't need to know much about it, because many build tasks are wrapped by **make** targets. 
So you should never invoke the compiler directly.

The compilation process needs access to kernel header files and linker information for linking. 
Compilation can be done either on the target (where the module will be installed and run) or on a separate build host.

Using a build host has many advantages:
* a build host has usually larger disk space, more memory, and more CPU power
* a running kernel module may easily crash the whole system which hinders the build process 

There is already plenty of documentation about building kernel modules. 
So we will focus on cross-compilation of kernel modules in Yocto Project here:

### Compiling a Kernel Module under [[Yocto Project]]

Prerequisites: 
* [[Setting up the Build Environment]] 
* [[Build a Linux image]] for compilation of the kernel module
* [[Prepare SD card]] and [[Exchanging files with MarS Board]] for testing the module on the target

