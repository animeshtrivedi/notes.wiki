  * They say that 5.4 should have all the support. NVMe comes after 5.9 http://zonedstorage.io/linux/overview/#linux-zoned-storage-support-overview

The kernel build is badly broken, tried multiple things, now doing a deb package build and see if that succeeds. 

Unlike SMR disks, NVMe ZNS do not mix conventional and SMR zones in a same namespace: http://zonedstorage.io/introduction/zns/ . A single drive, or controller can have different namespaces, one with the conventional tracks and the other with ZNS tracks. 

http://zonedstorage.io/introduction/zns/

  * ZAC/ZBA commands: zone size as the total number of logical blocks
  * NVMe ZNS: zone capacity, the number of usable logical blocks within each zone, capacity <= size. Why this distinction? GC issues? Other internal provisioning? 
    * This new attribute was introduced to allow for the zone size to remain a power of two number of logical blocks (facilitating easy logical block to zone number conversions) while allowing optimized mapping of a zone storage capacity to the underlying media characteristics. For instance, in the case a flash based device, a zone capacity can be aligned to the size of flash erase blocks without requiring that the device implements a power-of-two sized erased block.
  * Hence, an actual NVMe ZNS size is actually the sum of individual "capacities" not the sizes of different zones. 
  * Limits: 
    * General ZNS limit: simultaneously in the implicit open or explicit open conditions 
    * NVMe ZNS limit: Active zones, which are number of zones that can be in the implicit open, explicit open or closed conditions.  limit on the maximum number of "Active" zones. 
      * the maximum number of active zones imposes a limit on the number of zones that an application can choose for storing data. How do you deal with it? Isn't this the maximum amount of data storage possible? 
  * ZNS NVMe: Zone Append -- special nameless write type command, that let the device have multiple outstanding requests, and let the host know the written location instead of the host telling the device where to write. 
    * Based on the command responses in the zone append, the host can discover the write order. In a case where the host was to force a certain order, the host must issue command one by one with the right zone write pointer offset, otherwise fail. 
      * So in the normal case, tracking write point offset is the responsibility of the host? I think it can be queried from the device. 

  * ZONE APPEND: is a cool feature. The point being that the device is doing the block allocation for you, and freeing the CPU. Shows in the performance gain, see this https://www.youtube.com/watch?v=9yVWb3rbces. Build a tx log, or other applications? Build a single machine Tango design. 

  * Write Ordering Control -- so now the new problem, with the zone writing on SCSI devices - if the kernel reorders the writes then the offsets will be wrong, and hence, failed writes. To avoid this, there is a serialization point in the kernel, which is now only enabled with mq-deadline scheduled, not noop, http://zonedstorage.io/getting-started/prerequisite/ 
    * How does this work with NVMe? With deep queues? 
    * util-linux is missing blkzone command on Ubuntu 18 
  * What is `libzbc` --> libzbc is a user space library providing functions for manipulating ZBC and ZAC disks.
  
#### Adding the util-linux 
```bash
git clone https://github.com/karelzak/util-linux.git 
# install autopoint and then usual configure --prefix=/home/atr/local; make; make install 
# make install fails due to 
# chgrp tty /home/atr/local/bin/wall # atr not being part of the tty group 
# add an existing user to an exisiting group, https://askubuntu.com/questions/79565/how-to-add-existing-user-to-an-existing-group 
usermod -a -G tty atr 
#only comes into effect log out :( 
# for now I have added the build path in the $PATH, works 
# I installed this for /home/atr/vu/github/util-linux//blkzone command (and other new utilities?)
```

#### Setting up the practical part 
```bash
# modprobe null_blk nr_devices=1 zoned=1 # works 
# modinfo 
...
parm:           no_sched:No io scheduler (int)
parm:           submit_queues:Number of submission queues (int)
parm:           home_node:Home node for the device (int)
parm:           queue_mode:Block interface to use (0=bio,1=rq,2=multiqueue)
parm:           gb:Size in GB (int)
parm:           bs:Block size (in bytes) (int)
parm:           nr_devices:Number of devices to register (uint)
parm:           blocking:Register as a blocking blk-mq driver device (bool)
parm:           shared_tags:Share tag set between devices for blk-mq (bool)
parm:           irqmode:IRQ completion handler. 0-none, 1-softirq, 2-timer
parm:           completion_nsec:Time in ns to complete a request in hardware. Default: 10,000ns (ulong)
parm:           hw_queue_depth:Queue depth for each hardware queue. Default: 64 (int)
parm:           use_per_node_hctx:Use per-node allocation for hardware context queues. Default: false (bool)
parm:           zoned:Make device as a host-managed zoned block device. Default: false (bool)
parm:           zone_size:Zone size in MB when block device is zoned. Must be power-of-two: Default: 256 (ulong)
parm:           zone_nr_conv:Number of conventional zones when block device is zoned. Default: 0 (uint)
```
Features
```bash
atr@atr-XPS-13:~$ cat /sys/kernel/config/nullb/features
memory_backed,discard,bandwidth,cache,badblocks,zoned,zone_size
atr@atr-XPS-13:~$ 
```

