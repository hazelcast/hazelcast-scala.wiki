Hazelcast provides distributed compute through the `IExecutorService`.

The Scala API extends the functionality with just two methods, `submit` and `submitInstanceAware`, the latter provides access to the local `HazelcastInstance`, and both return Scala `Future`s per member.

A task submission is implemented as a lambda and can be submitted either to a single member or to multiple members, e.g. this will submit the `2 + 2` computation to a single arbitrary member of the cluster:
```scala
val exec = hz.getExecutorService("distributed-threadpool")
val result: Future[Int] = exec.submit(ToOne) {
  2 + 2
}
result.foreach(println)
```
We can also submit to the member that holds a given key, to ensure data locality:
```scala
val key = "abc"
val result = exec.submitInstanceAware(ToKeyOwner(key)) { hz =>
  val numbers = hz.getMap[String, Int]("numberMap")
  val num = numbers.get(key)
  num + 42
}
result.onComplete {
  case Success(result) => println(result)
  case Failure(e) => e.printStackTrace()
}
```

See the page on [[User context]] for access to local member objects.