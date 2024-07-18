## Setup Ubuntu kernel crash dump utility 

Follow the installation setup https://ubuntu.com/server/docs/kernel-crash-dump 
Man page: https://man7.org/linux/man-pages/man8/crash.8.html

post installation configuration command options: 
```
sudo dpkg-reconfigure kdump-tools 
sudo dpkg-reconfigure kdump-tools
# check status 
kdump-config show (or status) 
```

Where is the dump file after a crash: Once completed, the system will reboot to its normal operational mode. You will then find the kernel crash dump file, and related subdirectories, in the `/var/crash` directory by running, e.g. `ls /var/crash`, which produces the following:

```
atr@u24clean:~$ ll /var/crash/
total 48K
drwxrwxrwt  4 root root 4.0K Jul 16 11:51 ./
drwxr-xr-x 13 root root 4.0K Jul  4 10:51 ../
drwxr-xr-x  2 root root 4.0K Jul 16 11:41 202407161141/
drwxr-xr-x  2 root root 4.0K Jul 16 11:51 202407161151/
-rw-r--r--  1 root root    0 Jul 16 11:51 kdump_lock
-rw-r--r--  1 root root  283 Jul 17 13:44 kexec_cmd
-rw-r--r--  1 root root  25K Jul 16 11:41 linux-image-6.9.0-atr-2024-07-05-202407161141.crash
atr@u24clean:~$ 
```

How to use the `crash` utility and other tabs 
  * old tutorial: https://www.dedoimedo.com/computers/crash-analyze.html 
  * kdump: https://www.kernel.org/doc/Documentation/kdump/kdump.txt 
  * Nick's page: https://github.com/nicktehrany/notes/wiki/Kernel-Hacking 
  * https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/kernel_administration_guide/kernel_crash_dump_guide#sect-crash-running-the-utility
  * Setup kdump on Ubuntu 22.04 (Excellent, July 2023): https://hackmd.io/@0xff07/S1ASmzgun 
  * A CRASH COURSE ON DEBUGGING KERNEL CRASHES USING THE CRASH UTILITY https://walac.github.io/kernel-crashes/ 
  * https://walac.github.io/kernel-tracing/ 
  * Debugging the Linux kernel using the GDB, https://wiki.st.com/stm32mpu/wiki/Debugging_the_Linux_kernel_using_the_GDB 
  * https://github.com/crash-utility/crash/issues/47 
  * `crash> mod -s nvmev /home/atr/src/nvmevirt/nvmev.ko` https://stackoverflow.com/questions/32069887/not-able-to-load-my-module-symbols-in-crash-utility 

Command with what I am trying to locate out-of-tree build of a kernel module 
```
sudo crash --src /usr/src/linux-6.9.0-atr-2024-07-05/ --src /home/atr/src/nvmevirt/ /lib/debug/boot/vmlinux-6.9.0-atr-2024-07-05 /var/crash/202407161151/dump.202407161151 
```
So this one finds the kernel symbols, but out of tree build sources. 

#### July 18th, 2024 
If I pass an invalid path name then crash complains that the path is invalid, hence at least it is registering it: 
```
crash: invalid --src argument: /home/atr/src/nvmevirtxxx/
```
reading the man page, crash can be extended with extension modules: https://crash-utility.github.io/extensions.html (`-x dir`) 

ok, passing `--mod /home/atr/src/nvmevirt/ --mod /lib/modules/`uname -r`/` still does not help,l so for now we need to do manually. 

