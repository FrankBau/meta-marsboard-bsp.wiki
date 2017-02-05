A loadable kernel module (LKM) is a file (with extension .ko for "kernel object") containing code that will be executed in Linux **kernel mode**. In many cases a kernel module is a **driver**, i.e. it controls a piece of hardware (a LED, a servo motor,...) and exposes an **API** (applications programmer interface) to other software running in **user mode**.

A **loadable** kernel module is not integrated in the kernel, but can be loaded and unloaded during runtime. 
This greatly simplifies the development process.

## Compiling a Kernel Module (under [[Yocto]])

The Linux Kernel comes with its own build system [kbuild](https://www.kernel.org/doc/Documentation/kbuild/). 
For starting, you don't need to know much about it, because many build tasks are wrapped by **make** targets. 
So you never should invoke the compiler directly.
