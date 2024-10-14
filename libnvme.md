# libnvme 
  * github https://github.com/linux-nvme/libnvme 
  * API page: https://libnvme.readthedocs.io/en/latest/api.html 

## fresh install libnvme 

```
git clone git@github.com:linux-nvme/libnvme.git
cd libnvme
meson setup --prefix=/home/$USER/local/ .build
meson compile -C .build 
meson install -C .build 
```

`libnvme` installs in `/home/$USER/local/lib/x86_64-linux-gnu/pkgconfig` so add it to `$PKG_CONFIG_PATH`
