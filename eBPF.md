https://kubernetes.io/blog/2017/12/using-ebpf-in-kubernetes/

https://lwn.net/Articles/740157/

### System instrumentation
While reading `bpftrace`: 
  * Reference guide: https://github.com/iovisor/bpftrace/blob/master/docs/reference_guide.md
  * Manual: https://github.com/iovisor/bpftrace/blob/master/man/adoc/bpftrace.adoc  

#### Setup 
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


How to look for probe 
```
bpftrace -l '*sleep*'
```

How to look for the tracepoint signature? 
```
atr@node1:~$ sudo bpftrace -lv tracepoint:syscalls:sys_enter_nanosleep  
tracepoint:syscalls:sys_enter_nanosleep
    int __syscall_nr;
    struct __kernel_timespec * rqtp;
    struct __kernel_timespec * rmtp;
atr@node1:~$ 
```
Question: `comm` where does this come from? Looks like it says it is one of the builtins. Yes it is, see this: https://github.com/iovisor/bpftrace/blob/master/man/adoc/bpftrace.adoc#builtins 

 

#### Questions 
  * What is the difference between bpftrace and bpftool? bpftool is missing on the node1, dont know why. 

