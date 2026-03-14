While most of my work can be found in the assignment2.rmd, there are some additional features from the assignment and the process which are documented below. 

# Dataset
The final normalized dataset displaying significantly differentially expressed genes was imported from assignment 1 for use in this assignment. These included genes which displayed log fold-change >= 1 (so at least two-fold change) and with FDR < 0.05.

# Thresholded Analysis
Thresholded analysis was conducted using g:Profiler, through the use of its R package ```gprofiler2```. Three datasets were used in analysis: 

* ```sigde_genes``` <- all significantly differentially expressed genes (count: 695)
* ```upsig_genes``` <- all significantly upregulated genes (count: 299)
* ```downsig_genes``` <- all significantly downregulated genes (count: 666)

## Notes
In the process of this part, I used the skils acquired during the g:Profiler assignment to perform enrichment analysis on my geneset. However, in that assignment, I used only the web server version and struggled with adjusting to the R package version. In particular, I struggled with differentces in outputted results between the web server version and the R package, which I did to cross-check. I realized that this was largely due to parameter differences in the ```gost``` function, specifically that it did not exclude GO electronic annotations automatically.