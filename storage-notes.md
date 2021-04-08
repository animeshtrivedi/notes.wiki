#### What are the available IO scheduler 

```bash
atr@node3:/home/atr/src/linux$ cat /sys/block/sda/queue/scheduler 
[mq-deadline] none
atr@node3:/home/atr/src/linux$ cat /sys/block/nvme0n1/queue/scheduler 
[none] mq-deadline 

# do modprobe for others 
atr@node3:/home/atr/src/linux$ sudo modprobe kyber-iosched 
atr@node3:/home/atr/src/linux$ sudo modprobe cfq 
atr@node3:/home/atr/src/linux$ cat /sys/block/nvme0n1/queue/scheduler 
[none] mq-deadline kyber bfq 
```

#### Changing scheduler 
```bash
atr@node3:/home/atr/src/linux$ echo "kyber" | sudo tee /sys/block/nvme0n1/queue/scheduler 
kyber
atr@node3:/home/atr/src/linux$ cat /sys/block/nvme0n1/queue/scheduler 
mq-deadline [kyber] bfq none
atr@node3:/home/atr/src/linux$ 
``` 
