Hazelcast requires all class files to be shared between cluster members and clients, due to the nature of the JVM, which is a compiled environment. However, this is often cumbersome, particularly during development, since it requires redeploy of class files and cluster restart.

However, using the `-Yrepl-outdir` feature of the Scala REPL in combination with the serializers defined in `RemoteExecutionSerializers`, we can execute arbitrary code from the REPL to a running Hazelcast cluster.

To enable this, all cluster members (and any clients) must register the remote serializers, like this:

```scala
serialization.RemoteExecutionSerializers.register(conf.getSerializationConfig)
```

Then it's simply a matter of invoking the REPL with `-Yrepl-outdir` and also making sure the same directory is on the classpath, something like this:
```bash
OUTDIR=$TEMP/hazelcast-scala_repl-classes/$(date +"%s")
mkdir -p $OUTDIR
CP="$OUTDIR:<other jars>"
scala -cp $CP -Yrepl-outdir $OUTDIR
```
