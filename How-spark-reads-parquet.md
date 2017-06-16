### What are Spark's config for parquet files 
https://github.com/animeshtrivedi/notes/wiki/Parquet

see "Parquet options in Spark"

### How Spark reads parquet files. 

Executor's log that is reading `<int, byte[1024]>` schema, with 100 rows distributed over 10 files in `small.parquet`. 

 * `17/06/15 15:47:59 2891 INFO ParquetFileReader: Initiating action with parallelism: 5`<p>This should be increased to some sensible value</p>

### Example of Spark parquet benchmark
https://github.com/apache/spark/blob/master/sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/parquet/ParquetReadBenchmark.scala
