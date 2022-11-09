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

#### Links 
  * Kprobe kernel documentation: https://www.kernel.org/doc/Documentation/kprobes.txt

#### Questions 
  * What is the difference between bpftrace and bpftool? bpftool is missing on the node1, dont know why. 

