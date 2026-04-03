Normalization is crucial for dataset analysis and differential gene analysis. Raw count datasets may have values that are different due to technical effects rather than biological and cannot be properly compared for biological significance before normalization. 


## Technical vs. Biological Variation
In gene expression differential analysis, we look are looking for biological variation. However, biological variation can be obfuscated by technical variation, which is inevitable. 

These can include:
* Sequencing Depth/library size
* Composition/GC content bias
* Gene length
* Batch effects (ex: day, reagent, operator, etc...)

While the biological variation we care about are:
* Condition, tissue, genotype
* Treatment, disease status

We correct for this technical variation with different normalization methods. 


## Normalization Methods
There are different normalization methods that apply to different assays and correct for different things. A common factor controlled for by normalization methods is library-size scaling. 

### Counts-per-million (CPM)
The simplest method is to divide each sample by total count. This normalizes sequencing depth. There are different but similar methods that correct for additional factors. These include:
* CPM: library size
* TPM: gene length, then library size (preferred)
* FPKM/RPKM: gene length and library size 

### Quantile Normalization
These methods normalize based on distribution. These force sample distributions to match and are preferred for microarrays.

### Trimmed Mean of M Values (TMM)
These are RNA-seq composition-aware and are the common standard. TMM is the method I used in the in-class exercise. It computes scaling factors to adjust effective library sizes. It does so by finding the difference between two samples and using that difference to scale samples. It is implemented in ```edgeR```.

Example Code:
```
library(edgeR)

dge <- DGEList(counts = counts)
dge <- calcNormFactors(dge, method = "TMM")
logcpm <- cpm(dge, log = TRUE, prior.count = 1)
```

RLE is another RNA-seq normalization method, implemented in ```DESeq2```. It is a "median-of-ratios" approach as it finds the median gene and adjusts each sample so that it looks the same across samples. 

Example Code:
```
library(DESeq2)

dds <- DESeqDataSetFromMatrix(countData = counts, colData = meta, design = ~ condition)
dds <- estimateSizeFactors(dds)

norm_counts <- counts(dds, normalized = TRUE)
```


## Visualization
We can visualize the difference between datasets before and after normalization using boxplots and density plots. These will allow us to compare median/quantiles and the distribution of count across samples. 


## In-Class Exercise
Please see the github repo. In the completion of this assignment, I struggled particularly with the second dataset as it contained so many samples and could not be properly visualized at once. I finally decided to show a random subset in the page itself. 




