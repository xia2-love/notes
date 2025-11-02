
*RAM（随机存取存储器）*、*DMA（直接内存访问）*和 *MMU（内存管理单元）*是计算机系统中与内存操作密切相关的核心组件，它们通过硬件机制和软件协调实现高效、安全的内存访问。三者的协作机制可以从地址管理、数据传输和系统效率三个维度理解：
核心功能:
RAM：*系统的主内存*，用于临时存储运行中的程序代码、数据和中间结果，是 CPU、外设（通过 DMA）直接访问的 “数据仓库”。
MMU：位于 CPU 与 RAM 之间的硬件单元，核心功能是虚拟地址→物理地址转换，同时负责内存保护（权限控制）、缓存管理和虚拟内存（页表管理）。
DMA：允许外设（如硬盘、网卡、显卡）不经过 CPU，直接与 RAM 交换数据的硬件机制，核心作用是解放 CPU，避免 CPU 陷入大量数据搬运工作。

'''plantuml
* /usr/src/linux-4.10.15/init/main.c
 * asmlinkage __visible void __init start_kernel(void)
   * mm_init();
     * /usr/src/linux-4.10.15/init/main.c
       * static void __init mm_init(void)
         * page_ext_init_flatmem();
	     * mem_init();
           * /usr/src/linux-4.10.15/arch/arm64/mm/init.c
             * void __init mem_init(void)
               * mem_init_print_info(NULL);
               * pr_notice("Virtual kernel memory layout:\n")
	     * kmem_cache_init();
         * /usr/src/linux-4.10.15/mm/slub.c
           * void __init kmem_cache_init(void)
             * pr_info("SLUB: HWalign=%d, Order=%d-%d, MinObjects=%d, CPUs=%d, Nodes=%d\n")
	     * percpu_init_late();
	     * pgtable_init();
	     * vmalloc_init();
         * /usr/src/linux-4.10.15/mm/vmalloc.c
           * void __init vmalloc_init(void) // important
	     * ioremap_huge_init();
'''

'''log-line-18
Memory: 995476K/1048576K available (8700K kernel code, 946K rwdata, 5632K rodata, 1024K init, 390K bss, 36716K reserved, 16384K cma-reserved)
'''

'''log-line-19
[    0.000000] Virtual kernel memory layout:
[    0.000000]     modules : 0xffff000000000000 - 0xffff000008000000   (   128 MB)
[    0.000000]     vmalloc : 0xffff000008000000 - 0xffff7dffbfff0000   (129022 GB)
[    0.000000]       .text : 0xffff000008080000 - 0xffff000008900000   (  8704 KB)
[    0.000000]     .rodata : 0xffff000008900000 - 0xffff000008e90000   (  5696 KB)
[    0.000000]       .init : 0xffff000008e90000 - 0xffff000008f90000   (  1024 KB)
[    0.000000]       .data : 0xffff000008f90000 - 0xffff00000907ca00   (   947 KB)
[    0.000000]        .bss : 0xffff00000907ca00 - 0xffff0000090de3bc   (   391 KB)
[    0.000000]     fixed   : 0xffff7dfffe7fd000 - 0xffff7dfffec00000   (  4108 KB)
[    0.000000]     PCI I/O : 0xffff7dfffee00000 - 0xffff7dffffe00000   (    16 MB)
[    0.000000]     vmemmap : 0xffff7e0000000000 - 0xffff800000000000   (  2048 GB maximum)
[    0.000000]               0xffff7e0000000000 - 0xffff7e0001000000   (    16 MB actual)
[    0.000000]     memory  : 0xffff800000000000 - 0xffff800040000000   (  1024 MB)
'''

'''log-line-22
    [0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
'''

