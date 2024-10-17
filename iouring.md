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