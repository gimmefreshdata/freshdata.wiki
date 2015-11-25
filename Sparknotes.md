This page contains some notes on using spark to process occurrence data.

Start spark shell: 

```bash
bin/spark-shell --master spark://c18node15:7077 --total-executor-cores 10 --packages com.databricks:spark-csv_2.10:1.3.0 --executor-memory 10G
```
Read csv as spark dataframe:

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