#### Creating scripts and configuration 
```bash
# location of the script, http://zonedstorage.io/getting-started/nullblk/ 
atr@atr-XPS-13:~/local/bin$ ./create-nullblk-zone.sh 4096 64 4 8 

atr@atr-XPS-13:~$ sudo /home/atr/vu/github/util-linux//blkzone report /dev/nullb1 
  start: 0x000000000, len 0x020000, cap 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 0(nw) [type: 1(CONVENTIONAL)]
  start: 0x000020000, len 0x020000, cap 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 0(nw) [type: 1(CONVENTIONAL)]
  start: 0x000040000, len 0x020000, cap 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 0(nw) [type: 1(CONVENTIONAL)]
  start: 0x000060000, len 0x020000, cap 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 0(nw) [type: 1(CONVENTIONAL)]
  start: 0x000080000, len 0x020000, cap 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0000a0000, len 0x020000, cap 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0000c0000, len 0x020000, cap 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0000e0000, len 0x020000, cap 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000100000, len 0x020000, cap 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000120000, len 0x020000, cap 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000140000, len 0x020000, cap 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000160000, len 0x020000, cap 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
# example of configuration space, 
atr@atr-XPS-13:~$ cat /sys/block/nullb0/queue/zoned
host-managed
atr@atr-XPS-13:~$ 
```
### Day 2 
installed nvme-cli tools, the old one do not have support for ZNS 
```
/home/atr/vu/github/storage/nvme-cli
atr@atr-XPS-13:~/vu/github/storage/nvme-cli$ nvme zns 
nvme-1.14
usage: nvme zns <command> [<device>] [<args>]

The '<device>' may be either an NVMe character device (ex: /dev/nvme0) or an
nvme block device (ex: /dev/nvme0n1).

Zoned Namespace Command Set

The following are all implemented sub-commands:
  id-ctrl             Retrieve ZNS controller identification
  id-ns               Retrieve ZNS namespace identification
  zone-mgmt-recv      Sends the zone management receive command
  zone-mgmt-send      Sends the zone management send command
  report-zones        Retrieve the Report Zones report
  close-zone          Closes one or more zones
  finish-zone         Finishes one or more zones
  open-zone           Opens one or more zones
  reset-zone          Resets one or more zones
  offline-zone        Offlines one or more zones
  set-zone-desc       Attaches zone descriptor extension data
  zone-append         Writes data and metadata (if applicable), appended to the end of the requested zone
  changed-zone-list   Retrieves the changed zone list log
  version             Shows the program version
  help                Display this help

See 'nvme zns help <command>' for more information on a specific command
atr@atr-XPS-13:~/vu/github/storage/nvme-cli$ 
```
With the new compiled nvme commands 
```
The nullb0 device is not recognize as a NVMe device, hence, no interaction with the nvme zns command. 
```

## Setting up LevelDB with ZNS 
Links 
  * RocksDB used zenfs which internally uses libzbd. 
    * https://github.com/westerndigitalcorporation/libzbd 
    * https://github.com/westerndigitalcorporation/zenfs 
Follow the instructions and it mostly worked. 

