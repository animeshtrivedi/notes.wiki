## Notes related to Apache Arrow 

My repo is : https://github.com/animeshtrivedi/ArrowExample

[[code-notes]]

## Round 2 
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

