This page contains some notes on using spark to process occurrence data.

# experiments
## parquet file-format (25 Nov 2015)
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
val occParquet = sqlContext.read.load("/home/int/data/idigbio/occurrence.parquet")
```

Some naive performance statistics:

| operation |  duration
| --- | --- |
| ```occ.count()``` |  ~75s
| ```occParquet.count()``` | ~3s 
| ```occ.groupBy("dwc:family").count().sort(desc("count")).show(10)``` | ~104s |
| ```occParquet.groupBy("dwc:family").count().sort(desc("count")).show(10)``` |  ~3s|

## diff-ing records (26 Nov 2015)
Use spark dataframe api to detect changes in a previously filtered occurrence dataset, then save the difference to a new, date-stamped file.

First simulate the creation of two lists: the initial and the newarrivals
```scala
// create random split of data to simulate an update
val occT = occParquet.randomSplit(Array(0.7,0.3), 1)
val occOld = occT(1)
val occNew = occParquet
val seaOttersOld = occOld.filter(occOld("dwc:genus") === "Enhydra")
val seaOttersNew = occNew.filter(occNew("dwc:genus") === "Enhydra")
val newArrivals = (seaOttersNew except seaOttersOld)
// note that the [created=20151125] is used to create a [created] partition
seaOttersOld.write.format("parquet").
  save("/home/int/data/seaotters/created=20151125")
newArrivals.write.format("parquet").
  save("/home/int/data/seaotters/created=20151126")