```
sudo apt-get install libgflags-dev
``` 
### Compilation and run commands
```bash
$# Update the make file to locate the path of the library 
atr@atr-XPS-13:~/vu/github/storage/rocksdb$ git diff 
diff --git a/Makefile b/Makefile
index 8571facaa..67dda5456 100644
--- a/Makefile
+++ b/Makefile
@@ -252,8 +252,8 @@ LIB_SOURCES += utilities/env_librados.cc
 LDFLAGS += -lrados
 endif
 
-AM_LINK = $(AM_V_CCLD)$(CXX) -L. $(patsubst lib%.a, -l%, $(patsubst lib%.$(PLATFORM_SHARED_EXT), -l%, $^)) $(EXEC_LDFLAGS) -o $@ $(LDFLAGS) $(COVERAGEFLAGS)
-AM_SHARE = $(AM_V_CCLD) $(CXX) $(PLATFORM_SHARED_LDFLAGS)$@ -L. $(patsubst lib%.$(PLATFORM_SHARED_EXT), -l%, $^) $(LDFLAGS) -o $@
+AM_LINK = $(AM_V_CCLD)$(CXX) -L/home/atr/local/lib -L/home/atr/local/usr/local/lib/ -L. $(patsubst lib%.a, -l%, $(patsubst lib%.$(PLATFORM_SHARED_EXT), -l%, $^)) $(EXEC_LDFLAGS) -o $@ $(LDFLAGS) $(COVERAGEFLAGS)
+AM_SHARE = $(AM_V_CCLD) $(CXX) $(PLATFORM_SHARED_LDFLAGS)$@ -L/home/atr/local/lib -L/home/atr/local/usr/local/lib/ -L. $(patsubst lib%.$(PLATFORM_SHARED_EXT), -l%, $^) $(LDFLAGS) -o $@
 
 # Detect what platform we're building on.
 # Export some common variables that might have been passed as Make variables
@@ -1455,7 +1455,7 @@ librocksdb_env_basic_test.a: $(OBJ_DIR)/env/env_basic_test.o $(LIB_OBJECTS) $(TE
        $(AM_V_at)$(AR) $(ARFLAGS) $@ $^
 
 db_bench: $(OBJ_DIR)/tools/db_bench.o $(BENCH_OBJECTS) $(TESTUTIL) $(LIBRARY)
-       $(AM_LINK)
+       $(AM_LINK) -Wl,-rpath,/home/atr/local/lib/ -Wl,-rpath,/home/atr/local/usr/local/lib/
 
 trace_analyzer: $(OBJ_DIR)/tools/trace_analyzer.o $(ANALYZE_OBJECTS) $(TOOLS_LIBRARY) $(LIBRARY)
        $(AM_LINK)
atr@atr-XPS-13:~/vu/github/storage/rocksdb$ 

$ DEBUG_LEVEL=0 ROCKSDB_PLUGINS=zenfs DESTDIR=/home/atr/local/ make -j db_bench install
$ sudo ./db_bench --fs_uri=zenfs://dev:nullb0 --benchmarks=fillrandom --use_direct_io_for_flush_and_compaction  --compression_type=none
```
What did not work
### Non standard building, compiling and linking paths 
so much pain, so much pain 
  * gcc option is -I (modify it in the Makefile, but somehow it did not pick properly) 
  * export CPATH=:/home/atr/local/include/:/home/atr/local/usr/local/include/: (put this in the bashrc) 
#### Rocksb compilcation guide: 
https://github.com/facebook/rocksdb/blob/master/INSTALL.md 

#### How to include shared library execution path for a loader 
Some part of bash/sudo can be preserved with `sudo env "PATH=$PATH;LD_LIBRARY_PATH=$LD_LIBRARY_PATH" zbd` 

```bash
atr@node3:/home/atr/src/storage/rocksdb$ ldd ./plugin/zenfs/util/zenfs 
	linux-vdso.so.1 (0x00007fff8d54c000)
	libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007fc3b17b4000)
	libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007fc3b17ae000)
	libgflags.so.2.2 => /lib/x86_64-linux-gnu/libgflags.so.2.2 (0x00007fc3b1783000)
	libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007fc3b1767000)
	libzbd-1.3.0.so => /home/atr/local/lib/libzbd-1.3.0.so (0x00007fc3b175e000)
	libstdc++.so.6 => /lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007fc3b157b000)
	libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007fc3b142c000)
	libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007fc3b1411000)
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fc3b121f000)
	/lib64/ld-linux-x86-64.so.2 (0x00007fc3b1ca1000)
atr@node3:/home/atr/src/storage/rocksdb$ sudo ldd ./plugin/zenfs/util/zenfs 
	linux-vdso.so.1 (0x00007ffd17f9b000)
	libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007fb2f8f13000)
	libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007fb2f8f0d000)
	libgflags.so.2.2 => /lib/x86_64-linux-gnu/libgflags.so.2.2 (0x00007fb2f8ee2000)
	libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007fb2f8ec6000)
	libzbd-1.3.0.so => not found
	libstdc++.so.6 => /lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007fb2f8ce3000)
	libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007fb2f8b94000)
	libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007fb2f8b79000)
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fb2f8987000)
	/lib64/ld-linux-x86-64.so.2 (0x00007fb2f9400000)
```
I had to modify the Makefile to explicity put in the path with the loader flags 
```bash
-Wl,-rpath,/home/atr/local/lib/ -Wl,/home/atr/local/usr/local/lib/ 
```
Again there was a bit of mess where to put these flags in the Makefile, AF_LINK flags from RocsDB file did not pick it up. 

#### PKG config 
These build and compile dependencies are picked up (unsuccessfuly by zenfs building) 
```bash
export PKG_CONFIG_PATH=/home/atr/local/usr/local/lib/pkgconfig/:$PKG_CONFIG_PATH
``` 
#### What is the device name? 
```
./plugin/zenfs/util/zenfs mkfs --zbd=/dev/<zoned block device> --aux-path=<path to store LOG and LOCK files>
``` 
What is the name you should pass here? there is a typo, it should be just  `--zbd=<zoned block device>` (without the dev) 

