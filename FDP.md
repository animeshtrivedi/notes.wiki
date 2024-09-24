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
Explanation [from](https://download.semiconductor.samsung.com/resources/white-paper/getting-started-with-fdp-v4.pdf) :

> Because FDP is a feature that is enabled at the Endurance Group level, it is necessary to configure an “NVMe Subsystem” device
that will serve as the Endurance Group “container” and configure some FDP values on it. Adding such a device requires the
following command line parameter for QEMU.

```
-device nvme-subsys,id=nvme-subsys0,fdp=on,fdp.runs=96M,fdp.nrg=1,fdp.nruh=16
```
> This configures the endurance group with a reclaim unit nominal size of 96M (fdp.runs), 1 reclaim group (fdp.nrg), and 16 reclaim unit handles (fdp.nruh). The next command configures the controller and sets it up to be linked to the subsystem.
```
-device nvme,id=nvme0,serial=deadbeef,subsys=nvme-subsys0
```
> It is necessary to create a namespace. The following command configures both the “drive” (file) that holds the data and the emulated NVMe namespace.
```
-drive id=fdp-1,file=data.img,format=raw,if=none \
-device nvme-ns,id=fdp-1,drive=fdp-1,nsid=1,fdp.ruhs=1-15
```

> At this point, reclaim unit handles 1 through 15 (both inclusive) will be assigned to the namespace. Reclaim unit handle 0 will remain as a controller-specified reclaim unit handle – if other namespaces are added to the subsystem without fdp.ruhs being specified, they will automatically use reclaim unit handle 0.
fdp.ruhs accepts a semi-colon (“;”) separated list of identifiers and may include ranges. For example, to assign reclaim unit handle 1, 2, 3 and 8, set fdp.ruhs to “1-3;8” which will yield the same result as “1,2,3,8”. 

> The example shown creates two namespaces within the same endurance group. Since namespace 1 does not specify fdp.ruhs,the controller will assign reclaim unit handle 0 and make it the controller-specified reclaim unit handle.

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

## Setting up the `fio` experiment 
from https://github.com/axboe/fio/blob/master/examples/uring-cmd-fdp.fio 
> This assumes the namespace is already configured with FDP support and has at least 8 available reclaim units.
So you need to run it on `n2` not `n1` as the default is in the code. 
```
sudo ./fio examples/uring-cmd-fdp.fio

```
***question*** Why did the code failed? It is going to have an error if not compatible with the FDP model? 