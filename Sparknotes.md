This page contains some notes on using spark to process occurrence data.


# Parquet experiments 25 Nov 2015 
Using spark 1.5.0 and 15G idigbio occurrence data set on 24 cpu, 124GB idigbio server  using the client session below.

Start spark shell: 

```bash
bin/spark-shell --master spark://c18node15:7077 --total-executor-cores 10 --packages com.databricks:spark-csv_2.10:1.3.0 --executor-memory 10G
```
Read 14G occurrence.txt csv file as spark dataframe:

```scala
val occ = sqlContext.read.format("com.databricks.spark.csv").
  option("header","true").
  option("inferSchema","true").
  load("/home/int/data/idigbio/occurrence.txt")
```

Cleanup columns:

```scala
val stringColumns = occ.schema.
  filter(_.dataType == org.apache.spark.sql.types.StringType).
  map(_.name).
  filter(!_.matches("(http://symbiota.org/terms/verbatimScientificName)|(dwc: identificationQualifier)"))
```

Write as parquet file:

```scala
occ.select(stringColumns.head, stringColumns.tail: _*).
  write.format("parquet").
  save("/home/int/data/idigbio/occurrence.parquet")
```

Result is a 3.2G parquet file (with some troublesome columns dropped, but not many). Suggesting a 4-5x reduction in filesize.

Read as parquet file:
```scala
var occParquet = sqlContext.read.load("/home/int/data/idigbio/occurrence.parquet")
```

Some naive performance statistics:

| operation | started | ended | duration
| --- | --- | --- | --- |
| ```occ.count()``` |  15:23:43 | 15:25:28 | 00:01:15.
| ```occParquet.count()``` | 15:26:00 | | ~ 2-3s 
| ```occ.groupBy("dwc:family").count().sort(desc("count")).show(10)``` | 15:29:24 | 15:31:08 | 00:01:44 |
| ```occParquet.groupBy("dwc:family").count().sort(desc("count")).show(10)``` | 15:31:36 |  | 2-3 seconds |

