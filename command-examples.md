  * [nvme-commands](https://github.com/animeshtrivedi/notes/wiki/NVMe-operations)

## fio-commands
All with `io_uring` 

### BW examples 
Time based 
  > fio --name="bandwidth" --bs=1M --iodepth=128 --numjobs=32 --cpus_allowed=0-31 --time_based=1 --ramp_time=5s --runtime=30s --ioengine=io_uring --registerfiles=1 --fixedbufs=1 --ioscheduler=none --size=100% --norandommap=1 --group_reporting=1 --direct=1 --rw=seqwerite --allow_file_create=0 --filename=/dev/nvme0n1 

size based (200%) 

  > fio --name="bandwidth" --bs=1M --iodepth=128 --numjobs=32 --cpus_allowed=0-31 --ioengine=io_uring --registerfiles=1 --fixedbufs=1 --ioscheduler=none --size=200% --norandommap=1 --group_reporting=1 --direct=1 --rw=write --allow_file_create=0 --filename=/dev/nvme10n1 

parallel files sequential writes with all CPUs (time based) 

```
sudo fio --name="bandwidth" --bs=128K --iodepth=128 --numjobs=$(nproc) --cpus_allowed=0-$(($(nproc)-1)) --ioengine=io_uring --registerfiles=1 --fixedbufs=1 --ioscheduler=none --size=1g --norandommap=1 --group_reporting=1 --direct=1 --rw=write --allow_file_create=1 --directory=/home/atr/rocksdb-exp/ram/ --nrfiles=$(nproc) --time_based=1 --ramp_time=5s --runtime=30s 
```

### IOPS example 

### Latency example 
```
fio --name="latency" --bs=4K --iodepth=1 --numjobs=1 --cpus_allowed=0 --time_based=1 --ramp_time=5s --runtime=30s --ioengine=io_uring --registerfiles=1 --fixedbufs=1 --ioscheduler=none --size=100% --norandommap=1 --group_reporting=1 --direct=1 --rw=randread --allow_file_create=0 --filename=/dev/nvme10n1 
```
## Rocksdb 

  > db_bench --num=1000000 --compression_type=none --value_size=400 --key_size=20 --use_direct_io_for_flush_and_compaction --use_existing_db=true --use_direct_reads --max_bytes_for_level_multiplier=10 --max_background_jobs=48 --threads=48 --enable_pipelined_write=true --allow_concurrent_memtable_write=true --wal_size_limit_MB=0 --write_buffer_size=67108864 --max_write_buffer_number=48 --histogram --report_bg_io_stats=true --report_file=./readwhilewriting-per-second-file.csv --report_interval_seconds=1 --benchmarks=readwhilewriting --seed=42 --db=/home/atr/rocksdb-exp//ssd -wal_dir=/home/atr/rocksdb-exp//ram --read_cache_size=0 --blob_cache_size=0 --cache_size=0 --compressed_cache_size=0 --prepopulate_block_cache=0 --num_file_reads_for_auto_readahead=0 --statistics --file_opening_threads=48

## Linux commands 
### deleting files, directory with special characters 
```
rm -r \~
```
[ref](https://superuser.com/questions/625608/how-can-i-remove-a-file-or-directory-called)

### Drop Linux buffer cache 
```
sudo sh -c "/usr/bin/echo 3 > /proc/sys/vm/drop_caches"
```

### Mount `tmpfs`
```
sudo mount -t tmpfs -o size=32G,noswap,uid=$USER,mpol=prefer:0,huge=never $USER ~/mnt/tmpfs/
```
https://man7.org/linux/man-pages/man5/tmpfs.5.html

![image](https://github.com/user-attachments/assets/bf30673c-291f-4705-8eaf-325adcaa4dd7)

### Get the NUMA information 
```
lstopo  
```
or for NVMe 
```
cat /sys/block/nvme1n1/device/numa_node 
0
```
or generic 
```
cat /sys/class/?/"dev_name"/device/numa_node
```

## ebpf/bcc one-liners (references) 
### Get the CPU stack profiler 
https://github.com/iovisor/bcc/blob/master/tools/profile_example.txt

Show the count for all active stack on the CPU (and filters) 

```
$ sudo profile 
```

### Stack counter on particular pattern or filter 
https://github.com/iovisor/bcc/blob/master/tools/stackcount_example.txt

## TODO 
  * [spdk-commands]() 
  * [qemu-commnads]() 