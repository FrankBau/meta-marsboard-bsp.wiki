The goal is to enable C projects for host _and_ target build. Although C projects come often with a Makefile, a simple make is not well suited for cross-compilation. There are more evolved technologies available which better care for platform independence, library dependencies and cross-compilation: 

## Using Autotools

The github repo https://github.com/FrankBau/hello-cross-compilation
contains a C project and instructions which can be compiled and linked 

1. on the build host
2. on the target 
3. cross-compiled on the build host for the target

### Rolling a bitbake Recipe for autotools Projects

see https://wiki.yoctoproject.org/wiki/Building_your_own_recipes_from_first_principles#The_bbexample_recipe

### Further Reading
* http://www.gnu.org/software/automake/manual/html_node/Autotools-Introduction.html

## Using CMake

The following article gives a detailed introduction: http://derekmolloy.ie/kernel-gpio-programming-buttons-and-leds/ 

### Rolling a bitbake Recipe for CMake Projects

t.b.d.

### Further Reading
* https://cmake.org/
* http://www.linux-magazin.de/Ausgaben/2007/02/Mal-ausspannen