# Rebuilding a single kernel module

`apt-get install linux-headers-`uname-r` linux-source-$YourKernelsVersion`
 `cd /usr/src`
 `tar xjf linux-source-$Version.tar.bz2 `

kernels Makefile has a target M=$DIR you can use to build single modules. However, running this in /usr/src/linux-source-$Version fails, at least on my box, since I had not used it to actually build a kernel. Header files of a complete Build are missing, I understand. For this reason, we use linux-headers-`uname -r`-directory. However, this directory does not contain everything we need, most of the header files reside in linux-headers-$Version-common dir. I simply copied its contents into linux-headers-`uname -r`. There are propably more elegant ways...

`cd linux-headers-`uname -r``
 `cp -rf ../linux-headers-$Version-common/* . `