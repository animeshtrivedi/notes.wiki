## Misc notes about spark/API 

### How to specify schema manually 
You can specify the schema of a parquet file using:

```
val sch = new StructType().add("randInt", IntegerType).add("randLong", LongType).add("randDouble", DoubleType).add("randFloat", FloatType).add("randString", StringType)

val ds = spark.read.schema(sch).parquet("file")
```

This stops spark from scheduling an extra job/per parquet file to find its schema. When to launch job is controller by `spark.sql.sources.parallelPartitionDiscovery.threshold`. If number of files are more than the threshold (default: 32) then a new job is launched otherwise the spark driver handles the enumeration. 