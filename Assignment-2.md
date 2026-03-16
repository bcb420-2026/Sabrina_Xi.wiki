While most of my work can be found in the assignment2.rmd, there are some additional features from the assignment and the process which are documented below. 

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