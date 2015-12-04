# Configuration
The Scala API for Hazelcast adds just a few implicit methods to the `Config` and `ClientConfig` classes.

## Properties

Most of the System properties have been made into type-safe method calls, which use `scala.concurrent.duration.Duration` for time related properties and `com.hazelcast.memory.MemorySize` for memory related properties. The latter also has an implicit DSL for `Int`, so it can be written inline.

E.g. to set the `hazelcast.socket.receive.buffer.size` property, you don't need to know the expected unit (kilobytes), but can instead set it explicitly, like this:
```scala
conf.setSocketReceiveBufferSize(1.megabytes)
```
Same with `hazelcast.partition.migration.timeout`, you provide the unit explicitly:
```scala
conf.setPartitionMigrationTimeout(5.minutes)
```

## Instance

Once the configuration is complete, call either `newInstance()` or `getInstance()` for named instances:
```scala
val hz = conf.newInstance()
```
Or for `ClientConfig`:
```scala
val client = conf.newClient()
```
