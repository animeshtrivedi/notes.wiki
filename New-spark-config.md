## New spark parameters: 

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

```
spark.sql.input.AtrFileFormat.inputRows	10000000
spark.sql.input.AtrFileFormat.schema	ParquetExample
spark.sql.input.AtrFileFormat.schema.payloadSize 1024
spark.sql.input.AtrFileFormat.splitable	true
```
When using the AtrFileFormat for input (a) how many rows should it give to per iterator; (b) what should be the schema; (c) should files be splitable. If files are not splitable then there will be 1 task per file.

There is new `spark.sql.input.AtrFileFormat.schema.payloadSize` payloadSize parameter to control how much payload size should be. Default is 1024. 

```
spark.crail.shuffle.discard false
```
If set to true, this opens shuffle output streams with discard flags. `CrailBufferedStream` then discards whatever is written to it. 