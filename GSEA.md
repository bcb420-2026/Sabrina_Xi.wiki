## Introduction
To determine the the over-representation of genes in our gene set, we can conduct GSEA. A quick summary of GSEA: derive an expression matrix for genes and separate based on the two-class design, rank by a differential statistic like fold-change, log ratio, and t-test values, and take a subset of the genes that meet a certain threshold. 

## Thresholded List
Take genes with a p-value < threshold asks the question: are there genes sets or pathways that are enriched (over-represented) or depleted (under-represented)?

### Statistics
Find this using statistics like:
* Fisher exact test
* Hypergeometric test

The Fisher test is an example of a thresholded approach. It takes a null hypothesis (typically that the list is a random sample from the population) and an alternative hypothesis (typically that the genes in X dataset it overrepresented in my list). We can find the p-value comparing the actual distribution against the expected null distribution. We can calculate: $`P(X = x > q) = \sum_{x=q}^{m}{\frac{\begin{pmatrix}m\crx\end{pmatrix}\begin{pmatrix}t-m\crk-x\end{pmatrix}}{\begin{pmatrix}t\crk\end{pmatrix}}}`$.


Find this using tools like:
* DAVIDhttps://github.com/bcb420-2026/Sabrina_Xi/wiki/GSEA/_edit
* g:profiler
* EnrichR
* GREAT

We typically look at p-values < 0.05 as an arbitrary threshold for significance. The major issue with this approach is that threshold is arbitrary so results differ based on the threshold. Additionally, this approach ignores weak signals, which can contribute to the whole. 

## Non-thresholded List
Taking genes ranked by expression asks the question: are there are any gene sets or pathways that are ranked abnormally high or low?

Find this using statistics like:
* KS test
* Linear models 

Find this using tools like:
* GSEA (Gene Set Enrichment Analysis)
* GSVA (Gene Set Variation Analysis)