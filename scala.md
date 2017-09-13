#### How to increase the JVM heap size for a scala experiment 
```
 ./bin/scala  -J-Xmx128g
```

#### What is the difference between `Some` and `Option`
https://stackoverflow.com/questions/22908662/difference-between-optionvalue-and-somevalue

`Option(x)` is basically just saying `if (x != null) Some(x) else None`
