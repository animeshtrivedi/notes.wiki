  * They say that 5.4 should have all the support. NVMe comes after 5.9 http://zonedstorage.io/linux/overview/#linux-zoned-storage-support-overview

The kernel build is badly broken, tried multiple things, now doing a deb package build and see if that succeeds. 

Unlike SMR disks, NVMe ZNS do not mix conventional and SMR zones in a same namespace: http://zonedstorage.io/introduction/zns/ . A single drive, or controller can have different namespaces, one with the conventional tracks and the other with ZNS tracks. 

  * ZAC/ZBA commands: zone size as the total number of logical blocks
  * NVMe: zone capacity, the number of usable logical blocks within each zone, capacity <= size. Why this distinction? GC issues? Other internal provisioning? 
    * This new attribute was introduced to allow for the zone size to remain a power of two number of logical blocks (facilitating easy logical block to zone number conversions) while allowing optimized mapping of a zone storage capacity to the underlying media characteristics. For instance, in the case a flash based device, a zone capacity can be aligned to the size of flash erase blocks without requiring that the device implements a power-of-two sized erased block.



