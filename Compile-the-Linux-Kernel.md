# Compile the Linux Kernel

![](http://pad3.whstatic.com/images/thumb/4/46/Compile-the-Linux-Kernel-Step-1.jpg/aid319013-900px-Compile-the-Linux-Kernel-Step-1.jpg)

1

Download the latest version of the Linux kernel from http://www.kernel.org. 

![](http://pad2.whstatic.com/images/thumb/c/cb/Compile-the-Linux-Kernel-Step-2.jpg/aid319013-900px-Compile-the-Linux-Kernel-Step-2.jpg)

2

Be sure to download the full source by clicking on the "F" where it says "The latest stable version is..." otherwise you'll just download the patch, which is used when your current kernel is a patch number lower. An example of this would be 3.4.4.1>>3.4.4.2 


![](http://pad1.whstatic.com/images/thumb/e/e7/Compile-the-Linux-Kernel-Step-3.jpg/aid319013-900px-Compile-the-Linux-Kernel-Step-3.jpg)



3

Make sure you have downloaded the complete source code, and not a patch or change log. 

![](http://pad2.whstatic.com/images/c/ce/Compile-the-Linux-Kernel-Step-4.jpg)


4

Once downloaded, open a terminal. 


![](http://pad1.whstatic.com/images/5/5d/Compile-the-Linux-Kernel-Step-5.jpg)


5

Now we need to extract the kernel. Use these commands. •tar xjvf kernel (Here -j option is for bz2 compression)



![](http://pad2.whstatic.com/images/7/75/Compile-the-Linux-Kernel-Step-6.jpg)


6

Once extracted, move into the directory (in the terminal) that was created. 


![](http://pad3.whstatic.com/images/9/99/Compile-the-Linux-Kernel-Step-7.jpg)


7

Configure the kernel. There are 4 common ways to do this. •Make old configuration -- asks you questions on what the kernel should support one by one, very time consuming.
•Make menuconfig -- creates a menu where you can browse options on what the kernel supports. Requires curses library, but that is likely already on your computer.
•Make qconfig/xconfig/gconfig -- same as menuconfig, except that now the configuration menu is graphics based."qconfig" Requires the QT library.
•Use configuration of current kernel. Run this from your kernel source folder "cp /boot/config-`uname -r` .config". This saves a lot of time, but you may want to change version number of the to be compiled kernel to avoid replacing your current kernel. "General setup" --> "Local version - append to kernel release". Example if the kernel version number is 3.13.0, you can example write there 3.13.0.RC1.



![](http://pad3.whstatic.com/images/2/2b/Compile-the-Linux-Kernel-Step-8.jpg)


8

Once the configuration window is opened, you will see that a specific type of configuration is already selected like support for essential drivers like Broadcom wireless support/EXT4 filesystem etc. Further, you may customize the options like adding support for your specific type of device/controller/driver like you may add support for NTFS file system from "Filesystem >> DOS/FAT/NT/ >> select NTFS file system support, thereby taking full advantage of custom kernel.


![](http://pad2.whstatic.com/images/d/df/Compile-the-Linux-Kernel-Step-9.jpg)


9

NOTE: While configuring the kernel, you will see a section known as kernel hacking(by hacking we mean exploring into it), where different types of options are given for hacking into kernel and learning it. If you want to use it then you may add further options, otherwise you may disable the option "kernel debugging", as it makes the kernel a lot heavier and and may be improper to use in the production environment. 


![](http://pad1.whstatic.com/images/f/f1/Compile-the-Linux-Kernel-Step-10.jpg)


10

Once configured, it is time to compile and install the kernel. You can run needed commands in one line by separating them with double ampersands (&&) as written below. This may take a long time. •make && make modules_install && make install
•You may want to use -j option with make. This allows to fork additional processes for compiling kernel, syntax would be "make -j 3". 3 here represents the number of processes to be created.



![](http://pad2.whstatic.com/images/3/3a/Compile-the-Linux-Kernel-Step-11.jpg)


11

So the kernel is installed, but you need to make it bootable. 


![](http://pad2.whstatic.com/images/f/f9/Compile-the-Linux-Kernel-Step-12.jpg)


12

Go to boot. 


![](http://pad2.whstatic.com/images/e/e1/Compile-the-Linux-Kernel-Step-13.jpg)


13

Run this command "mkinitrd -o initrd.img-<kernelversion> <kernelversion>" (For Redhat based distros, you need not create initrd, as it is created by default) remembering to replace <kernelverison> with the version number of the kernel you build. 


![](http://pad3.whstatic.com/images/6/6a/Compile-the-Linux-Kernel-Step-14.jpg)


14

Point the boot loader at the new kernel so it can be started. Use the tool that came with your distro to configure your bootloader. Add a new entry for the new kernel. 


![](http://pad3.whstatic.com/images/e/eb/Compile-the-Linux-Kernel-Step-15.jpg)


15

Reboot

