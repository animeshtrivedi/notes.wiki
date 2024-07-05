## Kernel/QEMU compilation 

https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel

```
sudo apt install libncurses-dev gawk flex bison openssl libssl-dev dkms libelf-dev libudev-dev \
libpci-dev libiberty-dev autoconf llvm htop sysstat net-tools autoconf automake 
```
command on fedora looks like: 
```
sudo dnf install ncurses-devel gawk flex bison openssl-devel openssl dkms libgudev-devel \
libpciaccess-devel binutils-devel autoconf llvm elfutils-libelf autoconf automake 

sudo dnf install kernel-cross-headers kernel-headers

```
Further utilities: 
```
sudo dnf install cmake autoconf g++ gcc make python3-ninja.noarch libaio-devel \
libslirp-devel pixman-devel numactl libtool autoconf automake 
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

After this the QEMU setup works out of the box. No issues there. 

## nvme tool chain setup 
meson building tool: https://mesonbuild.com/Commands.html

```
meson setup --prefix=/home/atr/local/ .build
```

Linking to a non-standard path issue 
```
atr@cordova:~/src/nvme-cli$ meson setup --debug  .build
The Meson build system
Version: 1.4.1
Source dir: /home/atr/src/nvme-cli
Build dir: /home/atr/src/nvme-cli/.build
Build type: native build
Project name: nvme-cli
Project version: 2.9.1
C compiler for the host machine: cc (gcc 14.1.1 "cc (GCC) 14.1.1 20240701 (Red Hat 14.1.1-7)")
C linker for the host machine: cc ld.bfd 2.41-37
Host machine cpu family: x86_64
Host machine cpu: x86_64
Found pkg-config: YES (/usr/bin/pkg-config) 2.1.1
Found CMake: /usr/bin/cmake (3.28.2)
Run-time dependency libnvme found: NO (tried pkgconfig and cmake)
Not looking for a fallback subproject for the dependency libnvme because:
Use of fallback dependencies is disabled.

meson.build:51:14: ERROR: Dependency 'libnvme' is required but not found.

A full log can be found at /home/atr/src/nvme-cli/.build/meson-logs/meson-log.txt
```

### Where is linker searching 
```
ld -lzlib --verbose
```
for others, meson and cmake, if you dont want to modify the make file, then put the path in the $LIBRARY_PATH 

Furthermore, Fedora have `lib64` variant in the library path, so the new bashrc looks like: 
```
export TERM=xterm-color
export GO_HOME=/home/atr/src/go/
export JAVA_HOME=/home/atr/sw/jdk1.8.0_221/
export PATH=$GO_HOME/bin:$JAVA_HOME/bin/:/home/atr/local/bin/:$PATH
export LD_LIBRARY_PATH=/home/atr/local/lib/:/home/atr/local/usr/local/lib/:/home/atr/local/lib64/:$LD_LIBRARY_PATH
export LIBRARY_PATH=/home/atr/local/lib/:/home/atr/local/usr/local/lib/:/home/atr/local/lib64/:$LD_LIBRARY_PATH
export CPATH=:/home/atr/local/include/:/home/atr/local/usr/local/include/:
export PKG_CONFIG_PATH=/home/atr/local/usr/local/lib/pkgconfig/:/home/atr/local/lib/pkgconfig:/home/atr/local/lib64/pkgconfig/:$PKG_CONFIG_PATH
```

with that, to compile and setup `nvme-cli` package: 
```
meson setup --wrap-mode nofallback --prefix=/home/atr/local/ .build
meson compile -C .build
meson install -C .build
```

## Running RocksDB 

 