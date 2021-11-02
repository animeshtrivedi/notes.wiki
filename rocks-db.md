### RocksDB code notes 

So there is class DB which is the virtual class implementing the database, and one single implementation DBImpl and many wrapper. It is a very large class to make sense out of the blue for now. 

### (old) Performance links 
  * https://nni.readthedocs.io/en/stable/TrialExample/RocksdbExamples.html
  * https://rocksdb.org/blog/2019/08/15/unordered-write.html (there is rocksdb blog) 
  * https://research.fb.com/wp-content/uploads/2020/02/Characterizing-Modeling-and-Benchmarking-RocksDB-Key-Value-Workloads-at-Facebook-v2.pdf 
  * Main man page: https://github.com/facebook/rocksdb/wiki/Benchmarking-tools 
  * Contains useful information to debug JNI bridge - https://github.com/facebook/rocksdb/wiki/JNI-Debugging 