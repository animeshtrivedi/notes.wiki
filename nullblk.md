# Null block device driver
<mark>Always read the modinfo help</mark>
  * documentation: https://docs.kernel.org/block/null_blk.html
  * code: https://github.com/torvalds/linux/tree/v6.8/drivers/block/null_blk (it has its own folder now, from being a single file) 


## Working example command 
```
sudo modprobe null_blk no_sched=1 gb=32 bs=512 nr_devices=1 irqmode=1 completion_nsec=1000 use_per_node_hctx=1 memory_backed=1 hw_queue_depth=8
```
https://github.com/animeshtrivedi/notes/wiki/linux-development#tmpfs-and-null-block-device-options 
