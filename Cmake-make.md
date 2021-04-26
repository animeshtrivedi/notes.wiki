make DESTDIR=/home/atr/local/ install

CMAKE include non-standard library and include path 

arrow example: https://github.com/animeshtrivedi/benchmarking-arrow/blob/master/cpp/CMakeLists.txt 

## GCC/clang 
```
gcc libiouring_copy.c -I /home/atr/local/include/ -luring -L /home/atr/local/lib/
```
