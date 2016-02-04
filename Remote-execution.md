Hazelcast normally requires all class files to be shared between cluster and clients, due to the nature of the JVM, which is a compiled environment. However, this can sometimes be a little cumbersome, particularly during development, which requires redeploy of bytecode and restart of cluster, when testing clients.

The Scala API has a collection of serializers that will also serialize the bytecode (class file contents) along with the instance when submitting closures to a cluster:
```scala
serialization.RemoteExecutionSerializers.register(conf.getSerializationConfig)
```
All cluster members, and clients wishing to enable this, must register the serializers for this to work.

It will allow execution of closures from a client in a cluster that does not already have the code on its classpath.