#### Creation of the aux file? 
```bash
atr@node3:/home/atr/src/storage/rocksdb$ sudo ./db_bench --fs_uri=zenfs://dev:nullb0 --benchmarks=fillrandom --use_direct_io_for_flush_and_compaction
 I am here withthe path nullb0 
HERE zdb_open with /dev/nullb0 ret code 3 
Error: Not implemented: IO error: No such file or directory: While mkdir if missing: ~/tmp/: No such file or directory: zenfs://dev:nullb0
# At this point, I recreated the zenfs setup 
atr@node3:/home/atr/src/storage/rocksdb$ sudo ./plugin/zenfs/util/zenfs mkfs --zbd=nullb0 --aux-path=/home/atr/tmp/zns/  --force
INFO: For ZBD nullb0, device scheduler is set to mq-deadline.
ZenFS file system created. Free space: 1856 MB
atr@node3:/home/atr/src/storage/rocksdb$ sudo ./db_bench --fs_uri=zenfs://dev:nullb0 --benchmarks=fillrandom --use_direct_io_for_flush_and_compaction 
Initializing RocksDB Options from the specified file
Initializing RocksDB Options from command-line flags
open error: Invalid argument: Compression type Snappy is not linked with the binary.
``` 
### Disable compression setup for now 
https://github.com/facebook/rocksdb/issues/761 
```bash
atr@node3:/home/atr/src/storage/rocksdb$ sudo ./db_bench --fs_uri=zenfs://dev:nullb0 --benchmarks=fillrandom --use_direct_io_for_flush_and_compaction  --compression_type=none 
 I am here withthe path nullb0 
HERE zdb_open with /dev/nullb0 ret code 3 
Initializing RocksDB Options from the specified file
Initializing RocksDB Options from command-line flags
RocksDB:    version 6.19
Date:       Sat May  1 09:56:17 2021
CPU:        40 * Intel(R) Xeon(R) Silver 4210R CPU @ 2.40GHz
CPUCache:   14080 KB
Keys:       16 bytes each (+ 0 bytes user-defined timestamp)
Values:     100 bytes each (50 bytes after compression)
Entries:    1000000
Prefix:    0 bytes
Keys per prefix:    0
RawSize:    110.6 MB (estimated)
FileSize:   62.9 MB (estimated)
Write rate: 0 bytes/second
Read rate: 0 ops/second
Compression: NoCompression
Compression sampling rate: 0
Memtablerep: skip_list
Perf Level: 1
------------------------------------------------
Initializing RocksDB Options from the specified file
Initializing RocksDB Options from command-line flags
DB path: [rocksdbtest/dbbench]
fillrandom   :       3.258 micros/op 306884 ops/sec;   33.9 MB/s
atr@node3:/home/atr/src/storage/rocksdb$
``` 

Doing ls -l on the zenfs, kind of primitive and broken 
```bash
atr@node3:/home/atr/src/storage/rocksdb/plugin/zenfs$ sudo ./util/zenfs list --zbd nullb0 --path rocksdbtest/dbbench/ 
HDHDHDHD
 I am here withthe path nullb0 
HERE zdb_open with /dev/nullb0 ret code 3 
           0	LOCK                            
       31418	LOG                             
Failed to get size of file 000009.sst
$ #you can see more details from the zenfs log file which files are written on the zenfs 
$ less /tmp/zenfs_nullb0_2021-05-04_09\:28\:20.log
atr@node3:/home/atr/src/storage/rocksdb/plugin/zenfs$ cat /tmp/zenfs_nullb0_2021-05-04_09\:28\:20.log | grep "New writable file"
2021/05/04-09:28:20.262233 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/000000.dbtmp direct: 0
2021/05/04-09:28:20.262809 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/MANIFEST-000001 direct: 0
2021/05/04-09:28:20.263134 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/000001.dbtmp direct: 0
2021/05/04-09:28:20.266392 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/MANIFEST-000004 direct: 0
2021/05/04-09:28:20.266729 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/000004.dbtmp direct: 0
2021/05/04-09:28:20.267530 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/000005.log direct: 0
2021/05/04-09:28:20.268298 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/OPTIONS-000006.dbtmp direct: 0
2021/05/04-09:28:20.301842 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/000000.dbtmp direct: 0
2021/05/04-09:28:20.302332 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/MANIFEST-000001 direct: 0
2021/05/04-09:28:20.302628 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/000001.dbtmp direct: 0
2021/05/04-09:28:20.305607 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/MANIFEST-000004 direct: 0
2021/05/04-09:28:20.305901 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/000004.dbtmp direct: 0
2021/05/04-09:28:20.306770 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/000005.log direct: 0
2021/05/04-09:28:20.307551 7f170499aac0 [DEBUG] New writable file: rocksdbtest/dbbench/OPTIONS-000006.dbtmp direct: 0
2021/05/04-09:28:29.584170 7f16fa993700 [DEBUG] New writable file: rocksdbtest/dbbench/000008.log direct: 0
2021/05/04-09:28:29.584808 7f16fc196700 [DEBUG] New writable file: rocksdbtest/dbbench/000009.sst direct: 1
2021/05/04-09:28:38.192693 7f16fa993700 [DEBUG] New writable file: rocksdbtest/dbbench/000010.log direct: 0
2021/05/04-09:28:38.193608 7f16fc196700 [DEBUG] New writable file: rocksdbtest/dbbench/000011.sst direct: 1
atr@node3:/home/atr/src/storage/rocksdb/plugin/zenfs$ 
``` 
#### What was written and where after the RocksDB test 
DB log 

