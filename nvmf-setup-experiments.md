### Deploying nvmf between a pair of VMs 

Using `node1` to setup two VM setting. `/dev/sdb` is the new flash device, 4TB which is mounted at `/mnt/sdb/` inside which I have `atr` folder where images are. I used the stosys VM image. Made a base image then use a diff to boot from it. 

I followed the instructions from here: 

### Setup host bridge 
```
```
#### Create a base image and do a diff boot

From a base image, make two images: 

```
sudo qemu-img create -f qcow2 -F qcow2 -b ./RO-ubuntu-20.04-stosys-v5.12.qcow ./vm-initiator.qcow
sudo qemu-img create -f qcow2 -F qcow2 -b ./RO-ubuntu-20.04-stosys-v5.12.qcow ./vm-target.qcow
```
Then use these diff images: 

Target boot: 
```
sudo /home/atr/src/qemu-6.1.0/build//qemu-system-x86_64 -name qemuzns -m 32G --enable-kvm -cpu host -smp 4 -hda /mnt/sdb/atr/vm-target.qcow -net user,hostfwd=tcp::7777-:22 -net nic -drive file=/mnt/sdb/atr/nvmessd-4G.img,id=nvme-device,format=raw,if=none -device nvme,drive=nvme-device,serial=nvme-dev,physical_block_size=512,logical_block_size=512 -drive file=/mnt/sdb/atr/nvmessd2-4G.img,id=nvme-device2,format=raw,if=none -device nvme,drive=nvme-device2,serial=nvme-dev2,physical_block_size=512,logical_block_size=512 -netdev bridge,id=hn0,br=br1,helper=/home/atr/src/qemu-6.1.0/build/qemu-bridge-helper -device virtio-net-pci,netdev=hn0,id=nic1,mac=e6:c8:ff:09:76:99 --daemonize
```

Initiator boot: 
```
/home/atr/src/qemu-6.1.0/build//qemu-system-x86_64 -name qemuzns2 -m 32G --enable-kvm -cpu host -smp 4 -hda /mnt/sdb/atr/vm-initiator.qcow -net user,hostfwd=tcp::8888-:22 -net nic -netdev bridge,id=hn0,br=br1,helper=/home/atr/src/qemu-6.1.0/build/qemu-bridge-helper -device virtio-net-pci,netdev=hn0,id=nic1,mac=e6:c8:ff:09:76:9c -daemonize
```
Some issues: 
  * Always specify mac address, the default MAC address generated is the same. In that case the host bridge does not know how to forward packets  

#### Setup hostname 
https://www.cyberciti.biz/faq/ubuntu-20-04-lts-change-hostname-permanently/ 
```
sudo hostnamectl set-hostname newNameHere
# change all references here 
sudo vim /etc/hosts
sudo reboot
```
#### Assigning static IPs 
```
NIC=ens6
sudo ip addr add 190.160.10.8/24 dev $NIC
sudo ip link set $NIC up
```

Other issues: 
  * terminator typing double chars, https://askubuntu.com/questions/1189243/why-is-terminator-sending-double-characters-to-terminals-that-arent-selected-in


