## Why?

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
> # Takes around around 8 seconds
> collect(sql("SELECT * FROM range(1000000)"))
```


```scala
scala> val ds = (1L to 100000L).toDS
scala> // Takes around 0.8 seconds
scala> ds.mapPartitions(iter => Iterator(iter.map(_.toLong).sum)).count()
```

```r
> df <- createDataFrame(lapply(seq(100000), function(e) list(value=e)))
> # Takes around 10 seconds
> count(dapply(df, function(x) { data.frame(value = sum(x$value)) }, schema(df)))
```

## createDataFrame

```r
> class(mtcars)
[1] "data.frame"
> # Create Spark DataFrame from R DataFrame
> createDataFrame(mtcars)
SparkDataFrame[mpg:double, cyl:double, disp:double, hp:double, drat:double, wt:double, qsec:double, vs:double, am:double, gear:double, carb:double]
```

```r
> lists <- lapply(seq(100000), function(e) list(value=e))
> class(lists)
[1] "list"
> # Create Spark DataFrame from R native lists.
> createDataFrame(data)
SparkDataFrame[value:int]
```