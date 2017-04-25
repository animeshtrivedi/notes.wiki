## New spark parameters: 
#### Shuffle
```
spark.io.netty.maxDefaultThreads 8 
```
This is set in `SparkTransportConf`

```
spark.crail.shuffle.discard false
```
If set to true, this opens shuffle output streams with discard flags. `CrailBufferedStream` then discards whatever is written to it. 

***

#### Serializer 
```
spark.sql.serializer.exhaustItr true|false
spark.sql.serializer.exhaustCrail true | false
```
These parameter are used to consume data from crail or as from the iterator as fast as possible. This is for benchmarking only. The default for these items is false; 

```
spark.sql.serializer			UnsafeCrailSerializer 
```
To use crail serializer or not. For now it does not do much apart from the right file type casting. 

```
spark.sql.serializer.buffer	        true
spark.sql.deserializer.buffer	        true
spark.sql.serializer.buffer.size	1048576
```
In the serializer, while reading the data if we want to buffer the input data from `CrailMultiStream` or go to the stream every time when there is a read call. If yes (i.e., true) then what should be the buffer size. This buffer is internally maintained in a cache. The same logic about output writing during the shuffle. 

```
spark.crail.shuffle.useBuffering	false
```
This is spark-io specific parameter, which buffers the value from the passed iterator and then classify them separately. This is intended to decouple the classify logic from reading. Of course, when buffering the end-to-end runtime suffers. 


***
#### Input/Output 

When using the AtrFileFormat for input, you can specify some options (a) how many rows should it give to per iterator; (b) what should be the schema; (c) should files be splitable. If files are not splitable then there will be 1 task per file; (d) what is the payload size; (e) what should be the key int range.  

Splitable is `spark.sql.input.AtrFileFormat.splitable` is a spark parameter. Others are DataFrameReader parameter and can be used as 

```
val reader = spark.read.format("org.apache.spark.sql.execution.datasources.atr.AtrFileFormat")
reader.option("schema", "ParquetExample")
.option("inputRows", "1024")
.option("payloadSize", "128")
.option("intRange", Int.MAX)
.load("dummyfile")
```

```
spark.sql.input.PhiFileFormat.inputRows 200000000
spark.sql.input.PhiFileFormat.schema    ParquetExample
spark.sql.input.PhiFileFormat.schema.payloadSize  1024 
spark.sql.input.PhiFileFormat.splitable false
```
***