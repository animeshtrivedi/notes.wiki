### Kernel compilation 

https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel

```
sudo apt install libncurses-dev gawk flex bison openssl libssl-dev dkms libelf-dev libudev-dev \
libpci-dev libiberty-dev autoconf llvm htop sysstat net-tools 
```
command on fedora looks like: 
```
sudo dnf install ncurses-devel gawk flex bison openssl-devel openssl dkms libgudev-devel \
libpciaccess-devel binutils-devel autoconf llvm elfutils-libelf

sudo dnf install kernel-cross-headers kernel-headers

```
Further utilities: 
```
sudo dnf install cmake autoconf g++ gcc make python3-ninja.noarch libaio-devel \
libslirp-devel pixman-devel numactl 
```

building QEMU: 
```
$ mkdir build && cd ./build 
$ ../configure --target-list=x86_64-softmmu --enable-kvm --enable-linux-aio \
--enable-trace-backends=log --disable-werror --disable-gtk \
--prefix=/home/atr/local/ --enable-slirp --enable-docs --enable-vnc \
--enable-linux-io-uring 
$ make -j 
```
made the images, so far ok, when starting qemu then we get: 
```
qemu-system-x86_64: -net user,hostfwd=tcp::7777-:22: \ 
network backend 'user' is not compiled into this binary
```
You need to enable `--enable-slirp`, https://stackoverflow.com/questions/75641274/network-backend-user-is-not-compiled-into-this-binary and install libslirp-devel. 


 