```bash
atr@node3:/home/atr/src/storage/rocksdb$ sudo ./db_bench --fs_uri=zenfs://dev:nullb0 --benchmarks=fillrandom --use_direct_io_for_flush_and_compaction --compression_type=none
[atr] Allocating a new NewZenFS from uri = zenfs://dev:nullb0 and dev = nullb0 
[atr] readonly = 0 read_f_ 4 read_direct_f (why a second pointer) 5 and write_f_ 6 , info.mode is ZBD_DM_HOST_MANAGED 
[atr] total number of zones reported are 40 
 	 [all] m = 0 and i = 0 , addr 00000000000000 and wp 00000067108864 capacity is 00000067108864 len is 00000067108864 
	 [all] m = 0 and i = 1 , addr 00000067108864 and wp 00000134217728 capacity is 00000067108864 len is 00000067108864 
	 [all] m = 0 and i = 2 , addr 00000134217728 and wp 00000201326592 capacity is 00000067108864 len is 00000067108864 
	 [all] m = 0 and i = 3 , addr 00000201326592 and wp 00000268435456 capacity is 00000067108864 len is 00000067108864 
	 [all] m = 0 and i = 4 , addr 00000268435456 and wp 00000335544320 capacity is 00000067108864 len is 00000067108864 
	 [all] m = 0 and i = 5 , addr 00000335544320 and wp 00000402653184 capacity is 00000067108864 len is 00000067108864 
	 [all] m = 0 and i = 6 , addr 00000402653184 and wp 00000469762048 capacity is 00000067108864 len is 00000067108864 
	 [all] m = 0 and i = 7 , addr 00000469762048 and wp 00000536870912 capacity is 00000067108864 len is 00000067108864 
	 [all] m = 0 and i = 8 , addr 00000536870912 and wp 00000537174016 capacity is 00000067108864 len is 00000067108864 
		 [atr] metadata zone being pushed, start 00000536870912 and write pointers 00000537174016 written data: 00000000303104
	 [all] m = 1 and i = 9 , addr 00000603979776 and wp 00000603979776 capacity is 00000067108864 len is 00000067108864 
		 [atr] metadata zone being pushed, start 00000603979776 and write pointers 00000603979776 written data: 00000000000000
	 [all] m = 2 and i = 10 , addr 00000671088640 and wp 00000671088640 capacity is 00000067108864 len is 00000067108864 
		 [atr] metadata zone being pushed, start 00000671088640 and write pointers 00000671088640 written data: 00000000000000
Initializing RocksDB Options from the specified file
Initializing RocksDB Options from command-line flags
RocksDB:    version 6.19
Date:       Tue May  4 09:41:39 2021
CPU:        40 * Intel(R) Xeon(R) Silver 4210R CPU @ 2.40GHz
CPUCache:   14080 KB
Keys:       16 bytes each (+ 0 bytes user-defined timestamp)
Values:     100 bytes each (50 bytes after compression)
Entries:    1000000
Prefix:    0 bytes
Keys per prefix:    0
RawSize:    110.6 MB (estimated)
FileSize:   62.9 MB (estimated)
Write rate: 0 bytes/second
Read rate: 0 ops/second
Compression: NoCompression
Compression sampling rate: 0
Memtablerep: skip_list
Perf Level: 1
WARNING: Optimization is disabled: benchmarks unnecessarily slow
WARNING: Assertions are enabled; benchmarks unnecessarily slow
------------------------------------------------
Initializing RocksDB Options from the specified file
Initializing RocksDB Options from command-line flags
DB path: [rocksdbtest/dbbench]
fillrandom   :      19.850 micros/op 50378 ops/sec;    5.6 MB/s
$
```
From the log, what was eventually written and where 
```bash
2021/05/04-09:28:40.083910 7f170499aac0 ZenFS shutting down
2021/05/04-09:28:40.083918 7f170499aac0 [DEBUG] Zone 0x2C000000 used capacity: 304 bytes (0 MB)
2021/05/04-09:28:40.083923 7f170499aac0 [DEBUG] Zone 0x30000000 used capacity: 6152 bytes (0 MB)
2021/05/04-09:28:40.083927 7f170499aac0 [DEBUG] Zone 0x34000000 used capacity: 44053053 bytes (42 MB)
2021/05/04-09:28:40.083930 7f170499aac0 [DEBUG] Zone 0x38000000 used capacity: 58307167 bytes (55 MB)
2021/05/04-09:28:40.083936 7f170499aac0   Files:
2021/05/04-09:28:40.083942 7f170499aac0     rocksdbtest/dbbench/000009.sst                sz: 43993188 lh: 3
2021/05/04-09:28:40.083946 7f170499aac0           Extent 0 {start=0x38000000, zone=14, len=43993188} 
2021/05/04-09:28:40.083952 7f170499aac0     rocksdbtest/dbbench/000010.log                sz: 14313979 lh: 2
2021/05/04-09:28:40.083955 7f170499aac0           Extent 0 {start=0x3a9f5000, zone=14, len=14313979} 
2021/05/04-09:28:40.083959 7f170499aac0     rocksdbtest/dbbench/000011.sst                sz: 44053053 lh: 3
2021/05/04-09:28:40.083963 7f170499aac0           Extent 0 {start=0x34000000, zone=13, len=44053053} 
2021/05/04-09:28:40.083967 7f170499aac0     rocksdbtest/dbbench/CURRENT                   sz: 16 lh: 0
2021/05/04-09:28:40.083970 7f170499aac0           Extent 0 {start=0x30000000, zone=12, len=16} 
2021/05/04-09:28:40.083974 7f170499aac0     rocksdbtest/dbbench/IDENTITY                  sz: 37 lh: 0
2021/05/04-09:28:40.083977 7f170499aac0           Extent 0 {start=0x2c000000, zone=11, len=37} 
2021/05/04-09:28:40.083981 7f170499aac0     rocksdbtest/dbbench/MANIFEST-000004           sz: 267 lh: 0
2021/05/04-09:28:40.083984 7f170499aac0           Extent 0 {start=0x2c003000, zone=11, len=57} 
2021/05/04-09:28:40.083987 7f170499aac0           Extent 1 {start=0x2c004000, zone=11, len=104} 
2021/05/04-09:28:40.083991 7f170499aac0           Extent 2 {start=0x2c005000, zone=11, len=106} 
2021/05/04-09:28:40.083995 7f170499aac0     rocksdbtest/dbbench/OPTIONS-000007            sz: 6136 lh: 0
2021/05/04-09:28:40.083998 7f170499aac0           Extent 0 {start=0x30001000, zone=12, len=6136} 
2021/05/04-09:28:40.084001 7f170499aac0 Sum of all files: 97 MB of data 
``` 

