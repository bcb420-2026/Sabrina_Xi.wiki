## Introduction
To determine the the over-representation of genes in our gene set, we can conduct GSEA. A quick summary of GSEA: derive an expression matrix for genes and separate based on the two-class design, rank by a differential statistic like fold-change, log ratio, and t-test values, and take a subset of the genes that meet a certain threshold. 


## Thresholded List
Take genes with a p-value < threshold asks the question: are there genes sets or pathways that are enriched (over-represented) or depleted (under-represented)?

### Statistics
Find this using statistics like:
* Fisher exact test
* Hypergeometric test

The Fisher test is an example of a thresholded approach. It takes a null hypothesis (typically that the list is a random sample from the population) and an alternative hypothesis (typically that the genes in X dataset it overrepresented in my list). We can find the p-value comparing the actual distribution against the expected null distribution. We can calculate: $`P(X = x > q) = \sum_{x=q}^{m}{\frac{\begin{pmatrix}m\\x\end{pmatrix}\begin{pmatrix}t-m\\k-x\end{pmatrix}}{\begin{pmatrix}t\\k\end{pmatrix}}}`$.

### Tools
Find this using tools like:
* DAVIDhttps://github.com/bcb420-2026/Sabrina_Xi/wiki/GSEA/_edit
* g:profiler
* EnrichR
* GREAT

### Example Code (from class)
```
upregulated_genes <- qlf_output_hits_withgn$hgnc_symbol[which(qlf_output_hits_withgn$PValue < 0.05 & qlf_output_hits_withgn$logFC > 0)]
```

### Notes
We typically look at p-values < 0.05 as an arbitrary threshold for significance. The major issue with this approach is that threshold is arbitrary so results differ based on the threshold. Additionally, this approach ignores weak signals, which can contribute to the whole. 


## Non-thresholded List
Taking genes ranked by expression asks the question: are there are any gene sets or pathways that are ranked abnormally high or low?

### Statistics
Find this using statistics like:
* KS test
* Linear models 
* Mann-Whitney U test
* Wilcoxon ranked sum test

### Tools
Find this using tools like:
* GSEA (Gene Set Enrichment Analysis)
* GSVA (Gene Set Variation Analysis)

### Example Code (from class)
```
qlf_output_hits_withgn[, "rank"] <- -log(qlf_output_hits_withgn$PValue, base = 10) * sign(qlf_ouput_hits_withgn$logFC)
qlf_output_hits_withgn[order(qlf_output_hits_withgn$rank)]
```

### Notes
Rank using the following formula: rank = $`-\text{log}_{10}(\text{p-value})*\text{sign}(\text{log}_{FC})`$.


## Conducting Analysis
Conducting GSEA analysis can be done using packages, broadly following these steps:
1. Calculate the Enrichment Score (ES).
2. Calculate the p-value by estimating the significance. 
    1. Compare observed ES to the set of ES scores associated with the null distribution. 
3. Calculate FDR.
    1. Find the normalized Enrichment Score by dividing the observed ES by the average ES of all permutations of the dataset.

## Genesets
Can use genesets from multiple data annotation sources, including MSigDB. Suggested to use Bader Lab genesets, which have GO annotations, human phenotypes, drugbank information, and datasets from pathway databases (including MSigDB, Humancyc, NCI_Nature, Netpath, Panther, Reactome, and Wikipathways).

The Bader Lab geneset can be accessed at: ```http://download.baderlab.org/EM_Genesets/``` or through the console:
```
filenames = getURL(gs_url)
tc = textConnection(filenames)
contents = readLines(tc)
close(tc)

rx = gregexpr("(?<=a href=\") (.*.GOBP_AllPathways_noPFOCR_no_GO_iea.*.)(.gmt)(?=\">)", contents, perl = TRUE)
gmt_file = unlist(regmatches(contents, rx))

dest_gmt_file <- file.path(data_dir, gmt_file)

download.file(paste(gs_url, gmt_file, sep=""), destfile = dest_gmt_file)
```

## Homework: GSEA
*Edit 04/03/2026: added link the file in the main repo.*
Please see the corresponding file in my main github repository found [here](https://github.com/bcb420-2026/Sabrina_Xi/blob/main/in_class_exercises/GSEA).