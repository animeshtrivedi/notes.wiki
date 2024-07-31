# code 
[atr] code examples: https://github.com/animeshtrivedi/ebpf-example 

# (july 2024) Examples sessions 
## Tracking io_uring performance on tmpfs 

dump CPU profiles with fio 

```
sudo profile-bpfcc -p `pidof -d, fio` -F 99 10 &> fast_stack
````

# A collection of system tools to benchmark Linux with eBPF 

  * https://www.brendangregg.com/ebpf.html
  * Perf with eBPF, https://www.brendangregg.com/perf.html#eBPF 
  * BCC events reference guide: https://github.com/iovisor/bcc/blob/master/docs/reference_guide.md 

Some issues 
  * It seems like when `perf` is compiled from source it does not include eBPF tracepoint events.![https://www.brendangregg.com/eBPF/linux_ebpf_support.png](https://www.brendangregg.com/eBPF/linux_ebpf_support.png) 

### Showing all supported tracepoint events 
on node2, `5.17.59`. Also `sudo` gives a different list than the normal user. 

```
zebin@node2:~$ sudo perf list sched:*

List of pre-defined events (to be used in -e):

  sched:sched_kthread_stop                           [Tracepoint event]
  sched:sched_kthread_stop_ret                       [Tracepoint event]
  sched:sched_kthread_work_execute_end               [Tracepoint event]
  sched:sched_kthread_work_execute_start             [Tracepoint event]
  sched:sched_kthread_work_queue_work                [Tracepoint event]
  sched:sched_migrate_task                           [Tracepoint event]
  sched:sched_move_numa                              [Tracepoint event]
  sched:sched_pi_setprio                             [Tracepoint event]
  sched:sched_process_exec                           [Tracepoint event]
  sched:sched_process_exit                           [Tracepoint event]
  sched:sched_process_fork                           [Tracepoint event]
  sched:sched_process_free                           [Tracepoint event]
  sched:sched_process_hang                           [Tracepoint event]
  sched:sched_process_wait                           [Tracepoint event]
  sched:sched_stat_blocked                           [Tracepoint event]
  sched:sched_stat_iowait                            [Tracepoint event]
  sched:sched_stat_runtime                           [Tracepoint event]
  sched:sched_stat_sleep                             [Tracepoint event]
  sched:sched_stat_wait                              [Tracepoint event]
  sched:sched_stick_numa                             [Tracepoint event]
  sched:sched_swap_numa                              [Tracepoint event]
  sched:sched_switch                                 [Tracepoint event]
  sched:sched_wait_task                              [Tracepoint event]
  sched:sched_wake_idle_without_ipi                  [Tracepoint event]
  sched:sched_wakeup                                 [Tracepoint event]
  sched:sched_wakeup_new                             [Tracepoint event]
  sched:sched_waking                                 [Tracepoint event]
zebin@node2:~$ sudo perf list syscalls:*

List of pre-defined events (to be used in -e):

  syscalls:sys_enter_accept                          [Tracepoint event]
  syscalls:sys_enter_accept4                         [Tracepoint event]
  syscalls:sys_enter_access                          [Tracepoint event]
  syscalls:sys_enter_acct                            [Tracepoint event]
  syscalls:sys_enter_add_key                         [Tracepoint event]
  syscalls:sys_enter_adjtimex                        [Tracepoint event]
  syscalls:sys_enter_alarm                           [Tracepoint event]
  syscalls:sys_enter_arch_prctl                      [Tracepoint event]
  syscalls:sys_enter_bind                            [Tracepoint event]
  syscalls:sys_enter_bpf                             [Tracepoint event]
  syscalls:sys_enter_brk                             [Tracepoint event]
  syscalls:sys_enter_capget                          [Tracepoint event]
