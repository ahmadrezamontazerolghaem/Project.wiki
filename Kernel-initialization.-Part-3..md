# Kernel initialization. Part 3.

## Last preparations before the kernel entry point

This is the third part of the Linux kernel initialization process series. In the previous part we saw early interrupt and exception handling and will continue to dive into the linux kernel initialization process in the current part. Our next point is 'kernel entry point' -  start_kernel  function from the init/main.c source code file. Yes, technically it is not kernel's entry point but the start of the generic kernel code which does not depend on certain architecture. But before we call the  start_kernel  function, we must do some preparations. So let's continue.

### boot_params again

In the previous part we stopped at setting Interrupt Descriptor Table and loading it in the  IDTR  register. At the next step after this we can see a call of the  copy_bootdata  function:

`copy_bootdata(__va(real_mode_data));`

This function takes one argument - virtual address of the  real_mode_data . Remember that we passed the address of the  boot_params  structure from arch/x86/include/uapi/asm/bootparam.h to the  x86_64_start_kernel  function as first argument in arch/x86/kernel/head_64.S:

`  /* rsi is pointer to real mode structure with interesting info.`
       `pass it to C */`
    `movq    %rsi, %rdi`

Now let's look at  __va  macro. This macro defined in init/main.c:

`#define __va(x)                 ((void *)((unsigned long)(x)+PAGE_OFFSET))`


where  PAGE_OFFSET  is  __PAGE_OFFSET  which is  0xffff880000000000  and the base virtual address of the direct mapping of all physical memory. So we're getting virtual address of the  boot_params  structure and pass it to the  copy_bootdata  function, where we copy  real_mod_data  to the  boot_params  which is declared in the arch/x86/kernel/setup.h

`extern struct boot_params boot_params;`


Let's look at the  copy_boot_data  implementation:

`static void __init copy_bootdata(char *real_mode_data)`
`{`
    `char * command_line;`
    `unsigned long cmd_line_ptr;`

    `memcpy(&boot_params, real_mode_data, sizeof boot_params);`
    `sanitize_boot_params(&boot_params);`
    `cmd_line_ptr = get_cmd_line_ptr();`
    `if (cmd_line_ptr) {`
        `command_line = __va(cmd_line_ptr);`
        `memcpy(boot_command_line, command_line, COMMAND_LINE_SIZE);`
    `}`

First of all, note that this function is declared with  __init  prefix. It means that this function will be used only during the initialization and used memory will be freed.

We can see declaration of two variables for the kernel command line and copying  real_mode_data  to the  boot_params  with the  memcpy  function. The next call of the  sanitize_boot_params  function which fills some fields of the  boot_params  structure like  ext_ramdisk_image  and etc... if bootloaders which fail to initialize unknown fields in  boot_params  to zero. After this we're getting address of the command line with the call of the  get_cmd_line_ptr  function:

`unsigned long cmd_line_ptr = boot_params.hdr.cmd_line_ptr;`
`cmd_line_ptr |= (u64)boot_params.ext_cmd_line_ptr << 32;`
`return cmd_line_ptr;`

which gets the 64-bit address of the command line from the kernel boot header and returns it. In the last step we check  cmd_line_ptr , getting its virtual address and copy it to the  boot_command_line  which is just an array of bytes:

`extern char __initdata boot_command_line[];`


After this we will have copied kernel command line and  boot_params  structure. In the next step we can see call of the  load_ucode_bsp  function which loads processor microcode, but we will not see it here.

After microcode was loaded we can see the check of the  console_loglevel  and the  early_printk  function which prints  Kernel Alive  string. But you'll never see this output because  early_printk  is not initilized yet. It is a minor bug in the kernel and i sent the patch - commit and you will see it in the mainline soon. So you can skip this code.

### Move on init pages

In the next step, as we have copied  boot_params  structure, we need to move from the early page tables to the page tables for initialization process. We already set early page tables for switchover, you can read about it in the previous part and dropped all it in the  reset_early_page_tables  function (you can read about it in the previous part too) and kept only kernel high mapping. After this we call:

`    clear_page(init_level4_pgt);`


function and pass  init_level4_pgt  which also defined in the arch/x86/kernel/head_64.S and looks:

`NEXT_PAGE(init_level4_pgt)`
    `.quad   level3_ident_pgt - __START_KERNEL_map + _KERNPG_TABLE`
    `.org    init_level4_pgt + L4_PAGE_OFFSET*8, 0`
    `.quad   level3_ident_pgt - __START_KERNEL_map + _KERNPG_TABLE`
    `.org    init_level4_pgt + L4_START_KERNEL*8, 0`
    `.quad   level3_kernel_pgt - __START_KERNEL_map + _PAGE_TABLE`

which maps first 2 gigabytes and 512 megabytes for the kernel code, data and bss.  clear_page  function defined in the arch/x86/lib/clear_page_64.S let's look on this function:

_`_ENTRY(clear_page)_`_
    _`_CFI_STARTPROC_`_
    _`_xorl %eax,%eax_`_
    _`_movl 096/64,%ecx_`_
    _`_.p2align 4_`_
    _`_.Lloop:_`_
    _`_decl    %ecx_`_
_`_#define PUT(x) movq %rax,x*8(%rdi)_`_
    _`_movq %rax,(%rdi)_`_
    _`_PUT(1)_`_
    _`_PUT(2)_`_
    _`_PUT(3)_`_
    _`_PUT(4)_`_
    _`_PUT(5)_`_
    _`_PUT(6)_`_
    _`_PUT(7)_`_
    _`_leaq 64(%rdi),%rdi_`_
    _`_jnz    .Lloop_`_
    _`_nop_`_
    _`_ret_`_
    _`_CFI_ENDPROC_`_
    _`_.Lclear_page_end:_`_
    _`_ENDPROC(clear_page)_`_