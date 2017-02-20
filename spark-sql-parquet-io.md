## Parquet on NVMe and 100Gps 
In this blog post we explore the performance of the Parquet file format. Parquet (https://parquet.apache.org/) is a popular, standard, and open-source format to store columnar data sets. It is supported our-of-the-box by Spark where it is used widely by many developers. Other data formats of interest might include plaintext, CVS, or JSON. However, these formats include various amount of overheads in data storage efficiency. In this blog we focus on Parquet/HDFS with Spark on a high-performance cluster.

The following table summarizes our results.  


### Context and Setup 

In a recent Spark Summit talk, Matei Zaharia sketches a target hardware configuration which Spark targets. He points out that recent optimizations in Spark are focused on optimizing its performance for 100-1000 MB/sec storage and 10 Gbps networking speeds, which are fairly standard configuration one can find in today's cloud environment. However, in our research, we went a step further and asked how does these optimization perform on hardware of tomorrow which can provide 1000-10,000 MB/sec storage and 100+ Gbps networking bandwidth (more than 10x improvement over today's hardware) with ultra low device access latency? A natural question would be to answer does my workload experience similar performance gains as the hardware? 

For this experiment we choose Spark/SQL framework. SQL is one of the most important workloads and it has received a lot of development effort between 1.6v and 2.0v development cycle of Spark. Spark/SQL takes parquet data stored in columnar data format on HDFS as input, processes the data, and writes it out again as parquet data. For this blog, we are focusing on the input and output part of the system, leaving the processing part for a future post. 

The specific cluster configuration used for the experiments in this blog:

Cluster
128 node OpenPower cluster
Node configuration
CPU: 2x OpenPOWER Power8 10-core @2.9Ghz
DRAM: 512GB DDR4
Storage: 4x Huawei ES3600P V3 1.2TB NVMe SSD
Network: 100Gbit/s Ethernet Mellanox ConnectX-4 EN (RoCE)
Software
Ubuntu 16.04 with Linux kernel version 4.4.0-31
Spark 2.0.0
Crail 1.0 (Crail only used during shuffle, input/output is on HDFS)


### Past: Parquet on disk and 1 Gbps 

**TakeAway:**

### Present: Parquet on SSDs and 10 Gbps 

**TakeAway:**

### Future: Parquet on NVMe and 100 Gbps 

**TakeAway:**

### Summary 