```
crash> mod -s nvmev /home/atr/src/nvmevirt/nvmev.ko 
     MODULE       NAME                              TEXT_BASE         SIZE  OBJECT FILE
ffffffffc0c2e600  nvmev                          ffffffffc0c90000    90112  /home/atr/src/nvmevirt/nvmev.ko 
crash> mod -S 
     MODULE       NAME                              TEXT_BASE         SIZE  OBJECT FILE
ffffffffc05cfec0  floppy                         ffffffffc05bc000   159744  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/block/floppy.ko 
[...] 
05/kernel/drivers/platform/x86/intel/pmc/intel_pmc_core.ko 
ffffffffc0c2e600  nvmev                          ffffffffc0c90000    90112  /home/atr/src/nvmevirt/nvmev.ko 
ffffffffc0c9b1c0  intel_uncore_frequency_common  ffffffffc0c99000    16384  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/platform/x86/intel/uncore-frequency/intel-uncore-frequency-common.ko 
crash> 
```
Still the problem is how to attach it to a source code? OK, found the issue (unsure why): 

Instead of loading the out-of-tree kernel module specifically (that just loads the symbols), load the source directory. So instead of doing `mod -s nvmev /home/atr/src/nvmevirt/nvmev.ko`, do `mod -S /home/atr/src/nvmevirt/` and then call `mod -S` (without path to load the rest of the kernel symbols from the standard path location). So, here is a successful sequencing: 

