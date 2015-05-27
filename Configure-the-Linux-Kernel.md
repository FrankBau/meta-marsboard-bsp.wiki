Prerequisites:

* a working [[bitbake]] environment


### using a devshell

Enter 

    bitbake -c devshell virtual/kernel

A new shell will open and put you to the kernel source folder:

    root@FrankBuntuSSD:~/MarSBoard/fido/build/tmp/work-shared/marsboard/kernel-source# 

Now you can use `make` to re-build the kernel as described here

Note, that the **output** is possibly in another folder (like `../kernel-build-artifacts/` ) which must be specified on the make command line. 

Examples:

 