### How are different libraries are put together? 
  * libzbd - libzbd is a user library providing functions for manipulating zoned block devices.  http://zonedstorage.io/projects/libzbd/ 
    * Unlike the libzbc library, libzbd does not implement direct command access to zoned block devices. Rather, libzbd uses the kernel provided zoned block device interface based on the ioctl() system call. A direct consequence of this is that libzbd will only allow access to zoned block devices supported by the kernel running. This includes both physical devices such as hard-disks supporting the ZBC and ZAC standards, as well as all logical block devices implemented by various device drivers such as nullblk and device mapper drivers. 
    * Hence, whatever kernel supports we get that even though device might have supported for newer commands and standards. 
    * zenfs uses this, https://github.com/westerndigitalcorporation/zenfs 
      * Zenfs says that: ZenFS depends on libzbd and Linux kernel 5.4 or later to perform zone management operations. To use ZenFS on SSDs with Zoned Namespaces kernel 5.9 or later is required. 
    * libzdb also have a nice GUI visualizer 
    * `sudo blkzone report /dev/nullb0` command is somehow broken in the size of zones it reports. 
```bash
atr@node3:/home/atr/src/storage/rocksdb$ sudo blkzone report /dev/nullb0
  start: 0x000000000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 0(nw) [type: 1(CONVENTIONAL)]
  start: 0x000020000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 0(nw) [type: 1(CONVENTIONAL)]
  start: 0x000040000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 0(nw) [type: 1(CONVENTIONAL)]
  start: 0x000060000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 0(nw) [type: 1(CONVENTIONAL)]
  start: 0x000080000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 0(nw) [type: 1(CONVENTIONAL)]
  start: 0x0000a0000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 0(nw) [type: 1(CONVENTIONAL)]
  start: 0x0000c0000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 0(nw) [type: 1(CONVENTIONAL)]
  start: 0x0000e0000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 0(nw) [type: 1(CONVENTIONAL)]
  start: 0x000100000, len 0x020000, wptr 0x000250 reset:0 non-seq:0, zcond: 2(oi) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000120000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000140000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000160000, len 0x020000, wptr 0x000030 reset:0 non-seq:0, zcond: 2(oi) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000180000, len 0x020000, wptr 0x000018 reset:0 non-seq:0, zcond: 2(oi) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0001a0000, len 0x020000, wptr 0x015018 reset:0 non-seq:0, zcond: 2(oi) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0001c0000, len 0x020000, wptr 0x01bce0 reset:0 non-seq:0, zcond: 2(oi) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0001e0000, len 0x020000, wptr 0x01d7f8 reset:0 non-seq:0, zcond: 2(oi) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000200000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000220000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000240000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000260000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000280000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0002a0000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0002c0000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0002e0000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000300000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000320000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000340000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000360000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000380000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0003a0000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0003c0000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0003e0000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000400000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000420000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000440000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000460000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x000480000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0004a0000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0004c0000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
  start: 0x0004e0000, len 0x020000, wptr 0x000000 reset:0 non-seq:0, zcond: 1(em) [type: 2(SEQ_WRITE_REQUIRED)]
atr@node3:/home/atr/src/storage/rocksdb$ 
```

  * libzbc : http://zonedstorage.io/projects/libzbc/ libzbc is a user library providing functions for manipulating ZBC and ZAC disks. libzbc command implementation is compliant with the latest published versions of the ZBC and ZAC standards defined by INCITS technical committees T10 and T13 (respectively).  See the image here: http://zonedstorage.io/assets/img/projects-libzbc.png
    * See about the generic SCSI target /dev/sgX in the README,  https://github.com/westerndigitalcorporation/libzbc#library-overview 
    * http://sg.danny.cz/sg/ 
    * https://olegkutkov.me/2020/02/10/linux-block-device-driver/ 
    * https://www.opennet.ru/docs/FAQ/OS/Linux/SCSI-Generic-FAQ.html 

  * libnvme : in the same spirit libnvme is an open source user library providing defintions and functions for interacting with nvme devices. While nvme-cli provides convenient ways for a user to interact with nvme devices from the shell, libnvme provides similiar access for other programs. http://zonedstorage.io/projects/libnvme/ 

