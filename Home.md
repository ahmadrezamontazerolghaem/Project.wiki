## Welcome to the Asterisk-with-new-Kernel wiki!
### Module in this Asterisk:

Each module should have a specific structure and its functions should be defined in a standard manner.
Each module should have a structure of module_exports type which consists of module name, module version that should be consistent with software core version, some flags which are required for using any types of functions and parameters.

•	cmd_export_t: a pointer structure pointing to a cmd function in the module capable of being called in routing block.

•	param_export_t: a pointer structure pointing to a parameter defined in the module that can be adjusted using modparam command in the configuration file.

•	proc_export_t: sometimes a worker process it is required for some special managements of SIP traffic. The specifications of such a process are defined in this structure and its function context is defined in the module code.

There exist some types of structures in module_exports structure:

•	init_function and destroy_function: These two functions must be defined in the module certainly. The init function is called upon loading the module. In this function there is capability of allocating shared memory to variables, assigning lock to prevent from simultaneously accessing to a single variable and also calling register_timer function which provides running some specified functions periodically in specific intervals. The destroy function is called when unloading a module.

•	child_init_function: This function is called upon forking a worker process.

•	cmd_function: this type of functions is used for exporting to configuration file and being called in routing block section.

•	fixup_function: This function is used to pre-compile parameters in startup phase.

•	free_fixup_function: This function is used for freeing up the structures related to processes after compilation.

•	Response_function: This function consists of other functions, structures and data types such as register_timer which is used in the module code.

![](https://freeswitch.org/confluence/download/attachments/6587388/fs_default_config.jpg?version=1&modificationDate=1418407552160&api=v2)
The overall structure of a configuration file in Asterisk

### Compile this Linux kernel:

Compiling kernel needs to understand few things and then just type couple of commands. This step by step howto covers compiling Linux kernel version 2.6.xx under Debian GNU Linux. However, instructions remains the same for any other distribution except for apt-get command.

Step # 1 Get Latest Linux kernel code:

Visit http://kernel.org/ and download the latest source code. File name would be linux-x.y.z.tar.bz2, where x.y.z is actual version number. For example file inux-2.6.25.tar.bz2 represents 2.6.25 kernel version. Use wget command to download kernel source code:

`$ cd /tmp`
`$ wget http://www.kernel.org/pub/linux/kernel/v2.6/linux-x.y.z.tar.bz2`

Step # 2 Extract tar (.tar.bz3) file:

Type the following command:
`# tar -xjvf linux-2.6.25.tar.bz2 -C /usr/src`
` # cd /usr/src`

Step # 3 Configure kernel:

Before you configure kernel make sure you have development tools (gcc compilers and related tools) are installed on your system. If gcc compiler and tools are not installed then use apt-get command under Debian Linux to install development tools.
`# apt-get install gcc `
Now you can start kernel configuration by typing any one of the command:
    $ make menuconfig - Text based color menus, radiolists & dialogs. This option also useful on remote server if you wanna compile kernel remotely.
    $ make xconfig - X windows (Qt) based configuration tool, works best under KDE desktop
    $ make gconfig - X windows (Gtk) based configuration tool, works best under Gnome Dekstop.

For example make menuconfig command launches following screen:

`$ make menuconfig`

You have to select different options as per your need. Each configuration option has HELP button associated with it so select help button to get help.

Step # 4 Compile kernel:

Start compiling to create a compressed kernel image, enter:

`$ make`
 Start compiling to kernel modules:
`$ make modules `
Install kernel modules (become a root user, use su command):
`$ su -`
` # make modules_install`

Step # 5 Install kernel:

So far we have compiled kernel and installed kernel modules. It is time to install kernel itself.
`# make install `
It will install three files into /boot directory as well as modification to your kernel grub configuration file:
    System.map-2.6.25
    config-2.6.25
    vmlinuz-2.6.25

Step # 6: Create an initrd image:

Type the following command at a shell prompt:
`# cd /boot`
` # mkinitrd -o initrd.img-2.6.25 2.6.25`

initrd images contains device driver which needed to load rest of the operating system later on. Not all computer requires initrd, but it is safe to create one.

Step # 7 Modify Grub configuration file - /boot/grub/menu.lst:

Open file using vi:
`# vi /boot/grub/menu.lst`
`title           Debian GNU/Linux, kernel 2.6.25 Default
root            (hd0,0)
kernel          /boot/vmlinuz root=/dev/hdb1 ro
initrd          /boot/initrd.img-2.6.25
savedefault
boot`

Remember to setup correct root=/dev/hdXX device. Save and close the file. If you think editing and writing all lines by hand is too much for you, try out update-grub command to update the lines for each kernel in /boot/grub/menu.lst file. Just type the command:

`# update-grub`

Step # 8 : Reboot computer and boot into your new kernel:

Just issue reboot command:

`# reboot`

![](https://upload.wikimedia.org/wikipedia/commons/thumb/4/42/Opensource.svg/2000px-Opensource.svg.png)