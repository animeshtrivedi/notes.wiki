# FDP 

`FDP-experiments` github repo has all the code and repo. 
```
set -ex 
IMG_HOME=/home/atr/
FDP_IMG_HOME=/home/atr/
sudo /home/atr/local/bin/qemu-system-x86_64 \
-name fdpqemu -m 8G --enable-kvm -cpu host -smp 8 \
-hda $IMG_HOME/ubuntu-2404.qcow2 \
-net user,hostfwd=tcp::7777-:22 -net nic \
-device nvme-subsys,id=nvme-subsys0,fdp=on,fdp.runs=96M,fdp.nrg=1,fdp.nruh=16 \
-device nvme,id=nvme0,serial=deadbeef,subsys=nvme-subsys0 \
-drive id=fdp-1,file=$FDP_IMG_HOME/fdp-1.img,format=raw,if=none \
-device nvme-ns,id=fdp-1,drive=fdp-1,nsid=1 \
-drive id=fdp-2,file=$FDP_IMG_HOME/fdp-2.img,format=raw,if=none \
-device nvme-ns,id=fdp-2,drive=fdp-2,nsid=2,fdp.ruhs=1-15
```

## `nvme-cli` experiments 

```
atr@u24clean:~$ sudo nvme fdp configs /dev/nvme0 -e 1 
FDP Attributes: 0x80
Vendor Specific Size: 0
Number of Reclaim Groups: 1
Number of Reclaim Unit Handles: 16
Number of Namespaces Supported: 256
Reclaim Unit Nominal Size: 100663296
Estimated Reclaim Unit Time Limit: 0
Reclaim Unit Handle List:
  [0]: Initially Isolated
  [1]: Initially Isolated
  [2]: Initially Isolated
  [3]: Initially Isolated
  [4]: Initially Isolated
  [5]: Initially Isolated
  [6]: Initially Isolated
  [7]: Initially Isolated
  [8]: Initially Isolated
  [9]: Initially Isolated
  [10]: Initially Isolated
  [11]: Initially Isolated
  [12]: Initially Isolated
  [13]: Initially Isolated
  [14]: Initially Isolated
  [15]: Initially Isolated
atr@u24clean:~$ 
```