Notes taken on 5.12 kernel 
## Unresolved 
  * [Resolved] full path expansion of the kernel symbols. It use to be there, now it just shows the binary file location. Not the source file location where the symbol comes from. Somehow I remember -P use to do that. 

```
atr@node1:/home/atr/4tb/file-io$ sudo perf kallsyms -v pick_next_entity  
/proc/{kallsyms,modules} inconsistency while looking for "[bpf]" module!
/proc/{kallsyms,modules} inconsistency while looking for "[bpf]" module!
/proc/{kallsyms,modules} inconsistency while looking for "[bpf]" module!
/proc/{kallsyms,modules} inconsistency while looking for "[bpf]" module!
/proc/{kallsyms,modules} inconsistency while looking for "[bpf]" module!
/proc/{kallsyms,modules} inconsistency while looking for "[bpf]" module!
/proc/{kallsyms,modules} inconsistency while looking for "[bpf]" module!
/proc/{kallsyms,modules} inconsistency while looking for "[bpf]" module!
pick_next_entity: [kernel] [kernel.kallsyms] 0xffffffffbd0e0fb0-0xffffffffbd0e1100 (0xffffffffbd0e0fb0-0xffffffffbd0e1100)
atr@node1:/home/atr/4tb/file-io$ 
```
See:   https://github.com/iovisor/bcc/issues/2872 

## Perf resources
  * https://perf.wiki.kernel.org/index.php/Main_Page  
  * https://www.brendangregg.com/perf.html
  * For the currently running kernel code, build `perf` from ./tools/perf/ and then make 
  * [not tested] compiling from ubuntu sources: https://gist.github.com/joaomlneto/46f82b1f0ed5b4b0a6d0b3ec2ff4d0a5  
  * http://www.linux-kongress.org/2010/slides/lk2010-perf-acme.pdf
  * understanding perf output: https://stackoverflow.com/questions/27742462/understanding-linux-perf-report-output 

Further setup when symbols are not found: https://stackoverflow.com/questions/10933408/how-can-i-get-perf-to-find-symbols-in-my-program
```
1. compile the code with -g 
2. record -g dwarf -F 97 /path/to/my/program
3. echo 0 > /proc/sys/kernel/kptr_restrict
```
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

### Generating full path symbols 

sort on based on the srcline and then it generates the complete kernel source path. 

```
sudo perf report --vmlinux /usr/src/linux/vmlinux -n -m --stdio --full-source-path --source -s symbol,srcline
```

Example: 
```
# To display the perf.data header info, please use --header/--header-only options.
#
#
# Total Lost Samples: 0
#
# Samples: 52K of event 'instructions'
# Event count (approx.): 3364033240
#
# Overhead       Samples  Symbol                                       Source:Line                                                                                         IPC   [IPC Coverage]
# ........  ............  ...........................................  ..................................................................................................  ....................
#
     2.18%           930  [k] fscrypt_match_name                       /mnt/sdb/atr/src/linux/fs/crypto/fname.c:488                                                        -      -            
     2.06%           854  [k] fscrypt_match_name                       /mnt/sdb/atr/src/linux/fs/crypto/fname.c:505                                                        -      -            
     1.40%           886  [k] _raw_spin_lock                           /mnt/sdb/atr/src/linux/./arch/x86/include/asm/atomic.h:202                                          -      -            
     1.27%           552  [k] __ext4_check_dir_entry                   /mnt/sdb/atr/src/linux/fs/ext4/dir.c:108                                                            -      -            
     0.98%           429  [k] ext4_find_dest_de                        /mnt/sdb/atr/src/linux/fs/ext4/namei.c:1948                                                         -      -            
     0.88%           394  [k] __ext4_check_dir_entry                   /mnt/sdb/atr/src/linux/fs/ext4/dir.c:71                                                             -      -            
     0.78%           321  [k] ext4_search_dir                          /mnt/sdb/atr/src/linux/fs/ext4/namei.c:1394                                                         -      -            
     0.77%           452  [k] update_nohz_stats                        /mnt/sdb/atr/src/linux/kernel/sched/fair.c:8362                                                     -      -            
     0.72%           493  [k] jbd2_journal_write_revoke_records        /mnt/sdb/atr/src/linux/fs/jbd2/revoke.c:549                                                         -      -            
     0.70%           497  [k] _raw_spin_lock_irqsave                   /mnt/sdb/atr/src/linux/./arch/x86/include/asm/atomic.h:202                                          -      -            
     0.70%           517  [k] read_tsc                                 /mnt/sdb/atr/src/linux/./arch/x86/include/asm/msr.h:234                                             -      -            
     0.55%           385  [k] native_sched_clock                       /mnt/sdb/atr/src/linux/./arch/x86/include/asm/msr.h:205                                             -      -            
     0.53%           224  [k] memcmp                                   /mnt/sdb/atr/src/linux/lib/string.c:938                                                             -      -            
     0.52%           223  [k] fscrypt_match_name                       /mnt/sdb/atr/src/linux/fs/crypto/fname.c:493                                                        -      -            
     0.50%           215  [k] ext4_find_dest_de                        /mnt/sdb/atr/src/linux/fs/ext4/namei.c:1955                                                         -      -            
     0.46%           305  [k] __switch_to_asm                          /mnt/sdb/atr/src/linux/arch/x86/entry/entry_64.S:253                                                -      -            
     0.45%           191  [k] fscrypt_match_name                       /mnt/sdb/atr/src/linux/./include/linux/fortify-string.h:235                                         -      -            
     0.44%           300  [k] jbd2_clear_buffer_revoked_flags          /mnt/sdb/atr/src/linux/fs/jbd2/revoke.c:494                                                         -      -            
     0.44%           187  [k] ext4_find_dest_de                        /mnt/sdb/atr/src/linux/fs/ext4/namei.c:1375                                                         -      -            
     0.39%           159  [k] ext4_search_dir                          /mnt/sdb/atr/src/linux/fs/ext4/namei.c:1360                                                         -      -            
     0.37%           229  [k] _raw_read_lock                           /mnt/sdb/atr/src/linux/./include/asm-generic/qrwlock.h:79                                           -      -            
     0.35%           150  [k] __ext4_check_dir_entry                   /mnt/sdb/atr/src/linux/fs/ext4/dir.c:88                                                             -      -            
     0.35%           146  [k] __ext4_check_dir_entry                   /mnt/sdb/atr/src/linux/fs/ext4/dir.c:77                                                             -      -            
     0.34%           304  [k] menu_select                              /mnt/sdb/atr/src/linux/drivers/cpuidle/governors/menu.c:236                                         -      -            
     0.33%           142  [k] fscrypt_match_name                       /mnt/sdb/atr/src/linux/fs/crypto/fname.c:496                                                        -      -            

```
