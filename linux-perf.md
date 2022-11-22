Notes taken on 5.12 kernel 
## Unresolved 
  * full path expansion of the kernel symbols. It use to be there, now it just shows the binary file location. Not the source file location where the symbol comes from. Somehow I remember -P use to do that. 
  
## Perf resources 
  * For the currently running kernel code, build `perf` from ./tools/perf/ and then make 

## Setup 
Link the source code to `/usr/src/linux`, also it takes the vmlinux file there. 

## Recording the instructions 
```
sudo perf record -e instructions -a -F 99 -g -v --vmlinux /usr/src/linux/vmlinux -n -- ./perf-file-creat-test /mnt/sdb/atr/file-io/ 10000
```

  * -n stopped it from sampling, with -F 99 frequency, hence, no samples 
  * Now the profile has all cumulative symbols with -g 

Remove the call graph information, and the individual symbols are there: 
```
sudo perf record -e instructions -a -v --vmlinux /usr/src/linux/vmlinux -- ./perf-file-creat-test /mnt/sdb/atr/file-io/ 10000
```
Remove the call graph, and use --stdio interface, there it is more intuitively to see how things are cumulative 

### Report 
```
sudo perf report -k /usr/src/linux/vmlinux -n -m --demangle-kernel --full-source-path --source --stdio
```

### Annotation (somehow ugly!) 

This shows the annotated code, a bit 
```
sudo perf annotate -k /usr/src/linux/vmlinux -n -m  --source --stdio
```
