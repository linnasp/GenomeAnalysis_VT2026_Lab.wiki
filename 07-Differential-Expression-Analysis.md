Differential expression analysis (DEA) was performed using *DESeq2* in R. The purpose of conducting a DEA was to observe what genes of the moss were up- or downregulated after exposure to heat. 

# 1. Differential Expression Analysis using DESeq2

*DESeq2* “estimate variance-mean dependence in the counted reads against gene features under different conditions, and test for differential expression based” (Uppsala University, VT2026). From *featureCounts*, the amount of reads mapped against each gene has been counted. This information is then used to compare gene expression. 

*DESeq2* performs normalisation automatically which corrects for differences in sequencing depth and compositional bias between samples, ensuring that variations in gene expression reflect true biology rather than technical artifacts. As seen in Figure 1 below, the size per sample (sequencing depth) can be seen. The samples show similar sizes, but not the exact same. Therefore, standardisation is necessary.

<p align="center">
  <img src="https://github.com/user-attachments/assets/35367e21-3dce-4cf3-837a-69cedf1da20a" width="60%" />
</p>

<p align="center">
  <em><strong>Figure 1.</strong> Size per sample for each sample before and after treatment with heat.</em>
</p>

After running *DESeq*, a summary of the results were obtained:
* **Analyzed Genes**: 1,827 genes with non-zero total read counts  
* **Up-regulated**: 353 genes (19%) – increased expression under heat stress  
* **Down-regulated**: 377 genes (21%) – decreased expression under heat stress  
* **Outliers**: 11 genes (0.6%) – removed due to extreme variation within replicates  
* **Low Counts**: 0 genes (0%) – none filtered out due to low read numbers

After usage of *DEseq2* a PCA plot, volcano plot, and a heat map was created using R.

## 1.1. PCA Plot

A principal component analysis (PCA) was conducted. A PCA uses linear combinations in order to reduce the number of variables to plot allowing for quick overview of patterns in samples. The PCA plot, below in Figure 2, showcases grouping of the heat treated samples in the lower right corner. Partial grouping of the control samples can also be seen in the lower left corner. A possible reason why sample `Control_1` is found in the upper part of the plot, closer to the center, could be a result of improper handling and processing of the sample.

<p align="center">
  <img src="https://github.com/user-attachments/assets/06a76d03-1f79-4b83-a33a-819c09e1982f" width="60%" />
</p>

<p align="center">
  <em><strong>Figure 2.</strong> PCA plot containing all the samples before and after treatment with heat.</em>
</p>

## 1.2. Volcano Plot

Afterwards, a volcano plot was generated. A volcano plot is one way to visualize differential expression. It is used in order to visualize changes between the samples of moss before and after being exposed to heat. A positive log2FoldChange (as seen on the x-axis), shows upregulated genes while a negative log2FoldChange indicates downregulated genes after exposure to heat.

In Figure 3 below, the 10 most relevant genes have been named where upregulated genes have been marked with red, and downregulated genes with blue. Genes shown in black did not exhibit a large enough statistical significance, $p_{adj} > 0.05$, in change in expression to be considered to contribute to heat shock response in the moss.


<p align="center">
  <img src="https://github.com/user-attachments/assets/92222722-26bd-40cc-955f-92b8cd31d4d4" width="60%" />
</p>

<p align="center">
  <em><strong>Figure 3.</strong> Volcano plot showcasing the conducted differential expression analysis using DESeq2 where the 10 most relevent genes have been named.</em>
</p>

Information about the 10 most relevent genes were provided as seen in Tabel 1 below.

| Gene ID | baseMean | log2FoldChange | lfcSE | stat | pvalue | padj | Regulation | delabel |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **g426** | 121.3 | 4.306 | 0.4360 | 9.877 | 5.241e-23 | 9.518e-20 | UP | g921 |
| **g235** | 283.3 | 5.064 | 0.5264 | 9.621 | 6.522e-22 | 3.948e-19 | UP | g235 |
| **g413** | 287.8 | 3.742 | 0.3888 | 9.624 | 6.363e-22 | 3.948e-19 | UP | g1774 |
| **g1774** | 498.4 | 4.006 | 0.4256 | 9.414 | 4.792e-21 | 2.176e-18 | UP | g1035 |
| **g921** | 548.2 | -3.747 | 0.4194 | -8.934 | 4.099e-19 | 1.489e-16 | DOWN | g1773 |
| **g1773** | 747.8 | 3.539 | 0.4100 | 8.632 | 6.025e-18 | 1.823e-15 | UP | g92 |
| **g283** | 571.1 | -2.434 | 0.2843 | -8.561 | 1.114e-17 | 2.891e-15 | DOWN | g413 |
| **g1241** | 122.4 | 3.711 | 0.4429 | 8.379 | 5.341e-17 | 1.212e-14 | UP | g1241 |
| **g92** | 1841 | 2.422 | 0.2944 | 8.227 | 1.920e-16 | 3.875e-14 | UP | g426 |
| **g1035** | 21220 | 4.381 | 0.5365 | 8.165 | 3.204e-16 | 5.819e-14 | UP | g283 |

Using the functional 

## 1.3. Heat Map

<p align="center">
  <img src="https://github.com/user-attachments/assets/9d8ef216-f51b-43cb-bf7a-161490266cd1" width="60%" />
</p>

<p align="center">
  <em><strong>Figure 4.</strong> Heat Map showcasing the conducted differential expression analysis. </em>
</p>


