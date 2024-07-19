# Experiments with NVMeVirt 

## Setup 
Compiles, but needs gcc/g++-14, see [here](https://github.com/animeshtrivedi/notes/wiki/ubuntu-settings#july-16th-2024) otherwise you will get 
```
gcc: error: unrecognized command-line option ‘-fmin-function-alignment=16’; did you mean ‘-flimit-function-alignment’?
```

https://github.com/animeshtrivedi/nvmevirt

```
atr@u24clean:~/src/nvmevirt$ make -C /lib/modules/`uname -r`/build M=`pwd` modules
make: Entering directory '/usr/src/linux-headers-6.9.0-atr-2024-07-05'
warning: the compiler differs from the one used to build the kernel
  The kernel was built by: gcc (GCC) 14.1.1 20240701 (Red Hat 14.1.1-7)
  You are using:           gcc (Ubuntu 14-20240412-0ubuntu1) 14.0.1 20240412 (experimental) [master r14-9935-g67e1433a94f]
  CC [M]  /home/atr/src/nvmevirt/main.o
  CC [M]  /home/atr/src/nvmevirt/pci.o
  CC [M]  /home/atr/src/nvmevirt/admin.o
  CC [M]  /home/atr/src/nvmevirt/io.o
  CC [M]  /home/atr/src/nvmevirt/dma.o
  CC [M]  /home/atr/src/nvmevirt/ssd.o
  CC [M]  /home/atr/src/nvmevirt/conv_ftl.o
  CC [M]  /home/atr/src/nvmevirt/pqueue/pqueue.o
  CC [M]  /home/atr/src/nvmevirt/channel_model.o
  LD [M]  /home/atr/src/nvmevirt/nvmev.o
  MODPOST /home/atr/src/nvmevirt/Module.symvers
  CC [M]  /home/atr/src/nvmevirt/nvmev.mod.o
  LD [M]  /home/atr/src/nvmevirt/nvmev.ko
  BTF [M] /home/atr/src/nvmevirt/nvmev.ko
Skipping BTF generation for /home/atr/src/nvmevirt/nvmev.ko due to unavailability of vmlinux
make: Leaving directory '/usr/src/linux-headers-6.9.0-atr-2024-07-05'

atr@u24clean:~/src/nvmevirt$ modinfo ./nvmev.ko 
filename:       /home/atr/src/nvmevirt/./nvmev.ko
license:        GPL v2
depends:        
retpoline:      Y
name:           nvmev
vermagic:       6.9.0-atr-2024-07-05 SMP preempt mod_unload 
parm:           memmap_start:Reserved memory address
parm:           memmap_size:Reserved memory size
parm:           read_time:Read time in nanoseconds (uint)
parm:           read_delay:Read delay in nanoseconds (uint)
parm:           read_trailing:Read trailing in nanoseconds (uint)
parm:           write_time:Write time in nanoseconds (uint)
parm:           write_delay:Write delay in nanoseconds (uint)
parm:           write_trailing:Write trailing in nanoseconds (uint)
parm:           nr_io_units:Number of I/O units that operate in parallel (uint)
parm:           io_unit_shift:Size of each I/O unit (2^) (uint)
parm:           cpus:CPU list for process, completion(int.) threads, Seperated by Comma(,) (charp)
parm:           debug:uint
```

So there is some issue with not using the reserved CPU (iso list) then the systems crashes. [CPU isolation](https://docs.kernel.org/admin-guide/kernel-parameters.html#cpu-lists)
```
        isolcpus=       [KNL,SMP,ISOL] Isolate a given set of CPUs from disturbance.
                        [Deprecated - use cpusets instead]
                        Format: [flag-list,]<cpu-list>
```