```
sudo crash --src /usr/src/linux-6.9.0-atr-2024-07-05/ \
--src /home/atr/src/nvmevirt/ \
--mod /home/atr/src/nvmevirt/ \
--mod /lib/modules/`uname -r`/ \
/lib/debug/boot/vmlinux-6.9.0-atr-2024-07-05 \
/var/crash/202407161151/dump.202407161151

crash 8.0.4
Copyright (C) 2002-2022  Red Hat, Inc.
Copyright (C) 2004, 2005, 2006, 2010  IBM Corporation
Copyright (C) 1999-2006  Hewlett-Packard Co
Copyright (C) 2005, 2006, 2011, 2012  Fujitsu Limited
Copyright (C) 2006, 2007  VA Linux Systems Japan K.K.
Copyright (C) 2005, 2011, 2020-2022  NEC Corporation
Copyright (C) 1999, 2002, 2007  Silicon Graphics, Inc.
Copyright (C) 1999, 2000, 2001, 2002  Mission Critical Linux, Inc.
Copyright (C) 2015, 2021  VMware, Inc.
This program is free software, covered by the GNU General Public License,
and you are welcome to change it and/or distribute copies of it under
certain conditions.  Enter "help copying" to see the conditions.
This program has absolutely no warranty.  Enter "help warranty" for details.
 
GNU gdb (GDB) 10.2                             
Copyright (C) 2021 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Type "show copying" and "show warranty" for details.
This GDB was configured as "x86_64-pc-linux-gnu".
Type "show configuration" for configuration details.
Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.

For help, type "help".
Type "apropos word" to search for commands related to "word"...

      KERNEL: /lib/debug/boot/vmlinux-6.9.0-atr-2024-07-05  [TAINTED]
    DUMPFILE: /var/crash/202407161151/dump.202407161151  [PARTIAL DUMP]
        CPUS: 8
        DATE: Tue Jul 16 11:50:57 UTC 2024
      UPTIME: 00:00:20
LOAD AVERAGE: 0.12, 0.03, 0.01
       TASKS: 205
    NODENAME: u24clean
     RELEASE: 6.9.0-atr-2024-07-05
     VERSION: #13 SMP PREEMPT_DYNAMIC Tue Jul  9 11:37:22 CEST 2024
     MACHINE: x86_64  (2995 Mhz)
      MEMORY: 4 GB
       PANIC: "Oops: 0000 [#1] PREEMPT SMP NOPTI" (check log for details)
         PID: 1164
     COMMAND: "insmod"
        TASK: ffffa01f82b02f40  [THREAD_INFO: ffffa01f82b02f40]
         CPU: 2
       STATE: TASK_RUNNING (PANIC)

crash> mod -S /home/atr/src/nvmevirt/
mod: cannot find or load object file for floppy module
mod: cannot find or load object file for raid0 module
mod: cannot find or load object file for pata_acpi module
mod: cannot find or load object file for crc32_pclmul module
mod: cannot find or load object file for ttm module
mod: cannot find or load object file for sha512_ssse3 module
mod: cannot find or load object file for nvme_auth module
mod: cannot find or load object file for e1000 module
mod: cannot find or load object file for raid1 module
mod: cannot find or load object file for ata_generic module
mod: cannot find or load object file for drm_ttm_helper module
mod: cannot find or load object file for ghash_clmulni_intel module
mod: cannot find or load object file for nvme_core module
mod: cannot find or load object file for async_tx module
mod: cannot find or load object file for polyval_generic module
mod: cannot find or load object file for sha1_ssse3 module
mod: cannot find or load object file for polyval_clmulni module
mod: cannot find or load object file for drm_vram_helper module
mod: cannot find or load object file for sha256_ssse3 module
mod: cannot find or load object file for ip_tables module
mod: cannot find or load object file for bochs module
mod: cannot find or load object file for nvme module
mod: cannot find or load object file for nfnetlink module
mod: cannot find or load object file for crc32c_intel module
mod: cannot find or load object file for async_xor module
mod: cannot find or load object file for crct10dif_pclmul module
mod: cannot find or load object file for qemu_fw_cfg module
mod: cannot find or load object file for async_pq module
mod: cannot find or load object file for async_memcpy module
mod: cannot find or load object file for async_raid6_recov module
mod: cannot find or load object file for raid456 module
mod: cannot find or load object file for bpf_preload module
mod: cannot find or load object file for raid10 module
mod: cannot find or load object file for loop module
mod: cannot find or load object file for fuse module
mod: cannot find or load object file for serio_raw module
mod: cannot find or load object file for rapl module
mod: cannot find or load object file for nvme_fabrics module
mod: cannot find or load object file for joydev module
mod: cannot find or load object file for dm_multipath module
mod: cannot find or load object file for parport_pc module
mod: cannot find or load object file for i2c_piix4 module
mod: cannot find or load object file for parport module
mod: cannot find or load object file for ppdev module
mod: cannot find or load object file for binfmt_misc module
mod: cannot find or load object file for kvm module
mod: cannot find or load object file for pmt_class module
mod: cannot find or load object file for rfkill module
mod: cannot find or load object file for intel_vsec module
mod: cannot find or load object file for kvm_intel module
mod: cannot find or load object file for cfg80211 module
mod: cannot find or load object file for intel_rapl_common module
mod: cannot find or load object file for qrtr module
mod: cannot find or load object file for intel_rapl_msr module
mod: cannot find or load object file for squashfs module
mod: cannot find or load object file for pmt_telemetry module
mod: cannot find or load object file for intel_pmc_core module
?? Section *UND* not found for symbol __this_module
     MODULE       NAME                              TEXT_BASE         SIZE  OBJECT FILE
ffffffffc0c2e600  nvmev                          ffffffffc0c90000    90112  /home/atr/src/nvmevirt/nvmev.o 
mod: cannot find or load object file for intel_uncore_frequency_common module
crash> mod -S 
     MODULE       NAME                              TEXT_BASE         SIZE  OBJECT FILE
ffffffffc05cfec0  floppy                         ffffffffc05bc000   159744  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/block/floppy.ko 
ffffffffc05e9740  raid0                          ffffffffc05e6000    28672  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/md/raid0.ko 
ffffffffc05f54c0  pata_acpi                      ffffffffc05f3000    12288  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/ata/pata_acpi.ko 
ffffffffc0732280  crc32_pclmul                   ffffffffc05fb000    12288  /lib/modules/6.9.0-atr-2024-07-05/kernel/arch/x86/crypto/crc32-pclmul.ko 
ffffffffc0609980  ttm                            ffffffffc05fd000   118784  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/gpu/drm/ttm/ttm.ko 
ffffffffc0633d40  sha512_ssse3                   ffffffffc061e000    53248  /lib/modules/6.9.0-atr-2024-07-05/kernel/arch/x86/crypto/sha512-ssse3.ko 
ffffffffc062a540  nvme_auth                      ffffffffc0628000    28672  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/nvme/common/nvme-auth.ko 
ffffffffc06503c0  e1000                          ffffffffc0637000   196608  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/net/ethernet/intel/e1000/e1000.ko 
ffffffffc06d5940  raid1                          ffffffffc066e000    61440  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/md/raid1.ko 
ffffffffc067b580  ata_generic                    ffffffffc0679000    12288  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/ata/ata_generic.ko 
ffffffffc0686040  drm_ttm_helper                 ffffffffc0684000    12288  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/gpu/drm/drm_ttm_helper.ko 
ffffffffc06d0480  ghash_clmulni_intel            ffffffffc068a000    16384  /lib/modules/6.9.0-atr-2024-07-05/kernel/arch/x86/crypto/ghash-clmulni-intel.ko 
ffffffffc06a66c0  nvme_core                      ffffffffc068c000   249856  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/nvme/host/nvme-core.ko 
ffffffffc06ff100  async_tx                       ffffffffc06cd000    16384  /lib/modules/6.9.0-atr-2024-07-05/kernel/crypto/async_tx/async_tx.ko 
ffffffffc06db280  polyval_generic                ffffffffc06d9000    12288  /lib/modules/6.9.0-atr-2024-07-05/kernel/crypto/polyval-generic.ko 
ffffffffc06e9980  sha1_ssse3                     ffffffffc06e3000    32768  /lib/modules/6.9.0-atr-2024-07-05/kernel/arch/x86/crypto/sha1-ssse3.ko 
ffffffffc06f0300  polyval_clmulni                ffffffffc06ee000    12288  /lib/modules/6.9.0-atr-2024-07-05/kernel/arch/x86/crypto/polyval-clmulni.ko 
ffffffffc06f6300  drm_vram_helper                ffffffffc06f3000    28672  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/gpu/drm/drm_vram_helper.ko 
ffffffffc0707140  sha256_ssse3                   ffffffffc0701000    36864  /lib/modules/6.9.0-atr-2024-07-05/kernel/arch/x86/crypto/sha256-ssse3.ko 
ffffffffc066b500  ip_tables                      ffffffffc070d000    28672  /lib/modules/6.9.0-atr-2024-07-05/kernel/net/ipv4/netfilter/ip_tables.ko 
ffffffffc0714200  bochs                          ffffffffc0712000    20480  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/gpu/drm/tiny/bochs.ko 
ffffffffc07269c0  nvme                           ffffffffc071f000    69632  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/nvme/host/nvme.ko 
ffffffffc075b680  nfnetlink                      ffffffffc0738000    24576  /lib/modules/6.9.0-atr-2024-07-05/kernel/net/netfilter/nfnetlink.ko 
ffffffffc073e280  crc32c_intel                   ffffffffc073b000    16384  /lib/modules/6.9.0-atr-2024-07-05/kernel/arch/x86/crypto/crc32c-intel.ko 
ffffffffc0744180  async_xor                      ffffffffc0742000    16384  /lib/modules/6.9.0-atr-2024-07-05/kernel/crypto/async_tx/async_xor.ko 
ffffffffc074a240  crct10dif_pclmul               ffffffffc0748000    12288  /lib/modules/6.9.0-atr-2024-07-05/kernel/arch/x86/crypto/crct10dif-pclmul.ko 
ffffffffc07ac440  qemu_fw_cfg                    ffffffffc0750000    20480  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/firmware/qemu_fw_cfg.ko 
ffffffffc0755280  async_pq                       ffffffffc0752000    20480  /lib/modules/6.9.0-atr-2024-07-05/kernel/crypto/async_tx/async_pq.ko 
ffffffffc0761100  async_memcpy                   ffffffffc075f000    16384  /lib/modules/6.9.0-atr-2024-07-05/kernel/crypto/async_tx/async_memcpy.ko 
ffffffffc076c480  async_raid6_recov              ffffffffc0769000    20480  /lib/modules/6.9.0-atr-2024-07-05/kernel/crypto/async_tx/async_raid6_recov.ko 
ffffffffc0793280  raid456                        ffffffffc0774000   212992  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/md/raid456.ko 
ffffffffc07b60c0  bpf_preload                    ffffffffc07b4000    20480  /lib/modules/6.9.0-atr-2024-07-05/kernel/kernel/bpf/preload/bpf_preload.ko 
ffffffffc07c5bc0  raid10                         ffffffffc07b9000    81920  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/md/raid10.ko 
ffffffffc07d95c0  loop                           ffffffffc07d3000    45056  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/block/loop.ko 
ffffffffc0802d40  fuse                           ffffffffc07e5000   229376  /lib/modules/6.9.0-atr-2024-07-05/kernel/fs/fuse/fuse.ko 
ffffffffc0823300  serio_raw                      ffffffffc0821000    16384  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/input/serio/serio_raw.ko 
ffffffffc0867e40  rapl                           ffffffffc082b000    20480  /lib/modules/6.9.0-atr-2024-07-05/kernel/arch/x86/events/rapl.ko 
ffffffffc0835640  nvme_fabrics                   ffffffffc0831000    45056  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/nvme/host/nvme-fabrics.ko 
ffffffffc082e780  joydev                         ffffffffc0840000    32768  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/input/joydev.ko 
ffffffffc07e16c0  dm_multipath                   ffffffffc0847000    53248  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/md/dm-multipath.ko 
ffffffffc088bf00  parport_pc                     ffffffffc0854000    53248  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/parport/parport_pc.ko 
ffffffffc085d7c0  i2c_piix4                      ffffffffc0859000    40960  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/i2c/busses/i2c-piix4.ko 
ffffffffc0876880  parport                        ffffffffc086d000    86016  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/parport/parport.ko 
ffffffffc0887540  ppdev                          ffffffffc0884000    24576  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/char/ppdev.ko 
ffffffffc089b540  binfmt_misc                    ffffffffc0898000    28672  /lib/modules/6.9.0-atr-2024-07-05/kernel/fs/binfmt_misc.ko 
ffffffffc09546c0  kvm                            ffffffffc08a9000  1478656  /lib/modules/6.9.0-atr-2024-07-05/kernel/arch/x86/kvm/kvm.ko 
ffffffffc0a1d240  pmt_class                      ffffffffc0a1b000    16384  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/platform/x86/intel/pmt/pmt_class.ko 
ffffffffc0a26a40  rfkill                         ffffffffc0a22000    40960  /lib/modules/6.9.0-atr-2024-07-05/kernel/net/rfkill/rfkill.ko 
ffffffffc0a7b340  intel_vsec                     ffffffffc0a79000    20480  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/platform/x86/intel/intel_vsec.ko 
ffffffffc0abe580  kvm_intel                      ffffffffc0a7e000   446464  /lib/modules/6.9.0-atr-2024-07-05/kernel/arch/x86/kvm/kvm-intel.ko 
ffffffffc0ba3b80  cfg80211                       ffffffffc0aea000  1437696  /lib/modules/6.9.0-atr-2024-07-05/kernel/net/wireless/cfg80211.ko 
ffffffffc0c09340  intel_rapl_common              ffffffffc0c04000    45056  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/powercap/intel_rapl_common.ko 
ffffffffc0c241c0  qrtr                           ffffffffc0c11000    57344  /lib/modules/6.9.0-atr-2024-07-05/kernel/net/qrtr/qrtr.ko 
ffffffffc0c1c500  intel_rapl_msr                 ffffffffc0c1a000    20480  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/powercap/intel_rapl_msr.ko 
ffffffffc0c40a80  squashfs                       ffffffffc0c35000    98304  /lib/modules/6.9.0-atr-2024-07-05/kernel/fs/squashfs/squashfs.ko 
ffffffffc0c5a240  pmt_telemetry                  ffffffffc0c58000    16384  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/platform/x86/intel/pmt/pmt_telemetry.ko 
ffffffffc0c74180  intel_pmc_core                 ffffffffc0c6d000   126976  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/platform/x86/intel/pmc/intel_pmc_core.ko 
ffffffffc0c2e600  nvmev                          ffffffffc0c90000    90112  /home/atr/src/nvmevirt/nvmev.o 
ffffffffc0c9b1c0  intel_uncore_frequency_common  ffffffffc0c99000    16384  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/platform/x86/intel/uncore-frequency/intel-uncore-frequency-common.ko 
crash> bt -s 
PID: 1164     TASK: ffffa01f82b02f40  CPU: 2    COMMAND: "insmod"
 #0 [ffffbe4e40e7f6f0] machine_kexec+464 at ffffffff9d095df0
 #1 [ffffbe4e40e7f748] __crash_kexec+127 at ffffffff9d2335df
 #2 [ffffbe4e40e7f808] crash_kexec+36 at ffffffff9d233b84
 #3 [ffffbe4e40e7f810] oops_end+164 at ffffffff9d043d44
 #4 [ffffbe4e40e7f830] page_fault_oops.cold+624 at ffffffff9e0d1913
 #5 [ffffbe4e40e7f8b8] exc_page_fault+126 at ffffffff9e18d20e
 #6 [ffffbe4e40e7f8e0] asm_exc_page_fault+38 at ffffffff9e2012a6
    [exception RIP: NVMEV_PCI_INIT+346]
    RIP: ffffffffc0c913fa  RSP: ffffbe4e40e7f990  RFLAGS: 00010282
    RAX: 0000000000000000  RBX: ffffa01f84064000  RCX: 00000000ffffffff
    RDX: ffffffffc0c2d880  RSI: ffffffffc0c2d8c0  RDI: 0000000000000010
    RBP: 0000000000032040   R8: 0000000000000000   R9: ffffbe4e40e7f8e8
    R10: ffffffff9eaffe10  R11: 0000000000000000  R12: ffffffffffffffff
    R13: ffffa01f84064000  R14: ffffa01f90ae5740  R15: ffffa01f85e621c0
    ORIG_RAX: ffffffffffffffff  CS: 0010  SS: 0018
 #7 [ffffbe4e40e7f9c0] init_module+1216 at ffffffffc0c97310 [nvmev]
 #8 [ffffbe4e40e7f9f0] do_one_initcall+88 at ffffffff9d002a88
 #9 [ffffbe4e40e7fa60] do_init_module+144 at ffffffff9d1fb7a0
#10 [ffffbe4e40e7fa80] init_module_from_file+134 at ffffffff9d1fe626
#11 [ffffbe4e40e7fb30] idempotent_init_module+289 at ffffffff9d1fe791
#12 [ffffbe4e40e7fbb8] __x64_sys_finit_module+94 at ffffffff9d1fea1e
#13 [ffffbe4e40e7fbe8] do_syscall_64+130 at ffffffff9e1864b2
#14 [ffffbe4e40e7ff50] entry_SYSCALL_64_after_hwframe+118 at ffffffff9e20012f
    RIP: 00007f987af2725d  RSP: 00007ffda87abb18  RFLAGS: 00000246
    RAX: ffffffffffffffda  RBX: 0000561c82191760  RCX: 00007f987af2725d
    RDX: 0000000000000000  RSI: 0000561c821912a0  RDI: 0000000000000003
    RBP: 00007ffda87abbd0   R8: 0000000000000040   R9: 0000000000000000
    R10: 00007f987b003b20  R11: 0000000000000246  R12: 0000561c821912a0
    R13: 0000000000000000  R14: 0000561c82191730  R15: 0000561c821912a0
    ORIG_RAX: 0000000000000139  CS: 0033  SS: 002b
crash> dis -l init_module 
/home/atr/src/nvmevirt/main.c: 604
0xffffffffc0c96e50 <NVMeV_init>:        endbr64 
0xffffffffc0c96e54 <init_module+4>:     nopl   0x0(%rax,%rax,1)
/home/atr/src/nvmevirt/main.c: 599
0xffffffffc0c96e59 <init_module+9>:     push   %r14
0xffffffffc0c96e5b <init_module+11>:    mov    $0x10,%ecx
0xffffffffc0c96e60 <init_module+16>:    mov    $0xffffffffc0c538f4,%r8
0xffffffffc0c96e67 <init_module+23>:    mov    $0x1,%edx
/home/atr/src/nvmevirt/main.c: 604
0xffffffffc0c96e6c <init_module+28>:    push   %r13
/home/atr/src/nvmevirt/main.c: 599
0xffffffffc0c96e6e <init_module+30>:    mov    $0xffffffffc0c538df,%rsi
0xffffffffc0c96e75 <init_module+37>:    mov    $0xffffffffc0c53e80,%rdi
/home/atr/src/nvmevirt/main.c: 604
0xffffffffc0c96e7c <init_module+44>:    push   %r12
0xffffffffc0c96e7e <init_module+46>:    push   %rbp
0xffffffffc0c96e7f <init_module+47>:    push   %rbx
/home/atr/src/nvmevirt/main.c: 599
0xffffffffc0c96e80 <init_module+48>:    call   0xffffffff9e0dbad0 <_printk>
/home/atr/src/nvmevirt/main.c: 609
0xffffffffc0c96e85 <init_module+53>:    call   0xffffffffc0c910e0 <VDEV_INIT>
0xffffffffc0c96e8a <init_module+58>:    mov    %rax,%rbx
0xffffffffc0c96e8d <init_module+61>:    mov    %rax,-0x6838c(%rip)        # 0xffffffffc0c2eb08 <nvmev_vdev>
/home/atr/src/nvmevirt/main.c: 610
0xffffffffc0c96e94 <init_module+68>:    mov    $0xffffffea,%eax
0xffffffffc0c96e99 <init_module+73>:    test   %rbx,%rbx
0xffffffffc0c96e9c <init_module+76>:    je     0xffffffffc0c9738a <init_module+1338>
/home/atr/src/nvmevirt/main.c: 240
0xffffffffc0c96ea2 <init_module+82>:    mov    -0x68371(%rip),%rbp        # 0xffffffffc0c2eb38 <memmap_start>
0xffffffffc0c96ea9 <init_module+89>:    test   %rbp,%rbp
0xffffffffc0c96eac <init_module+92>:    jne    0xffffffffc0c96ec6 <init_module+118>
/home/atr/src/nvmevirt/main.c: 241
0xffffffffc0c96eae <init_module+94>:    mov    $0xffffffffc0c538df,%rsi
0xffffffffc0c96eb5 <init_module+101>:   mov    $0xffffffffc0c53ea8,%rdi
0xffffffffc0c96ebc <init_module+108>:   call   0xffffffff9e0dbad0 <_printk>
/home/atr/src/nvmevirt/main.c: 242
0xffffffffc0c96ec1 <init_module+113>:   jmp    0xffffffffc0c96fb7 <init_module+359>
/home/atr/src/nvmevirt/main.c: 245
0xffffffffc0c96ec6 <init_module+118>:   mov    -0x6839d(%rip),%rax        # 0xffffffffc0c2eb30 <memmap_size>
0xffffffffc0c96ecd <init_module+125>:   test   %rax,%rax
0xffffffffc0c96ed0 <init_module+128>:   jne    0xffffffffc0c96eea <init_module+154>
/home/atr/src/nvmevirt/main.c: 246
0xffffffffc0c96ed2 <init_module+130>:   mov    $0xffffffffc0c538df,%rsi
0xffffffffc0c96ed9 <init_module+137>:   mov    $0xffffffffc0c53ed8,%rdi
0xffffffffc0c96ee0 <init_module+144>:   call   0xffffffff9e0dbad0 <_printk>
/home/atr/src/nvmevirt/main.c: 247
0xffffffffc0c96ee5 <init_module+149>:   jmp    0xffffffffc0c96fb7 <init_module+359>
/home/atr/src/nvmevirt/main.c: 248
0xffffffffc0c96eea <init_module+154>:   cmp    $0x100000,%rax
0xffffffffc0c96ef0 <init_module+160>:   ja     0xffffffffc0c96f0a <init_module+186>
/home/atr/src/nvmevirt/main.c: 249
0xffffffffc0c96ef2 <init_module+162>:   mov    $0xffffffffc0c538df,%rsi
0xffffffffc0c96ef9 <init_module+169>:   mov    $0xffffffffc0c53f08,%rdi
0xffffffffc0c96f00 <init_module+176>:   call   0xffffffff9e0dbad0 <_printk>
/home/atr/src/nvmevirt/main.c: 250
0xffffffffc0c96f05 <init_module+181>:   jmp    0xffffffffc0c96fb7 <init_module+359>
/home/atr/src/nvmevirt/main.c: 214
0xffffffffc0c96f0a <init_module+186>:   lea    -0x1(%rbp,%rax,1),%r12
/home/atr/src/nvmevirt/main.c: 216
0xffffffffc0c96f0f <init_module+191>:   mov    $0x1,%edx
0xffffffffc0c96f14 <init_module+196>:   mov    %rbp,%rdi
0xffffffffc0c96f17 <init_module+199>:   mov    %r12,%rsi
0xffffffffc0c96f1a <init_module+202>:   call   0xffffffff9d048ab0 <e820__mapped_any>
0xffffffffc0c96f1f <init_module+207>:   test   %al,%al
0xffffffffc0c96f21 <init_module+209>:   je     0xffffffffc0c96f3e <init_module+238>
/home/atr/src/nvmevirt/main.c: 218
crash> dis -s init_module
FILE: /home/atr/src/nvmevirt/main.c
LINE: 604

  599           NVMEV_INFO("Version %x.%x for >> %s <<\n",
  600                           (NVMEV_VERSION & 0xff00) >> 8, (NVMEV_VERSION & 0x00ff), type);
  601   }
  602   
  603   static int NVMeV_init(void)
* 604   {
  605           int ret = 0;
  606   
  607           __print_base_config();
  608   
  609           nvmev_vdev = VDEV_INIT();
  610           if (!nvmev_vdev)
  611                   return -EINVAL;
  612   
  613           if (!__load_configs(&nvmev_vdev->config)) {
  614                   goto ret_err;
  615           }
  616   
  617           NVMEV_STORAGE_INIT(nvmev_vdev);
  618   
  619           NVMEV_NAMESPACE_INIT(nvmev_vdev);
  620   
  621           if (io_using_dma) {
  622                   if (ioat_dma_chan_set("dma7chan0") != 0) {
  623                           io_using_dma = false;
  624                           NVMEV_ERROR("Cannot use DMA engine, Fall back to memcpy\n");
  625                   }
  626           }
  627   
  628           if (!NVMEV_PCI_INIT(nvmev_vdev)) {
  629                   goto ret_err;
  630           }
  631   
  632           __print_perf_configs();
  633   
  634           NVMEV_IO_WORKER_INIT(nvmev_vdev);
  635           NVMEV_DISPATCHER_INIT(nvmev_vdev);
  636   
  637           pci_bus_add_devices(nvmev_vdev->virt_bus);
  638   
  639           NVMEV_INFO("Virtual NVMe device created\n");
  640   
  641           return 0;
  642   
  643   ret_err:
  644           VDEV_FINALIZE(nvmev_vdev);
  645           return -EIO;
  646   }
crash> 


```


## Check `journalctl` logs 
```
# will list boots 
journalctl --list-boots 
# will show the last point of the logs 
journalctl -e 
# follow the log at the bottom  
journalctl -e -f
# select a priority-level between 0/"emerg" and 7/"debug"
journalctl -p ###  
```
