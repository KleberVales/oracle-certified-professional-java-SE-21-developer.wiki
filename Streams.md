## What is Streams
- The Streams process flow is divided into three parts
1. Stream Creation (Source)\
  It is the starting point. It can be created from a Collection, Array, Stream.of(), files, among others.

2. Intermediate Operations\
  These are transformations that do not execute immediately. They build a pipeline and return a new stream. They are lazy, meaning they will only be executed when there is a terminal operation.

  * filter()
  * map()
  * flatMap()
  * distinct()
  * sorted()
  * peek()
  * limit()
  * skip()

3. Terminal Operations
  These are the ones that execute the stream. After a terminal operation is called, the stream is consumed and cannot be reused.

  * forEach()
  * count()
  * collect()
  * reduce()
  * min() / max()
  * findFirst() / findAny()
  * allMatch(), anyMatch(), noneMatch()

## Returning an Optional
## Using Streams
## Working with Primitive Streams
## Working with Advanced Stream Pipeline
Concepts