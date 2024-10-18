# Linux io_uring notes 
  * liburing docs: https://unixism.net/loti/ref-liburing/ 
  * ArchLinux man pages: https://man.archlinux.org/listing/extra/liburing/ 
 
## Installing `liburing` from source 

```
git clone https://github.com/axboe/liburing.git 
# git@github.com:axboe/liburing.git
cd liburing 
./configure --prefix=/home/atr/local/
make -j 
make install 
```
The [.bashrc file contains](https://gist.github.com/animeshtrivedi/34959ec6ba9f60be79eb1d9b2168774d) the pkg_path configurations for others to pick up automatically.  

## Pass through code 
`https://github.com/torvalds/linux/blob/master/drivers/nvme/host/ioctl.c` 
```C
static int nvme_ns_uring_cmd(struct nvme_ns *ns, struct io_uring_cmd *ioucmd,
			     unsigned int issue_flags)
{
	struct nvme_ctrl *ctrl = ns->ctrl;
	int ret;

	BUILD_BUG_ON(sizeof(struct nvme_uring_cmd_pdu) > sizeof(ioucmd->pdu));

	ret = nvme_uring_cmd_checks(issue_flags);
	if (ret)
		return ret;

	switch (ioucmd->cmd_op) {
	case NVME_URING_CMD_IO:
		ret = nvme_uring_cmd_io(ctrl, ns, ioucmd, issue_flags, false);
		break;
	case NVME_URING_CMD_IO_VEC:
		ret = nvme_uring_cmd_io(ctrl, ns, ioucmd, issue_flags, true);
		break;
	default:
		ret = -ENOTTY;
	}

	return ret;
}
```

From the paper, https://www.usenix.org/system/files/fast24-joshi.pdf 

![image](https://github.com/user-attachments/assets/7ce071b7-f0d0-4f02-a76d-93c32614a75e)

## Enabling `printf` 
Since the version 2.4 `CONFIG_NOLBC` is enabled by default, which include `-nostdlic` flag to gcc. In this case, we get 
```
undefined reference to `__printf_chk'
```
When using printf. 

So to disable this: 
```
./configure --prefix=/home/atr/local/ --use-libc
```

## Misc 
* networking https://github.com/axboe/liburing/wiki/io_uring-and-networking-in-2023 