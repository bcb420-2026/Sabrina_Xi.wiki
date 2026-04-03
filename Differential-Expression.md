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

The treatment effects in the worked example were considered as expression ~ celline + treatment, since different cellines were included. We can analyze the results by visualizing volcano plots and mean-variance trend. 
```
volcano_df <- res_20_vs_nt %>%
  rownames_to_column("ensembl") %>%
  mutate(sig = adj.P.Val < 0.05)

ggplot(volcano_df, aes(x = logFC, y = -log10(P.Value), color = sig)) +
  geom_point(alpha = 0.6) +
  theme_minimal() +
  labs(
    title = "limma-voom: 20CTG vs NT",
    x = "log2 fold-change",
    y = "-log10(p-value)"
  )
```

From these analyses, we can observe the differentially expressed genes as a visualization, which is useful for display.


##  edgeR
Differential expression analysis can also be conducted using the quasi-likelihood test in edgeR, which is recommended. The steps described in the worked example are:
1. Create DGEList using raw counts
2. Estimate dispersions
3. Fit QL FLM
4. Perform QL F-tests

This test can also take into account the difference in celline by adding it to the treatment. 
```
obj <- readRDS("data/d1_qc_objects.rds")
dge_f <- obj$dge_f
meta <- obj$meta
mappings <- obj$mappings

design <- obj$design

# Contrasts
contr <- makeContrasts(
  `3CTG_vs_NT` = treatment3CTG - treatmentNT,
  `20CTG_vs_NT` = treatment20CTG - treatmentNT,
  `20CTG_vs_3CTG` = treatment20CTG - treatment3CTG,
  levels = design
)

# Estimate dispersion and fit QL model
edge <- edgeR::estimateDisp(dge_f, design)
fit <- edgeR::glmQLFit(edge, design)
```

The results were rather similar to the results from the limma-voom analysis, though there appeared to be more significantly differentially expressed genes. 


## DESeq2
Another method is using the ```DESeq2``` packages to conduct differential expression analysis for RNA-seq count data. We can account for the celline differences in the same manner as in the other tests. 

```
obj <- readRDS("data/d1_qc_objects.rds")
dge_f <- obj$dge_f
meta <- obj$meta

library(DESeq2)

count_mat <- dge_f$counts
storage.mode(count_mat) <- "integer"
stopifnot(all(colnames(count_mat) == meta$sample))

dds <- DESeqDataSetFromMatrix(
  countData = count_mat,
  colData = as.data.frame(meta),
  design = ~ cellline + treatment
)

dds <- DESeq(dds)
```


## Issues 
I ran into issues when rendering the notebook, so I read through the already rendered notebook and worked through these examples locally. Since exercises were not included in this example, I did not push it to the github repo. 