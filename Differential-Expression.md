Differential expression analysis is key to research in the life sciences and clinical studies. It allows us to understand the effect of different treatments on gene expression and the body. 


## Pre-steps
Multiple steps should be taken before analysis. These include steps that we have looked at previously. These include:
1. Identifier Mapping
2. Filtering out lowly expressed genes
3. Normalization
4. Visualizing the results of our QC


## Limma-voom
We can conduct differential expression analysis with ```limma-voom```. The following steps were described in the worked example:
1. Raw count transformation with log-CPM
2. Linear model fit 
3. Bayes moderation

```
obj <- readRDS("data/d1_qc_objects.rds")
dge_f <- obj$dge_f
meta <- obj$meta
mappings <- obj$mappings

design <- obj$design

v <- limma::voom(dge_f, design, plot = TRUE)
```

The treatment effects in the worked example were considered as expression ~ celline + treatment, since different cellines were included. We can analyze the results by visualizing volcano plots and mean-variance trend. I included an example from the worked example here:

<img width="500" height="200" alt="unnamed-chunk-17-1" src="https://github.com/user-attachments/assets/7d3e76d7-5854-408f-957a-faed3ed05ca7" />
