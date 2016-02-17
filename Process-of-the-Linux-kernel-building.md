# Process of the Linux kernel building
## Introduction

### Preparation before the kernel compilation

here are many things to prepare before the kernel compilation can be started. The main point here is to find and configure the type of compilation, to parse command line arguments that are passed to make, etc... So let's dive into the top Makefile of Linux kernel.
The top Makefile of Linux kernel is responsible for building two major products: vmlinux (the resident kernel image) and the modules (any module files). The Makefile of the Linux kernel starts with the definition of following variables:
`VERSION = 4`

`PATCHLEVEL = 2`

`SUBLEVEL = 0`

`EXTRAVERSION = -rc3`

`NAME = Hurr durr I'ma sheep`

These variables determine the current version of Linux kernel and are used in different places, for example in the forming of the KERNELVERSION variable in the same Makefile:

`KERNELVERSION = $(VERSION)$(if $(PATCHLEVEL),.$(PATCHLEVEL)$(if $(SUBLEVEL),.$(SUBLEVEL)))$(EXTRAVERSION)`

After this we can see a couple of ifeq conditions that check some of the parameters passed to make. The Linux kernel makefiles provides a special make help target that prints all available targets and some of the command line arguments that can be passed to make. For example : make V=1 => verbose build. The first ifeq checks whether the V=n option is passed to make:

`ifeq ("$(origin V)", "command line")`

  `KBUILD_VERBOSE = $(V)`

`endif`

`ifndef KBUILD_VERBOSE`

  `KBUILD_VERBOSE = 0`

`endif`

`ifeq ($(KBUILD_VERBOSE),1)`

  `quiet =`

  `Q =`

`else`

  `quiet=quiet_`

  `Q = @`

`endif`

`export quiet Q KBUILD_VERBOSE`

If this option is passed to make, we set the KBUILD_VERBOSE variable to the value of V option. Otherwise we set the KBUILD_VERBOSE variable to zero. After this we check the value of KBUILD_VERBOSE variable and set values of the quiet and Q variables depending on the value of KBUILD_VERBOSE variable. The @ symbols suppress the output of command. And if it is present before a command the output will be something like this: CC scripts/mod/empty.o instead of Compiling .... scripts/mod/empty.o. In the end we just export all of these variables. The next ifeq statement checks that O=/dir option was passed to the make. This option allows to locate all output files in the given dir:

`ifeq ($(KBUILD_SRC),)`

`ifeq ("$(origin O)", "command line")`
  `KBUILD_OUTPUT := $(O)`
`endif`

`ifneq ($(KBUILD_OUTPUT),)`
`saved-output := $(KBUILD_OUTPUT)`
`KBUILD_OUTPUT := $(shell mkdir -p $(KBUILD_OUTPUT) && cd $(KBUILD_OUTPUT) \`
                                `&& /bin/pwd)`
`$(if $(KBUILD_OUTPUT),, \`
     `$(error failed to create output directory "$(saved-output)"))`

`sub-make: FORCE`
    `$(Q)$(MAKE) -C $(KBUILD_OUTPUT) KBUILD_SRC=$(CURDIR) \`
    `-f $(CURDIR)/Makefile $(filter-out _all sub-make,$(MAKECMDGOALS))`

`skip-makefile := 1`
`endif # ifneq ($(KBUILD_OUTPUT),)`
`endif # ifeq ($(KBUILD_SRC),)`