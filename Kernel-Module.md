A (loadable) kernel module is a file (with extension .ko for "kernel object") containing code that will be executed in Linux **kernel mode**. In many cases a kernel module is a **driver**, i.e. it controls a piece of hardware (a LED, a servo motor,...) and exposes an **API** (applications programmer interface) to other software running in **user mode**.

## Compiling a Kernel Module

The Linux Kernel comes with its own build system [kbuild](https://www.kernel.org/doc/Documentation/kbuild/). 