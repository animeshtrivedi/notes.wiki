- Since SQL serialization is always (int, binary) - why not write them separately in two different files. You have to read them in sync but that should be ok. that eliminates these 4 bytes reads and ints. 

- for a zero-copy SQL serializer we can then just copy the data from the binary file and materialize only 'int' bytes read from the metadata file. 

- rdma local memory copy when the node is local - holding up the performance with multi-cores? In the network mode these things will be posted async? Or don't they? 