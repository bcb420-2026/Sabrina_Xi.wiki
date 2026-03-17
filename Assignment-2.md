While most of my work can be found in the assignment2.rmd, there are some additional features from the assignment and elements of the process which are documented below. 


# Dataset
The final normalized dataset displaying significantly differentially expressed genes was imported from assignment 1 for use in this assignment. These included genes which displayed log fold-change >= 1 (so at least two-fold change) and with FDR < 0.05.


# Thresholded Analysis
Thresholded analysis was conducted using g:Profiler, through the use of its R package ```gprofiler2```. Three datasets were used in analysis: 

* ```sigde_genes``` <- all significantly differentially expressed genes (count: 695)
* ```upsig_genes``` <- all significantly upregulated genes (count: 299)
* ```downsig_genes``` <- all significantly downregulated genes (count: 666)

Each dataset was analyzed without electronic GO annotations and driver genes highlighted. Every available database was included otherwise. 'fdr' was used as the correction method to align with the method used in non-thresholded analysis. The results are documented within the assignment. It was very interesting to note that many of the resulting terms were quite broad, particularly for the general set. 

## Notes and Results
* **Differences between web server and R client:** In the process of this part, I used the skils acquired during the g:Profiler assignment to perform enrichment analysis on my geneset. However, in that assignment, I used only the web server version and struggled with adjusting to the R package version. In particular, I struggled with differentces in outputted results between the web server version and the R package, which I did to cross-check. I realized that this was largely due to the default parameters in the ```gost``` function, specifically that it did not exclude GO electronic annotations automatically.
* **Limiting geneset size:** While examining my results for the ORA, I noticed that many of the top terms from g:Profiler were very broad and general. Filtering geneset sizes down allowed me to find more specificity in my results with more meaningful information, emphasizing the importance of limiting geneset size. 
* **Separating upregulated and downregulated genes:** My dataset was highly skewed, with far more downregulated genes compared to upregulated genes. As a result, it was not only crucial to conduct analysis that preserves directionality, but also allowed the upregulated terms to be identified. 


# Non-Thresholded Analysis
Non-thresholded analysis was conducted using GSEA, which can be downloaded [here](https://www.gsea-msigdb.org/gsea/downloads.jsp) (need to create an account to download). 

The gene set collection used was the annotated geneset from the Bader Lab, found [here](https://download.baderlab.org/EM_Genesets/September_01_2025/Human/symbol/). The gene set file used was [```Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt```](https://download.baderlab.org/EM_Genesets/September_01_2025/Human/symbol/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt), which excludes GO electronic annotations and pathways to match with ORA. 

Genes were ranked using a combination of log p-value and log fold-change as explained in the assignment: ```sign(gseaset$log2FoldChange)*(-log10(gseaset$pvalue))```. 

GSEA Preranked was run on the app, which features an intuitive GUI. My analysis was run using the following parameters: 
* no collapse
* 1000 permutations
* 15 minimum geneset size 
* 200 maximum geneset size

I used two files in my analysis:
* ```Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt```: geneset file from Bader Lab
* ```ranked_genes.rnk```: list of genes ranked in descending order.

The results were documented within my assignment.

## Notes and Result 
* **GSEA PreRanked:** GSEA Preranked allows for the user to rank each gene before analysis, which allowed me to do a lot of research into different ranking methods. Ultimately, I decded on a combination of log fold-change and log p-value to keep directionality and adjustments. 
* **Enrichment Score vs. Normalized Enrichment Score:** Reading through the interpretation guide of results for GSEA allowed me to understand the differences between normalized ES and raw ES, and that NES is the key statistic. 


# Visualization With Cytoscape
I visualized my results from GSEA using Cytoscape, which can be downloaded [here](https://cytoscape.org/) and EnrichmentMap, which can be downloaded [here](https://apps.cytoscape.org/apps/enrichmentmappipelinecollection).

I used four files in my analysis:
* ```Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt```: geneset file from Bader Lab
* ```ranked_genes.rnk```: list of genes ranked in descending order.
* ```gsea_report_for_na_neg_1773726280009.tsv```: downregulated results from GSEA
* ```gsea_report_for_na_pos_1773726280009.tsv```: upregulated results from GSEA

I used the following parameters:
* similarity cut-off: 0.375
* p-value cutoff: 1.0
* q-value cutoff: 0.05

I then annotated and clustered the result using default parameters. Labeling was done using WordCloud with the following parameters: 
* method: most frequent word in cluster with adjacent words
* column: GS_DESCR
* minimum word occurence: 1 
* adjacent word bonus: 8
* maximum words per label: 3

## Notes and Results
* **Double check that all app are enabled by clicking into the App Store:** I initially struggled with labelling my clusters as the WordCloud option wasn't working, though I was convinced it had been downloaded. It is important to check that the apps are not only installed but enabled as well. 
* **There are different layout options:** As I had many different singletons, it was difficult for me to export a high-resolution image containing all of my nodes. However, it is possible to switch different layouts, both for nodes and clusters, that can make visualization easier. 
* **Node color represents regulation direction:** All of my nodes were red, as they were all upregulated. However, this was due to the lack of significance in my downregulated set, rather than an error. The absence of these also allowed me to draw biological conclusions about tuberculosis mechanisms. 

