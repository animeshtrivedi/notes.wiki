### setting up non-standard include path 
in bashrc 
```
export CPATH=:/home/atr/local/include/:
C_INCLUDE_PATH
CPLUS_INCLUDE_PATH
OBJC_INCLUDE_PATH 
```
https://gcc.gnu.org/onlinedocs/gcc/Environment-Variables.html

### Giving install path to make 
```bash
make DESTDIR=/home/atr/local/ install
```

CMAKE include non-standard library and include path 

arrow example: https://github.com/animeshtrivedi/benchmarking-arrow/blob/master/cpp/CMakeLists.txt 

## GCC/clang 
```
gcc libiouring_copy.c -I /home/atr/local/include/ -luring -L /home/atr/local/lib/
```
