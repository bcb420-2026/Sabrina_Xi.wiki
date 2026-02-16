Datasets often contain Ensembl stable gene IDs, without having the HGNC symbol. They can be mapped to Ensembl IDs using the package ```biomaRt```, which contains the mappings. 

An example is:
```
ensembl <- biomaRt::useMart("ensembl")

  map <- biomaRt::getBM(
    attributes = c("ensembl_gene_id", "hgnc_symbol"),
    filters = "ensembl_gene_id",
    values = raw_counts$ensembl_gene_id,
    mart = ensembl
```

This gives a dataframe with columns: ["ensembl_gene_id", "hgnc_symbol"] that can be used to join datasets. 

biomaRt contains further datasets containing the genomes of other organisms. 

Filters are input data, while attributes are output data. The list of available filters/attributes can be found:
```
listFilters()
listAttributes()
```