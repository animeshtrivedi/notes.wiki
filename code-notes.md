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


