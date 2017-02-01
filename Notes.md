## Misc notes about spark and API 

### How to specify schema manually 
You can specify the schema of a parquet file using:

```scala
val sch = new StructType()
.add("randInt", IntegerType)
.add("randLong", LongType)
.add("randDouble", DoubleType)
.add("randFloat", FloatType)
.add("randString", StringType)

val ds = spark.read.schema(sch).parquet("file")
```

This stops spark from scheduling an extra job/per parquet file to find its schema. When to launch job is controller by `spark.sql.sources.parallelPartitionDiscovery.threshold`. If number of files are more than the threshold (default: 32) then a new job is launched otherwise the spark driver handles the enumeration. 

#### Sorting pipeline 
Here is the call stack of who calls [sorting](https://github.com/animeshtrivedi/notes/wiki/Call-stacks#who-call-unsafeinmemorysortergetsorteriterator) and who consumes the [iterator](https://github.com/animeshtrivedi/notes/wiki/Call-stacks#who-consumes-the-sortediterator-from-the-unsafeinmemorysorter). 

The sorter is then wrapper into an `AbstractScalaRowIterator` by `UnsafeExternalRow` sorter in `public Iterator<UnsafeRow> sort() throws IOException` function. This is the iterator which is consumed by the join. 


#### Where the write-out happens in the join 
In File write out is done in `FileFormatWriter` class where the `execute` function consumes items produced by the join iterator. 

In this `FileFormatWriter` the first hasNext() trigger the backward calls to fetch data over the network, sort them, and prepare the join iterator. Hence the time for this iterator is total time of the task. Here is an example line : 

```
INFO FileFormatWriter:  THE JOIN TOOK : 5306200 usec [1st: 3187147  + 2119052 usec ] processed 800534
```
#### Trigger Broadcast-Hash Join 
(need to be verified) http://stackoverflow.com/questions/37487318/spark-sql-broadcast-hash-join

```scala
import org.apache.spark.sql.functions.broadcast

val smallDF: DataFrame = ???
val largeDF: DataFrame = ???

largeDF.join(broadcast(smallDF), Seq("foo"))
```
Also smallDF.join(largeDF) does not do a broadcast hash join, but largeDF.join(smallDF) does.

#### Where is the data source generated 

It is generated at the driver. So check its logs. 