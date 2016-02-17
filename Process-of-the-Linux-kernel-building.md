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

``ifeq ("$(origin V)", "command line")`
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

`export quiet Q KBUILD_VERBOSE``