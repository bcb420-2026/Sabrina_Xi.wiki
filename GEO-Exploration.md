# GEO Datatypes:
* GSE: series, describes study + samples
* GSM: samples, describes an individual sample and its data (belonging to exactly one platform)
* GPL: platform, describes the array/sequencer
* GDS: dataset, describes a collection of comparable samples on the same platform

# GEOmetadb
An R package that provides an SQLite mirror of the GEO metadata. 

It can be installed as so:
```
if (!requireNamespace("GEOmetadb", quietly = TRUE))
  BiocManager::install("GEOmetadb")
if (!requireNamespace("DBI", quietly = TRUE))
  install.packages("DBI")
if (!requireNamespace("RSQLite", quietly = TRUE))
  install.packages("RSQLite")
```
```
if (!file.exists('GEOmetadb.sqlite')) getSQLiteFile()
```

Connect to the database:
```
library(DBI)
library(RSQLite)
con <- dbConnect(SQLite(), 'GEOmetadb.sqlite')
```

Explore tables and fields:
```
dbListTables(con)
dbListFields(con, 'gse')
```

Get data using SQL query format:
```
gse <- dbGetQuery(con, "select * from gse")
```

# in-class exercise:
Using bookdown, the notebook was rendered in the corresponding index file.