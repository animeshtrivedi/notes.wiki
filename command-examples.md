  * [nvme-commands](https://github.com/animeshtrivedi/notes/wiki/NVMe-operations)

## fio-commands
All with `io_uring` 

### BW examples 
Time based 
```
fio --name="bandwidth" --bs=1M --iodepth=128 --numjobs=32 --cpus_allowed=0-31 --time_based=1 --ramp_time=5s --runtime=30s --ioengine=io_uring --registerfiles=1 --fixedbufs=1 --ioscheduler=none --size=100% --norandommap=1 --group_reporting=1 --direct=1 --rw=seqwerite --allow_file_create=0 --filename=/dev/nvme0n1 
```

size based (200%) 

```
fio --name="bandwidth" --bs=1M --iodepth=128 --numjobs=32 --cpus_allowed=0-31 --ioengine=io_uring --registerfiles=1 --fixedbufs=1 --ioscheduler=none --size=200% --norandommap=1 --group_reporting=1 --direct=1 --rw=write --allow_file_create=0 --filename=/dev/nvme10n1 
```

### IOPS example 

### Latency example 
```
fio --name="latency" --bs=4K --iodepth=1 --numjobs=1 --cpus_allowed=0 --time_based=1 --ramp_time=5s --runtime=30s --ioengine=io_uring --registerfiles=1 --fixedbufs=1 --ioscheduler=none --size=100% --norandommap=1 --group_reporting=1 --direct=1 --rw=randread --allow_file_create=0 --filename=/dev/nvme10n1 
```

## TODO 
  * [rocksdb-commands]()
  * [ebpf-commnads]() 
  * [linux-commands]() 
  * [spdk-commands]() 
  * [qemu-commnads]() 