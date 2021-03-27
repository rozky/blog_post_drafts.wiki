## Collections

## Java

```java
ArrayBlockingQueue
```

### Guava

```java
// A non-blocking queue which automatically evicts elements from the head of the queue 
// when attempting to add new elements onto the queue and it is full.
Integer maxSize = 1000;
EvictingQueue.create(maxSize)
```