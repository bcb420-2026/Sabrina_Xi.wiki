While most of my work for assignment 1 made it into my report, there were some conclusions that did not. 

## Supplementary Data

Additional supplementary files existed for this study, which examined resistance to TB testing. These were downloaded, but since they did not examine the main differences examined in this report, I did not include it in my final notebook. This data was of some interest, as it related to an important conclusion in the original study regarding the gene expression of patients with resistance to TB testing. 
```
# Additional experiments done with IFN/
counts_file <- file.path("data", "GSE236156", "GSE236156_MDM.IFN.counts.csv.gz")
stopifnot(file.exists(counts_file))

fc_ifn <- readr::read_csv(counts_file, show_col_types = FALSE)

# Additional cryo reads 
counts_file <- file.path("data", "GSE236156", "GSE236156_AM.cryo.counts.csv.gz")
stopifnot(file.exists(counts_file))

fc_cryo <- readr::read_csv(counts_file, show_col_types = FALSE)
```

## Ensembl Marts
I examined other ensembl datasets to see if I could identify other mappings. This included looking at other datasets and filters, including SNP datasets and additional gene names and symbols. However, the missing mappings could not be identified. 

## Normalization
I considered finding the logcpm for visualization of normalization, but decided on not using the log instead as it made visualization of the changes from normalization easier to see visually. 
```
# this would be the code for log-cpm
norm_cpm <- edgeR::cpm(dge_f, log = TRUE, prior.count = 1)
```

I also attempted normalization using RLE, but there were no significant differences from normalization using TMM. 
```
dds <- DESeqDataSetFromMatrix(countData = dge_f$counts, 
                              colData = samples,
                              design = design)

dds <- estimateSizeFactors(dds)

norm_counts <- counts(dds, normalized = TRUE)
```

## Other
Additional journal entries from our work leading up to the assignment can be additionally found on the wiki. 