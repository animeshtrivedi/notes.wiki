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
[...]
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
[...]
mod: cannot find or load object file for intel_pmc_core module
?? Section *UND* not found for symbol __this_module
     MODULE       NAME                              TEXT_BASE         SIZE  OBJECT FILE
ffffffffc0c2e600  nvmev                          ffffffffc0c90000    90112  /home/atr/src/nvmevirt/nvmev.o 
mod: cannot find or load object file for intel_uncore_frequency_common module
crash> mod -S 
     MODULE       NAME                              TEXT_BASE         SIZE  OBJECT FILE
ffffffffc05cfec0  floppy                         ffffffffc05bc000   159744  /lib/modules/6.9.0-atr-2024-07-05/kernel/drivers/block/floppy.ko 
[...]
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
[...]
0xffffffffc0c96f21 <init_module+209>:   je     0xffffffffc0c96f3e <init_module+238>
/home/atr/src/nvmevirt/main.c: 218
crash> dis -s init_module
FILE: /home/atr/src/nvmevirt/main.c
LINE: 604

  599           NVMEV_INFO("Version %x.%x for >> %s <<\n",
  600                           (NVMEV_VERSION & 0xff00) >> 8, (NVMEV_VERSION & 0x00ff), type);
  601   }
[...]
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
