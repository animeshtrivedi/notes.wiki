### How does spark calculate the partition size of your job (e.g. Parquet read) 

Here is the calculation : https://github.com/apache/spark/blob/master/sql/core/src/main/scala/org/apache/spark/sql/execution/DataSourceScanExec.scala#L470

It boils down to : 
```
Min(defaultMinSplitSize (128MB, `spark.sql.files.maxPartitionBytes`,
    Max(openCostInByte(8MB, `spark.sql.files.openCostInBytes`,
        totalSize/defaultParallelism)
)
```
Total size is calculated as : 
```
val totalSize = selectedPartitions.flatMap(_.files.map(_.getLen + openCostInBytes)).sum
```
which essentially calculates the total size of input source as : foreach file in your source, the cost of opening a file (think of if it takes 1 sec to open a file, how much data can we read in that second?) plus the size of the file itself. So lets say if there are 10 files in your source, each with 10MB size, and the cost of opening a file 4MB (default in Spark). So the total size would be : 
```
((10 files * 10 MB) + (10 files * 4 MB)) = 140 MB
```

and if there are 10 nodes with 8 core each in your spark cluster, then each core will handle approx 140/80 = 1.75 MB of data. So your partition size becomes :
```
Min (128MB, Max(4MB, 1.75MB)) = 4MB
```

Hence when you import your data, spark will create 140MB/4MB = 35 tasks. 