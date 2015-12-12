## SQL-like
Hazelcast has a SQL-like predicate (`SqlPredicate`) for writing WHERE-like filter statements. In hazelcast-scala, it's provided through a `StringContext` macro, which is compile-time checked (provided no substitution arguments are used).
```scala
val result = imap.values(where"active AND ( age > 20 OR salary < 60000 )")
```

## PredicateBuilder
Similarly, the `PredicateBuilder`/`EntryObject` can be used like this:
```scala
val result = imap.values(where("active") is true && (where("age") > 20 || where("salary") < 60000))
```
Using the two built-in predicate implementations above will improve queries when indexing is used (on one or more of the fields queried, of course).