...
```

### Counting number of system calls per second 
https://www.brendangregg.com/blog/2014-07-03/perf-counting.html

```
zebin@node2:~$ sudo perf stat -e 'syscalls:sys_enter_*' -a sleep 5 | awk '{sum+=$1}; END {print sum}'

 Performance counter stats for 'system wide':

                 3      syscalls:sys_enter_socket                                   
                 0      syscalls:sys_enter_socketpair                                   
                 0      syscalls:sys_enter_bind                                     
                 0      syscalls:sys_enter_listen                                   
                 1      syscalls:sys_enter_accept4                                   
                 0      syscalls:sys_enter_accept                                   
                 3      syscalls:sys_enter_connect                                   
                 0      syscalls:sys_enter_getsockname                                   
                 0      syscalls:sys_enter_getpeername                                   

```
It generates the output but does not summarizes. 

https://kubernetes.io/blog/2017/12/using-ebpf-in-kubernetes/

https://lwn.net/Articles/740157/

### System instrumentation
While reading `bpftrace`: 
  * Reference guide: https://github.com/iovisor/bpftrace/blob/master/docs/reference_guide.md
  * Manual: https://github.com/iovisor/bpftrace/blob/master/man/adoc/bpftrace.adoc  

##### Setup 
  * make sure headers are installed. The 5.12 kernel I compiled is missing headers. 
```
atr@node1:~$ sudo bpftrace --version 
bpftrace v0.9.4
atr@node1:~$ which bpftrace
/usr/bin/bpftrace
atr@node1:~$ 
```
Example small run: 
```
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_nanosleep { printf("%s is sleeping.\n", comm); }'
```
`-e` flag is for what to execute. Uses the same awk type execution profile. 


##### How to look for probe 
```
bpftrace -l '*sleep*'
```

##### How to look for the tracepoint signature? 
```
atr@node1:~$ sudo bpftrace -lv tracepoint:syscalls:sys_enter_nanosleep  
tracepoint:syscalls:sys_enter_nanosleep
    int __syscall_nr;
    struct __kernel_timespec * rqtp;
    struct __kernel_timespec * rmtp;
atr@node1:~$ 
```
Question: `comm` where does this come from? Looks like it says it is one of the builtins. Yes it is, see this: https://github.com/iovisor/bpftrace/blob/master/man/adoc/bpftrace.adoc#builtins 

So the tracepoints have a clear signature and are well maintained. kprobes are not. There you need to look into the function signature and use that. 

##### Including headers 

```
bpftrace --include ./header.h 
bpftrace --I ./folder/
``` 
##### Filtering example with kprobe 

Filter out small file reads or "X" bytes  
```
bpftrace -e 'kprobe:vfs_read /arg2 == 512/ { printf("%s small read: %d byte buffer\n", comm, arg2); }'
```

`vfs_read` signature for v5.12 kernel: https://elixir.bootlin.com/linux/v5.12.19/source/fs/read_write.c#L476

The second argument is the count, hence this is where we are filtering. The arg count starts from 0. 

Now I want to filter on the process name, use the builtin `comm` name: 
```
bpftrace -e 'kprobe:vfs_read /comm == "my_name"/ { printf("%s small read: %d byte buffer\n", comm, arg2); }'
```
#### With tracepoints how to reference arguments 

Use `args->` construct. 

```
root@node1:/home/atr# bpftrace -lv tracepoint:syscalls:sys_enter_openat
tracepoint:syscalls:sys_enter_openat
    int __syscall_nr;
    int dfd;
    const char * filename;
    int flags;
    umode_t mode;
root@node1:/home/atr# 
bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'
Attaching 1 probe...
snmpd /proc/diskstats
snmpd /proc/stat
snmpd /proc/vmstat
```

#### Navigating structs as arguments 
Include the header file 

```
# cat path.bt
#include <linux/path.h>
#include <linux/dcache.h>

kprobe:vfs_open
{
	printf("open path: %s\n", str(((struct path *)arg0)->dentry->d_name.name));
}

# bpftrace path.bt
Attaching 1 probe...
open path: dev
open path: if_inet6
open path: retrans_time_ms
[...]

```

#### Links 
  * Kprobe kernel documentation: https://www.kernel.org/doc/Documentation/kprobes.txt

#### Questions 
  * What is the difference between bpftrace and bpftool? bpftool is missing on the node1, dont know why. 