### fio support 
What does `fio` supports, http://zonedstorage.io/benchmarking/fio/ 
  * libzbc : https://github.com/axboe/fio/blob/master/engines/libzbc.c 
  * libzbd : https://github.com/axboe/fio/blob/master/zbd.h 

```bash
atr@node3:/home/atr/src/storage/fio$ sudo ./fio --name=animesh --filename=/dev/nullb0 --direct=1 --zonemode=zbd --offset=$((512*1024*1024)) --size=4G --ioengine=io_uring --iodepth=8 --rw=write --bs=4K 
animesh: (g=0): rw=write, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=io_uring, iodepth=8
fio-3.26-39-g6308
Starting 1 process
/dev/nullb0: rounded down io_size from 4294967296 to 2147483648
Jobs: 1 (f=0): [f(1)][100.0%][w=522MiB/s][w=134k IOPS][eta 00m:00s]
animesh: (groupid=0, jobs=1): err= 0: pid=973937: Tue May  4 12:37:48 2021
  write: IOPS=136k, BW=531MiB/s (557MB/s)(2048MiB/3855msec); 32 zone resets
    slat (usec): min=4, max=444, avg= 6.64, stdev= 2.05
    clat (nsec): min=1633, max=516246, avg=51482.56, stdev=13817.98
     lat (usec): min=7, max=524, avg=58.24, stdev=15.55
    clat percentiles (usec):
     |  1.00th=[   43],  5.00th=[   44], 10.00th=[   44], 20.00th=[   45],
     | 30.00th=[   45], 40.00th=[   45], 50.00th=[   49], 60.00th=[   50],
     | 70.00th=[   50], 80.00th=[   52], 90.00th=[   66], 95.00th=[   95],
     | 99.00th=[  103], 99.50th=[  104], 99.90th=[  122], 99.95th=[  159],
     | 99.99th=[  225]
   bw (  KiB/s): min=511640, max=569544, per=100.00%, avg=547178.29, stdev=19402.23, samples=7
   iops        : min=127910, max=142384, avg=136794.57, stdev=4850.23, samples=7
  lat (usec)   : 2=0.01%, 4=0.01%, 10=0.01%, 20=0.01%, 50=68.81%
  lat (usec)   : 100=29.19%, 250=1.97%, 500=0.01%, 750=0.01%
  cpu          : usr=11.11%, sys=36.22%, ctx=524329, majf=0, minf=28
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=100.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.1%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,524288,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=8

Run status group 0 (all jobs):
  WRITE: bw=531MiB/s (557MB/s), 531MiB/s-531MiB/s (557MB/s-557MB/s), io=2048MiB (2147MB), run=3855-3855msec

Disk stats (read/write):
  nullb0: ios=31/494194, merge=0/0, ticks=1/1904, in_queue=0, util=96.87%
atr@node3:/home/atr/src/storage/fio$ 
```
  * the size determines the amount to be written, hence the number of zones reset. 

