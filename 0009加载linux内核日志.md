[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 4.10.15 (root@raspberrypi) (gcc version 12.2.0 (Debian 12.2.0-14) ) #2 SMP PREEMPT Sat Jul 26 18:04:38 CST 2025
[    0.000000] Boot CPU: AArch64 Processor [411fd070]
[    0.000000] efi: Getting EFI parameters from FDT:
[    0.000000] efi: UEFI not found.
[    0.000000] cma: Reserved 16 MiB at 0x000000007f000000
[    0.000000] On node 0 totalpages: 262144
[    0.000000]   DMA zone: 4096 pages used for memmap
[    0.000000]   DMA zone: 0 pages reserved
[    0.000000]   DMA zone: 262144 pages, LIFO batch:31
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: PSCIv1.1 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: Trusted OS migration not required
[    0.000000] percpu: Embedded 21 pages/cpu @ffff80003efbe000 s48152 r8192 d29672 u86016
[    0.000000] pcpu-alloc: s48152 r8192 d29672 u86016 alloc=21*4096
[    0.000000] pcpu-alloc: [0] 0 [0] 1 
[    0.000000] Detected PIPT I-cache on CPU0
[    0.000000] CPU features: enabling workaround for ARM erratum 832075
[    0.000000] CPU features: enabling workaround for ARM erratum 834220
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 258048
[    0.000000] Kernel command line: console=ttyAMA0 earlyprintk loglevel=8 nokaslr
[    0.000000] PID hash table entries: 4096 (order: 3, 32768 bytes)
[    0.000000] Dentry cache hash table entries: 131072 (order: 8, 1048576 bytes)
[    0.000000] Inode-cache hash table entries: 65536 (order: 7, 524288 bytes)
[    0.000000] Memory: 995476K/1048576K available (8700K kernel code, 946K rwdata, 5632K rodata, 1024K init, 390K bss, 36716K reserved, 16384K cma-reserved)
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
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
[    0.000000] Preemptible hierarchical RCU implementation.
[    0.000000]  Build-time adjustment of leaf fanout to 64.
[    0.000000]  RCU restricting CPUs from NR_CPUS=64 to nr_cpu_ids=2.
[    0.000000] RCU: Adjusting geometry for rcu_fanout_leaf=64, nr_cpu_ids=2
[    0.000000] NR_IRQS:64 nr_irqs:64 0
[    0.000000] GICv2m: range[mem 0x08020000-0x08020fff], SPI[80:143]
[    0.000000] arm_arch_timer: Architected cp15 timer(s) running at 62.50MHz (virt).
[    0.000000] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x1cd42e208c, max_idle_ns: 881590405314 ns
[    0.000202] sched_clock: 56 bits at 62MHz, resolution 16ns, wraps every 4398046511096ns
[    0.007214] Console: colour dummy device 80x25
[    0.008094] Calibrating delay loop (skipped), value calculated using timer frequency.. 125.00 BogoMIPS (lpj=250000)
[    0.008281] pid_max: default: 32768 minimum: 301
[    0.009581] Security Framework initialized
[    0.010255] Mount-cache hash table entries: 2048 (order: 2, 16384 bytes)
[    0.010309] Mountpoint-cache hash table entries: 2048 (order: 2, 16384 bytes)
[    0.040249] /cpus/cpu-map: empty cluster
[    0.053776] ASID allocator initialised with 65536 entries
[    0.078868] EFI services will not be available.
[    0.093693] smp: Bringing up secondary CPUs ...
[    0.130059] Detected PIPT I-cache on CPU1
[    0.130861] CPU1: Booted secondary processor [411fd070]
[    0.132952] smp: Brought up 1 node, 2 CPUs
[    0.133025] SMP: Total of 2 processors activated.
[    0.133122] CPU features: detected feature: 32-bit EL0 Support
[    0.134396] CPU: All CPU(s) started at EL1
[    0.135338] alternatives: patching kernel code
[    0.151014] devtmpfs: initialized
[    0.161393] DMI not present or invalid.
[    0.162911] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[    0.163065] futex hash table entries: 512 (order: 4, 65536 bytes)
[    0.167131] pinctrl core: initialized pinctrl subsystem
[    0.192752] NET: Registered protocol family 16
[    0.213325] cpuidle: using governor menu
[    0.213999] vdso: 2 pages (1 code @ ffff000008907000, 1 data @ ffff000008f95000)
[    0.214267] hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
[    0.220703] DMA: preallocated 256 KiB pool for atomic allocations
[    0.222993] Serial: AMBA PL011 UART driver
[    0.252812] 9000000.pl011: ttyAMA0 at MMIO 0x9000000 (irq = 39, base_baud = 0) is a PL011 rev1
[    0.280418] console [ttyAMA0] enabled
[    0.343770] HugeTLB registered 2 MB page size, pre-allocated 0 pages
[    0.354835] ACPI: Interpreter disabled.
[    0.359484] vgaarb: loaded
[    0.361242] SCSI subsystem initialized
[    0.366674] libata version 3.00 loaded.
[    0.368646] usbcore: registered new interface driver usbfs
[    0.369453] usbcore: registered new interface driver hub
[    0.370523] usbcore: registered new device driver usb
[    0.372733] pps_core: LinuxPPS API ver. 1 registered
[    0.373073] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.373767] PTP clock support registered
[    0.376125] dmi: Firmware registration failed.
[    0.377740] Advanced Linux Sound Architecture Driver Initialized.
[    0.387179] clocksource: Switched to clocksource arch_sys_counter
[    0.389412] VFS: Disk quotas dquot_6.6.0
[    0.389866] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    0.394150] pnp: PnP ACPI: disabled
[    0.441430] NET: Registered protocol family 2
[    0.451840] TCP established hash table entries: 8192 (order: 4, 65536 bytes)
[    0.452501] TCP bind hash table entries: 8192 (order: 5, 131072 bytes)
[    0.453114] TCP: Hash tables configured (established 8192 bind 8192)
[    0.454616] UDP hash table entries: 512 (order: 2, 16384 bytes)
[    0.455681] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
[    0.458212] NET: Registered protocol family 1
[    0.464609] RPC: Registered named UNIX socket transport module.
[    0.464994] RPC: Registered udp transport module.
[    0.465260] RPC: Registered tcp transport module.
[    0.465499] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.465928] PCI: CLS 0 bytes, default 128
[    0.471916] Unpacking initramfs...
[    0.484807] Freeing initrd memory: 684K
[    0.488866] hw perfevents: enabled with armv8_pmuv3 PMU driver, 7 counters available
[    0.489712] kvm [1]: HYP mode not available
[    0.505531] audit: initializing netlink subsys (disabled)
[    0.508218] audit: type=2000 audit(0.460:1): initialized
[    0.510783] workingset: timestamp_bits=46 max_order=18 bucket_order=0
[    0.541356] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.546439] NFS: Registering the id_resolver key type
[    0.548177] Key type id_resolver registered
[    0.548540] Key type id_legacy registered
[    0.549036] nfs4filelayout_init: NFSv4 File Layout Driver Registering...
[    0.550644] 9p: Installing v9fs 9p2000 file system support
[    0.568226] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 247)
[    0.568867] io scheduler noop registered
[    0.570235] io scheduler cfq registered (default)
[    0.598475] pl061_gpio 9030000.pl061: PL061 GPIO chip @0x0000000009030000 registered
[    0.607380] OF: PCI: host bridge /pcie@10000000 ranges:
[    0.608228] OF: PCI:    IO 0x3eff0000..0x3effffff -> 0x00000000
[    0.609083] OF: PCI:   MEM 0x10000000..0x3efeffff -> 0x10000000
[    0.609444] OF: PCI:   MEM 0x8000000000..0xffffffffff -> 0x8000000000
[    0.610718] pci-host-generic 4010000000.pcie: ECAM at [mem 0x4010000000-0x401fffffff] for [bus 00-ff]
[    0.613616] pci-host-generic 4010000000.pcie: PCI host bridge to bus 0000:00
[    0.614304] pci_bus 0000:00: root bus resource [bus 00-ff]
[    0.614710] pci_bus 0000:00: root bus resource [io  0x0000-0xffff]
[    0.615008] pci_bus 0000:00: root bus resource [mem 0x10000000-0x3efeffff]
[    0.615362] pci_bus 0000:00: root bus resource [mem 0x8000000000-0xffffffffff]
[    0.617021] pci 0000:00:00.0: [1b36:0008] type 00 class 0x060000
[    0.622201] pci 0000:00:01.0: [1af4:1000] type 00 class 0x020000
[    0.622919] pci 0000:00:01.0: reg 0x10: [io  0x0000-0x001f]
[    0.623558] pci 0000:00:01.0: reg 0x14: [mem 0x00000000-0x00000fff]
[    0.624040] pci 0000:00:01.0: reg 0x20: [mem 0x00000000-0x00003fff 64bit pref]
[    0.624402] pci 0000:00:01.0: reg 0x30: [mem 0x00000000-0x0003ffff pref]
[    0.628850] pci 0000:00:01.0: BAR 6: assigned [mem 0x10000000-0x1003ffff pref]
[    0.629678] pci 0000:00:01.0: BAR 4: assigned [mem 0x8000000000-0x8000003fff 64bit pref]
[    0.630260] pci 0000:00:01.0: BAR 1: assigned [mem 0x10040000-0x10040fff]
[    0.630632] pci 0000:00:01.0: BAR 0: assigned [io  0x1000-0x101f]
[    0.670301] virtio-pci 0000:00:01.0: enabling device (0000 -> 0003)
[    0.676467] xenfs: not registering filesystem on non-xen platform
[    0.701450] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
[    0.710204] SuperH (H)SCI(F) driver initialized
[    0.712687] msm_serial: driver initialized
[    0.717171] cacheinfo: Unable to detect cache hierarchy for CPU 0
[    0.744047] loop: module loaded
[    0.749314] hisi_sas: driver version v1.6
[    0.765994] libphy: Fixed MDIO Bus: probed
[    0.767643] tun: Universal TUN/TAP device driver, 1.6
[    0.768031] tun: (C) 1999-2004 Max Krasnyansky <maxk@qualcomm.com>
[    0.789013] e1000e: Intel(R) PRO/1000 Network Driver - 3.2.6-k
[    0.789472] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[    0.790143] igb: Intel(R) Gigabit Ethernet Network Driver - version 5.4.0-k
[    0.790602] igb: Copyright (c) 2007-2014 Intel Corporation.
[    0.791260] igbvf: Intel(R) Gigabit Virtual Function Network Driver - version 2.4.0-k
[    0.791723] igbvf: Copyright (c) 2009 - 2012 Intel Corporation.
[    0.792385] sky2: driver version 1.30
[    0.795155] VFIO - User Level meta-driver version: 0.3
[    0.804870] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    0.805477] ehci-pci: EHCI PCI platform driver
[    0.806328] ehci-platform: EHCI generic platform driver
[    0.808757] ehci-exynos: EHCI EXYNOS driver
[    0.809584] ehci-msm: Qualcomm On-Chip EHCI Host Controller
[    0.810349] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    0.810891] ohci-pci: OHCI PCI platform driver
[    0.815393] ohci-platform: OHCI generic platform driver
[    0.816852] ohci-exynos: OHCI EXYNOS driver
[    0.820892] usbcore: registered new interface driver usb-storage
[    0.828901] mousedev: PS/2 mouse device common for all mice
[    0.837285] rtc-pl031 9010000.pl031: rtc core: registered pl031 as rtc0
[    0.840239] i2c /dev entries driver
[    0.853021] sdhci: Secure Digital Host Controller Interface driver
[    0.853473] sdhci: Copyright(c) Pierre Ossman
[    0.855373] Synopsys Designware Multimedia Card Interface Driver
[    0.858016] sdhci-pltfm: SDHCI platform and OF driver helper
[    0.862726] ledtrig-cpu: registered to indicate activity on CPUs
[    0.873257] usbcore: registered new interface driver usbhid
[    0.873690] usbhid: USB HID core driver
[    0.888286] NET: Registered protocol family 17
[    0.890050] 9pnet: Installing 9P2000 support
[    0.891455] Key type dns_resolver registered
[    0.897495] registered taskstats version 1
[    0.910085] input: gpio-keys as /devices/platform/gpio-keys/input/input0
[    0.915911] rtc-pl031 9010000.pl031: setting system clock to 2025-07-29 12:23:43 UTC (1753791823)
[    0.922584] ALSA device list:
[    0.922880]   No soundcards found.
[    0.927337] uart-pl011 9000000.pl011: no DMA platform data
[    0.932173] VFS: Cannot open root device "(null)" or unknown-block(0,0): error -6
[    0.932657] Please append a correct "root=" boot option; here are the available partitions:
[    0.933509] Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
[    0.934363] CPU: 0 PID: 1 Comm: swapper/0 Not tainted 4.10.15 #2
[    0.934726] Hardware name: linux,dummy-virt (DT)
[    0.935323] Call trace:
[    0.936138] [<ffff000008088250>] dump_backtrace+0x0/0x1f0
[    0.936653] [<ffff000008088454>] show_stack+0x14/0x20
[    0.936953] [<ffff00000838d44c>] dump_stack+0x98/0xbc
[    0.937250] [<ffff00000816ffbc>] panic+0x118/0x280
[    0.937533] [<ffff000008e91168>] mount_block_root+0x1b8/0x250
[    0.937882] [<ffff000008e912f8>] mount_root+0xf8/0x110
[    0.938207] [<ffff000008e9143c>] prepare_namespace+0x12c/0x170
[    0.938544] [<ffff000008e90d48>] kernel_init_freeable+0x1fc/0x21c
[    0.938890] [<ffff0000088e9900>] kernel_init+0x10/0x100
[    0.939443] [<ffff000008082ec0>] ret_from_fork+0x10/0x50
[    0.940114] SMP: stopping secondary CPUs
[    0.940635] Kernel Offset: disabled
[    0.940933] Memory Limit: none
[    0.941602] ---[ end Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)