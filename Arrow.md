## [https://arrow.apache.org/docs/java/](https://arrow.apache.org/docs/java/)

## Notes related to Apache Arrow 

My repo is : https://github.com/animeshtrivedi/ArrowExample

[[code-notes]]

## Round 2 
  * `io.netty.util.internal.PlatformDependent` is used to handle Unsafe transformations. 

### What is the difference between a `Field` and a `MinorType`?
### How values and bitmaps are encoded?
`ValueVector.setInitialCapacity(int value)` this call sets the "value" buffer size, and "Validity" buffer size as value/8.0 - as shown in `BaseValueVector`
```bash
 /* number of bytes for the validity buffer for the given valueCount */
  protected static int getValidityBufferSizeFromCount(final int valueCount) {
    return (int) Math.ceil(valueCount / 8.0);
  }
```


# `ArrowWriter`, `ArrowFileWriter`, and `ArrowStreamWriter` (and associated readers) 
There is an `ArrowWriter` abstract class that is implemented by `ArrowFileWriter` and `ArrowStreamWriter`. I am assuming that File writer can do seek and footer checks, and stream writer is more concerned about the network RPC type data transfer.

The general pattern of work is to 
```bash
this.arrowFileWriter.start

loop{
 this.arrowFileWriter.write()
 this.arrowFileWriter.write()
 ...
 this.arrowFileWriter.write()
}
this.arrowFileWriter.end();
this.arrowFileWriter.close();
```

What is the status of the spark support for Arrow? There is Panda blog : https://arrow.apache.org/blog/2017/07/26/spark-arrow/ from an IBM guy.

### what is the difference between `org.apache.arrow.vector.VectorSchemaRoot` and `org.apache.arrow.vector.types.pojo.Schema`?

```bash
# This derived from the Parquet schema 
this.arrowSchema = new Schema(childrenBuilder.build(), null);
```
then 
```bash
# This takes the schema + root allocator 
this.arrowVectorSchemaRoot = VectorSchemaRoot.create(this.arrowSchema, this.ra);
```
## Parquet and Arrow formats 
The way things are written right now, the Arrow blocks reflect how the parquet was. So, here is how many rowgroup we get from Parquet: 
```bash
Test prep finished, starting the execution now ...
 	 setting up row count as 1441650
 	 setting up row count as 1441650
 	 setting up row count as 1441650
 	 setting up row count as 1441650
 	 setting up row count as 1441650
 	 setting up row count as 1441650
 	 setting up row count as 1441650
 	 setting up row count as 1440100
 	 setting up row count as 1441650
 	 setting up row count as 1441650
 	 setting up row count as 1441650
 	 setting up row count as 1441650
 	 setting up row count as 702149
	 [0] totalRows: 18000399 || ints: 172712190 , long 18000399 , float4 0 , double 206280767 , binary 0 binarySize 0 || runtimeInNS 26408439683 , totalBytesProcessed 2485098088 , bandwidth 0.75 Gbps.
```

Here is how Arrow reader looks like: 
```
Number of arrow block are : 13 who sets these?
	 arrow row count is 1441650
	 arrow row count is 1441650
	 arrow row count is 1441650
	 arrow row count is 1441650
	 arrow row count is 1441650
	 arrow row count is 1441650
	 arrow row count is 1441650
	 arrow row count is 1440100
	 arrow row count is 1441650
	 arrow row count is 1441650
	 arrow row count is 1441650
	 arrow row count is 1441650
	 arrow row count is 702149
	 [0] totalRows: 18000399 || ints: 172712190 , long 18000399 , float4 0 , double 206280767 , binary 0 binarySize 0 || runtimeInNS 4545486155 , totalBytesProcessed 2485098088 , bandwidth 4.37 Gbps.
```

### Best possible split size?
`this.arrowVectorSchemaRoot.setRowCount` -> takes an integer, so that means I cannot save 100 billion rows in a single block. So how do I know what is the best possible split size? 
