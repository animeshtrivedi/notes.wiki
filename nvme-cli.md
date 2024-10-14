# Code commentary on `nvme-cli` 
  * https://github.com/linux-nvme/nvme-cli 
  * nvme: https://github.com/linux-nvme/nvme-cli/blob/master/nvme.c  
  * FDP, https://github.com/linux-nvme/nvme-cli/tree/master/plugins/fdp 

## fresh installation 
```
git clone https://github.com/linux-nvme/nvme-cli.git 
cd nvme-cli 
meson setup --prefix=/home/$USER/local/ .build
meson install -C .build 
```
use the built-in fallback mode 
```
meson setup --prefix=/home/$USER/local/ --force-fallback-for=libnvme .build
```

in case libnvme is missing then give the path to its installation location. Find from 
```
ld -lnvme --verbose | grep nvme
attempt to open /usr/local/lib/x86_64-linux-gnu/libnvme.so failed
attempt to open /usr/local/lib/x86_64-linux-gnu/libnvme.a failed
attempt to open /lib/x86_64-linux-gnu/libnvme.so succeeded
/lib/x86_64-linux-gnu/libnvme.so
[...]
```

`libnvme` installs in `/home/atr/local/lib/x86_64-linux-gnu/pkgconfig` so add it to `$PKG_CONFIG_PATH`. 

```
meson setup --wrap-mode nofallback --prefix=/home/atr/local/ .build 
# or 
meson setup --wrap-mode nofallback --prefix=/usr/lib/x86_64-linux-gnu/ .build 
```
Pay attention that it could be the case of version mis-matching 
```
Dependency libnvme found: NO found 1.8 but need: '>=1.10'
Found CMake: /usr/bin/cmake (3.28.3)
Run-time dependency libnvme found: NO (tried pkgconfig and cmake)
```

```
meson compile -C .build 
meson install -C .build 
```

## where is I/O send management 
https://github.com/linux-nvme/nvme-cli/blob/master/nvme.c#L2068

```C
static int io_mgmt_send(int argc, char **argv, struct command *cmd, struct plugin *plugin)
{
}
```
In the specification there is only one `send` and `recv` for FDP. (`7.4` and `7.3`). 

https://github.com/linux-nvme/nvme-cli/blob/master/plugins/fdp/fdp.c#L444 
```C
static int fdp_set_events(int argc, char **argv, struct command *cmd, struct plugin *plugin)
{
}
```

## 