## 2nd round with NVMe ZNS in QEMU 
### What does fio uses 
  * the ioctl interface and primay code is 
    * oslib/blkzoned.h https://github.com/axboe/fio/blob/master/oslib/blkzoned.h 
    * oslib/linux-blkzoned.c https://github.com/axboe/fio/blob/master/oslib/linux-blkzoned.c (includes, #include <linux/blkzoned.h>) 
### Compiling libnvme 
Makefile is broken 
```
atr@atr-XPS-13:~/vu/github/storage/libnvme$ git diff 
diff --git a/test/Makefile b/test/Makefile
index 1620622..aafd2de 100644
--- a/test/Makefile
+++ b/test/Makefile
@@ -1,5 +1,5 @@
 CFLAGS ?= -g -O2
-override CFLAGS += -Wall -D_GNU_SOURCE -L../src/ -I../src/ -luuid
+override CFLAGS += -Wall -D_GNU_SOURCE -L../src/ -I../src/
 
 include ../Makefile.quiet
 
@@ -23,10 +23,10 @@ all: $(all_targets)
 CXXFLAGS ?= -lstdc++
 
 %: %.cc
-       $(QUIET_CC)$(CC) $(CFLAGS) $(LDFLAGS) $(CXXFLAGS) -o $@ $< -lnvme
+       $(QUIET_CC)$(CXX) $(CFLAGS) $(LDFLAGS) $(CXXFLAGS) -o $@ $< -lnvme
 
 %: %.c
-       $(QUIET_CC)$(CC) $(CFLAGS) $(LDFLAGS) -o $@ $< -lnvme
+       $(QUIET_CC)$(CC) $(CFLAGS) $(LDFLAGS) -o $@ $< -lnvme -luuid
 
 clean:
        rm -f $(all_targets)
atr@atr-XPS-13:~/vu/github/storage/libnvme$ 
```
### QEMU boot 
```
sudo /home/atr/src/qemu-6.0.0/build/qemu-system-x86_64 -name qemuzns -m 4G --enable-kvm -cpu host -smp 2 \
	-hda /home/atr/xfs/images/ubuntu-20.04-zns.qcow \
	-net user,hostfwd=tcp::7777-:22,hostfwd=tcp::2222-:2000 -net nic \
	-drive file=/home/atr/xfs/images/znsssd.img,id=mynvme,format=raw,if=none \
	-device nvme,serial=baz,id=nvme2,zoned.zasl=7\
	-device nvme-ns,id=ns2,drive=mynvme,nsid=2,logical_block_size=4096,physical_block_size=4096,zoned=true,zoned.zone_size=131072,zoned.zone_capacity=131072,zoned.max_open=0,zoned.max_active=0,bus=nvme2
```
All code is at https://github.com/animeshtrivedi/zns-resources 

### all nvme cli examples 
http://zonedstorage.io/projects/zns/ 

they have basic r/w tests with zone appends as well. It worked in the VM

```bash
atr@stosys-qemu-vm:/home/atr/src/zns-resources/scripts$ cat /sys/block/nvme0n1/queue/zoned
host-managed
atr@stosys-qemu-vm:/home/atr/src/zns-resources/scripts$ cat /sys/block/nvme0n1/queue/chunk_sectors
256
atr@stosys-qemu-vm:/home/atr/src/zns-resources/scripts$ cat /sys/block/nvme0n1/queue/nr_zones 
128
atr@stosys-qemu-vm:/home/atr/src/zns-resources/scripts$ sudo nvme zns id-ctrl /dev/nvme0n1 
NVMe ZNS Identify Controller:
zasl    : 7
atr@stosys-qemu-vm:/home/atr/src/zns-resources/scripts$ sudo nvme zns id-ns /dev/nvme0n1
ZNS Command Set Identify Namespace:
zoc     : 0
ozcs    : 0
mar     : 0xffffffff
mor     : 0xffffffff
rrl     : 0
frl     : 0
lbafe  0: zsze:0x20 zdes:0
lbafe  1: zsze:0x20 zdes:0 (in use)
atr@stosys-qemu-vm:/home/atr/src/zns-resources/scripts$ echo "hello world" | sudo nvme zns zone-append /dev/nvme0n1 -z 4096
Success appended data to LBA 2
atr@stosys-qemu-vm:/home/atr/src/zns-resources/scripts$ 
```
test
