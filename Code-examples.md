```scala
scala> // Takes around 1.5 seconds
scala> sql("SELECT * FROM range(1000000)").orderBy(rand()).count()
res0: Long = 1000000
```

```R
> # Takes around 1.5 seconds
> count(orderBy(sql("SELECT * FROM range(1000000)"), rand()))
[1] 1e+06
```

```scala
scala> // Takes around 0.2 seconds
scala> sql("SELECT * FROM range(1000000)").collect()
```

```R
> // Takes around around 8 seconds
> collect(sql("SELECT * FROM range(1000000)"))
```


```scala
scala> // Takes around 0.1 seconds
scala> val ds = sql("SELECT * FROM range(1000000)").as[Long]
scala> ds.mapPartitions( iter => Iterator(iter.sum)).count()
```

```

```