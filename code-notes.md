There are a bunch of Writers all coming down from 
```java
public interface BaseWriter extends AutoCloseable, Positionable 
```
How do I use them? 
***

`ArrowBlock` does not have much in its definition: 
```java
public class ArrowBlock implements FBSerializable {

  private final long offset;
  private final int metadataLength;
  private final long bodyLength;
```
*** 
`ArrowReader` is also a dictionary provider which is then implemented by `ArrowFileReader` and `ArrowStreamReader`

```java
public abstract class 
ArrowReader<T extends ReadChannel> 
implements DictionaryProvider, AutoCloseable 
```
***
`VectorSchemaRoot` is where all the schema and buffering related objected are acquired. 

***

