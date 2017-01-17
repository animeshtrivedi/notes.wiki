## Spark task/RDD locality and scheduling 

### Problem 

These are notes from locality investigation into Spark job scheduling on crail. The key problem is Spark does not schedule job where the data was stored in crail. 

### Solution 

The key issue is the hostname. Crail runs on `10.0.40.XX` network hostnames whereas YARN and Spark use flexXX hostnames. Hence, even though it is the same physical machine that the Spark Scheduler and locality calculation try to match, they fail - and the job is marked for RACK_LOCAL configuration. In RACK_LOCAL, tasks get scheduled as first-come-first-server basis. 

### Details notes how the locality information flows in the system

