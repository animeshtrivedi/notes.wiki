# libnvme 
  * github https://github.com/linux-nvme/libnvme 
  * API page: https://libnvme.readthedocs.io/en/latest/api.html 

## fresh install libnvme 

```
git clone git@github.com:linux-nvme/libnvme.git
cd libnvme
meson setup --prefix=/home/$USER/local/ .build
meson install -C .build 
```
