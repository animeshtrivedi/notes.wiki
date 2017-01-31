#### Parquet row group size 

http://ingest.tips/2015/01/31/parquet-row-group-size/

You can control row group size by setting `parquet.block.size`, in bytes (default: 128MB). Parquet buffers data in its final encoded and compressed form, which uses less memory and means that the amount of buffered data is the same as the row group size on disk[1]. That makes the row group size the most important setting. It controls both:

The amount of memory consumed for each open Parquet file, and
The layout of column data on disk
The row group setting is a trade-off between these two. It is generally better to organize data into larger contiguous column chunks to get better I/O performance, but this comes at the cost of using more memory.
