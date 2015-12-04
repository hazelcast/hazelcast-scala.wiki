User context is a feature of Hazelcast that allows you to access arbitrary member-local objects e.g. when executing remote tasks.

In hazelcast-scala it's available on `Config` and `HazelcastInstance` and is a type-safe wrapper around the `ConcurrentMap` interface that the main API provides.

This example defines a typed key for a legacy JDBC DataSource:
```scala
object LegacyDB extends UserContext.Key[DataSource]

val dataSource: DataSource = _ // <- Real data source goes here
conf.userCtx(LegacyDB) = dataSource
```
When [[submitting a task | Executor service]] to an `IExecutorService`, the data source can be retrieved like this:
```scala
val exec: IExecutorService = _
exec.submitInstanceAware(ToKeyOwner("hello")) { hz =>
  val dataSource = hz.userCtx(LegacyDB)
}
```
