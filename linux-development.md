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
Still the problem is how to attach it to a source code? 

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
