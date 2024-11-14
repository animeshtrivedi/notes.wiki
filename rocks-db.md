# RocksDB notes
## Bookmarks 
  * https://github.com/stonet-research/storage-systems-wiki-reading-list/wiki/RocksDB-notes
  * https://github.com/facebook/rocksdb  

## 2024-12 
building rocksdb from src  

```
sudo apt install autoconf automake libgflags-dev libtool autoconf-archive m4
sudo apt install libsnappy-dev zlib1g-dev libbz2-dev liblz4-dev libzstd-dev
git tag 
git checkout v9.4.7 
#DEBUG_LEVEL=0 ROCKSDB_PLUGINS="s2fs" USE_RTTI=1 PREFIX=/home/$USER/local/ DISABLE_JEMALLOC=1 DISABLE_WARNING_AS_ERROR=1 make -j4 db_bench install
DEBUG_LEVEL=0 USE_RTTI=1 PREFIX=/home/$USER/local/ DISABLE_JEMALLOC=1 DISABLE_WARNING_AS_ERROR=1 make -j32 db_bench install
```

## Old 

So there is class DB which is the virtual class implementing the database, and one single implementation DBImpl and many wrapper. It is a very large class to make sense out of the blue for now. 

### (old) Performance links 
  * https://nni.readthedocs.io/en/stable/TrialExample/RocksdbExamples.html
  * https://rocksdb.org/blog/2019/08/15/unordered-write.html (there is rocksdb blog) 
  * https://research.fb.com/wp-content/uploads/2020/02/Characterizing-Modeling-and-Benchmarking-RocksDB-Key-Value-Workloads-at-Facebook-v2.pdf 
  * Main man page: https://github.com/facebook/rocksdb/wiki/Benchmarking-tools 
  * Contains useful information to debug JNI bridge - https://github.com/facebook/rocksdb/wiki/JNI-Debugging 