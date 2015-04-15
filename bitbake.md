During execution, bitbake displays progress like:

<pre>
NOTE: Preparing RunQueue
NOTE: Executing SetScene Tasks
NOTE: Executing RunQueue Tasks
Currently 8 running tasks (655 of 1886):
0: gcc-cross-initial-arm-4.9.2-r0 do_compile (pid 6221)
1: linux-boundary-3.10.53-r0 do_fetch (pid 20242)
2: u-boot-mkimage-native-v2015.01+gitAUTOINC+92fa7f53f1-r0 do_fetch (pid 23785)
3: cross-localedef-native-2.21-r0 do_populate_sysroot (pid 2484)
4: lzo-native-2.09-r0 do_configure (pid 4561)
5: binutils-native-2.24-r0 do_compile (pid 8101)
6: kmod-native-19+gitAUTOINC+fd56638aed-r0 do_configure (pid 20808)
7: intltool-native-0.50.2-r0 do_configure (pid 21330)
</pre>

Each recipe consists of a number of tasks. For a simple application this could be:

| do_fetch | download source code from an online repository (git, svn, tgz, ...) |
| do_unpack | unpack that code to its local folder | 
| do_patch | apply specific patches |
| do_populate_lic | handle license file |
| do_configure | configure source code for build environment and target (like "configure") |
| do_compile | do cross-compilation (like "make") |
| do_install | install build artefacts (like "make install") |
| do_package | 
| do_packagedata | 
| do_package_write_rpm | 
| do_populate_sysroot |

_Recipes_ (.bb) already exist for many applications, drivers, etc..
Most common build technologies (make, cmake, autotools, configure,...) are already 
supported and can be reused by inheriting from recipe classes (*.bbclass).

Recipes are organized in _layers_. Different layers are usually maintained by different people /organizations.

While bitbake is running, it's a great time to check the `../source` folder for layers and recipes.

# Bitbake Tips

| show available tasks for a recipe | bitbake -c listtasks |
| show dependencies graphically | bitbake -g -u depexp |
| find certain recipes | bitbake-layers show-recipes "*-image-*" |
| show layers | bitbake-layers show-layers |
| show recipe dependencies | bitbake-layers show-cross-depends | 
| show overlayed recipes | bitbake-layers show-overlayed |
| show appended recipes | bitbake-layers show-appends |

# Further reading

* Introduction to the Yocto Project https://www.yoctoproject.org/sites/default/files/elc-e_2013_devday_introyocto_0.pdf
* (iMX6) Yocto Training https://community.freescale.com/docs/DOC-94849
* http://aosabook.org/en/yocto.html
* http://www.yoctoproject.org/docs/1.6.1/mega-manual/mega-manual.html
* http://www.yoctoproject.org/docs/1.6/bitbake-user-manual/bitbake-user-manual.html
* http://www.yoctoproject.org/docs/1.6.1/kernel-dev/kernel-dev.html
* http://www.openembedded.org/wiki/
* http://elinux.org/Bitbake_Cheat_Sheet
* http://www.crashcourse.ca/wiki/index.php/BitBake_Tutorial
* http://hambedded.org/blog/2012/11/24/from-bitbake-hello-world-to-an-image/