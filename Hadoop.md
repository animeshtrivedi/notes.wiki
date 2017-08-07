### DISCARDABLE MEMORY AND MATERIALIZED QUERIES
https://hortonworks.com/blog/dmmq/

### DISCARDABLE DISTRIBUTED MEMORY: SUPPORTING MEMORY STORAGE IN HDFS
https://hortonworks.com/blog/ddm/


### Misc. notes about Hadoop 

#### How to see block distribution 

In crail 

```
./bin/crail fsck -t getLocations -f /sql/parquet-100m/part-00002-fc266a6a-663b-4ece-a2c8-453d54f784b9.parquet -y 0 -l 1280255769
```

In HDFS
```
./bin/hdfs fsck /sql/parquet-100m/part-00000-505ae4a0-0f0a-4210-a27c-bd854d95787e.parquet -files -blocks -locations
```

