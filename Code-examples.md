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

## collect

```r
> rdf <- collect(createDataFrame(mtcars))
> class(rdf)
[1] "data.frame"
> rdf
    mpg cyl  disp  hp drat    wt  qsec vs am gear carb
1  21.0   6 160.0 110 3.90 2.620 16.46  0  1    4    4
2  21.0   6 160.0 110 3.90 2.875 17.02  0  1    4    4
3  22.8   4 108.0  93 3.85 2.320 18.61  1  1    4    1
4  21.4   6 258.0 110 3.08 3.215 19.44  1  0    3    1
5  18.7   8 360.0 175 3.15 3.440 17.02  0  0    3    2
...
```

## dapply

```r
> df <- createDataFrame(mtcars)
> df <- dapply(df,
+              function(rdf) {
+                data.frame(rdf$gear + 1)
+              },
+              structType("gear double"))
> collect(df)
   gear
1     5
2     5
3     5
4     4
5     4
...
```

## gapply

```r
> df <- createDataFrame(mtcars)
> df <- gapply(df,
+        "gear",
+        function(key, group) {
+          data.frame(gear = key[[1]], disp = mean(group$disp) > group$disp)
+        },
+        structType("gear double, disp boolean")))
> collect(df)
   gear  disp
1     4 FALSE
2     4 FALSE
3     4  TRUE
4     4 FALSE
5     4 FALSE
```

## dapplyCollect

```r
> df <- createDataFrame(mtcars)
> dapplyCollect(df,
+               function(rdf) {
+                 data.frame(rdf$gear + 1)
+               })
```
```
   rdf.gear...1
1             5
2             5
3             5
4             4
5             4
...
```

```
Error in dapplyInternal(x, func, NULL) :
  Arrow optimization does not support 'dapplyCollect' yet. Please disable Arrow optimization or use 'collect' and 'dapply' APIs instead.
```

## gapplyCollect

```r
> df <- createDataFrame(mtcars)
> gapplyCollect(df,
+               "gear",
+               function(key, group) {
+                 data.frame(gear = key[[1]], disp = mean(group$disp) > group$disp)
+               })
```

```
   gear  disp
1     4 FALSE
2     4 FALSE
3     4  TRUE
4     4 FALSE
5     4 FALSE
...
```

```
Error in gapplyInternal(x, func, NULL) :
  Arrow optimization does not support 'gapplyCollect' yet. Please disable Arrow optimization or use 'collect' and 'gapply' APIs instead.
```

```r
RecordBatchStreamWriter(connStream, batch$schema)  # Here, looks there's no way to use socket.
```

```r
RecordBatchStreamReader(connStream)$batches()  # Here, looks there's no way to use socket.
```