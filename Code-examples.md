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
scala> val ds = (1L to 100000L).toDS
scala> // Takes around 0.8 seconds
scala> ds.mapPartitions(iter => Iterator(iter.map(_.toLong).sum)).count()
```

```r
> df <- createDataFrame(lapply(seq(100000), function(e) list(value=e)))
> // Takes around 10 seconds
> count(dapply(df, function(x) { data.frame(value = sum(x$value)) }, schema(df)))
```