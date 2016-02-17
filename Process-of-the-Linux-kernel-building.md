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