```

Read the complete occurrence by using partition discovery:

```scala
val seaOttersAll = sqlContext.read.parquet("/home/int/data/seaotters")
// filter by partition
seaOttersAll.filter("created > 20150101").select("id").count()
// res17: Long = 1449 
seaOttersAll.filter("created > 20151125").select("id").count()
// res18: Long = 1025
```

## importing GBIF (6 Feb 2016)
Using spark 1.6.0 and 332G gbif occurrence data set (records with "no spatial issues") on 24 cpu, 124GB idigbio server  using the client session below.

Due to large dataset, the driver memory (```--driver-memory 6G```) had to be increased to 6G from 1G to avoid out of memory exceptions.

```
bin/spark-shell --master mesos://c18node15:5050 --total-executor-cores 10 --packages com.databricks:spark-csv_2.10:1.3.0 --executor-memory 6G --driver-memory 6G
```

```
scala> val occ = sqlContext.read.format("com.databricks.spark.csv").
     |   option("header","true").
     | option("delimiter","""\t""").
     | load("/home/int/data/gbif/occurrence.txt”)

occ: org.apache.spark.sql.DataFrame = [gbifID: string, abstract: string, accessRights: string, accrualMethod: string, accrualPeriodicity: string, accrualPolicy: string, alternative: string, audience: string, available: string, bibliographicCitation: string, conformsTo: string, contributor: string, coverage: string, created: string, creator: string, date: string, dateAccepted: string, dateCopyrighted: string, dateSubmitted: string, description: string, educationLevel: string, extent: string, format: string, hasFormat: string, hasPart: string, hasVersion: string, identifier: string, instructionalMethod: string, isFormatOf: string, isPartOf: string, isReferencedBy: string, isReplacedBy: string, isRequiredBy: string, isVersionOf: string, issued: string, language: string, license: string, me…

scala> occ.write.format("parquet").save("/home/int/data/gbif/occurrence”)

[…] some hours later […]

scala> val gbif = sqlContext.read.format("parquet").load("/home/int/data/gbif/occurrence")

scala> def countBirds(df: org.apache.spark.sql.DataFrame) = {
     | val startTime = new DateTime
     | val numberOfBirds = df.filter(df("class").contains("Aves")).count()
     | val endTime = new DateTime
     | val durationInSeconds = Seconds.secondsBetween(startTime, endTime).getSeconds
     | println(s"counted [$numberOfBirds] birds in [$durationInSeconds]s")
     | }
countBirds: (df: org.apache.spark.sql.DataFrame)Unit

scala> countBirds(occ)
counted [268790862] birds in [2733]s                                            

scala> countBirds(gbif)
counted [268790862] birds in [97]s                                              
```

the data
```
int@c18node15:~/data/gbif$ du -h occurrence*
18G	occurrence     # same data, only stored in the parquet file format
332G	occurrence.txt # original file retrieved from GBIF darwin core archive
```

From a non-optimized of parquet/apache/mesos, it seems that file size is reduced by about an order of magnitude. A naive count on dataset from csv and parquet file yielded a similar significant reduction in processing time (from about 45min to 2min).

## combining gbif/idigbio parquet into effechecka (4 March 2016)

A first attempt was made to integrate the gbif records along with the idigbio records using a combination of parquet files, spark dataframes/datasets and directory based partitions (for logically merging parquet datafiles).

First dwc2parquet was used to convert idigbio and gbif records to a parquet file format (similar to those described above). Then, the existing checklist builder was altered to make use of spark dataframes/datasets (see [ChecklistBuilder](https://github.com/idigbio-api-hackathon/idigbio-spark/blob/7b8b9dfba889da3b801bdc2a1bdbf8a59109d5c2/src/main/scala/ChecklistGenerator.scala#L160)). After that, a data directory structure was made on the spark "cluster" that looks something like:

```
.../gbif-idigbio.parquet
                      /source=gbif
                        /occurrence.txt.parquet
                          /part-r-[...].gz.parquet
                          /...
                      /source=idigbio
                        /occurrence.txt.parquet
                          /part-r-[...].gz.parquet
                          /...

```

Using this approach, the spark parquet dataframe loader can take ```gbif-idigbio.parquet``` as an entry point to read and effectively merge gbif and idigbio records without have to do any additional work. The column with name ```source``` is now available to including/excluding the data source when necessary.

Early experiments show that, when 16 cpus are available, a trait-based taxonomic-geospatial checklist can be generated from ~450M occurrence records in ~10 min. To further reduce the processing time, more hardware can be added or optimization can be made in partitioning the occurrence data using geospatial or taxonomic tricks (e.g. geohashing or name linking to avoid considering records that are not relevant based on the criteria).

Example checklists include the [Birds and Mammals of Oakland's Lake Merritt](http://www.effechecka.org/#height=120&lat=37.80354511753136&limit=20&lng=-122.25688934326172&taxonSelector=Aves%2CMammalia&traitSelector=&width=94&wktString=ENVELOPE%28-122.27302551269531%2C-122.24075317382812%2C37.819819234520956%2C37.78726741375342%29&zoom=12) that resulted in a top 10 occurrence like:

```{.table aligns="LCR" caption="This is the **caption**" header="yes"} 
taxon name,taxon path,record count
"Branta canadensis (Linnaeus, 1758)","Animalia|Chordata|Aves|Anseriformes|Anatidae|Branta|canadensis|Branta canadensis (Linnaeus, 1758)",793
"Anas platyrhynchos Linnaeus, 1758","Animalia|Chordata|Aves|Anseriformes|Anatidae|Anas|platyrhynchos|Anas platyrhynchos Linnaeus, 1758",789
"Fulica americana Gmelin, 1789","Animalia|Chordata|Aves|Gruiformes|Rallidae|Fulica|americana|Fulica americana Gmelin, 1789",777
"Larus delawarensis Ord, 1815","Animalia|Chordata|Aves|Charadriiformes|Laridae|Larus|delawarensis|Larus delawarensis Ord, 1815",731
"Columba livia Gmelin, 1789","Animalia|Chordata|Aves|Columbiformes|Columbidae|Columba|livia|Columba livia Gmelin, 1789",724
"Bucephala clangula (Linnaeus, 1758)","Animalia|Chordata|Aves|Anseriformes|Anatidae|Bucephala|clangula|Bucephala clangula (Linnaeus, 1758)",695
"Nycticorax nycticorax (Linnaeus, 1758)","Animalia|Chordata|Aves|Pelecaniformes|Ardeidae|Nycticorax|nycticorax|Nycticorax nycticorax (Linnaeus, 1758)",690
"Oxyura jamaicensis (Gmelin, 1789)","Animalia|Chordata|Aves|Anseriformes|Anatidae|Oxyura|jamaicensis|Oxyura jamaicensis (Gmelin, 1789)",681
"Larus occidentalis Audubon, 1839","Animalia|Chordata|Aves|Charadriiformes|Laridae|Larus|occidentalis|Larus occidentalis Audubon, 1839",673
```


