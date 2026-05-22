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

After usage of *DEseq2* a PCA plot, volcano plot, and a heat map was created.

## 1.1. PCA Plot

<p align="center">
  <img src="https://github.com/user-attachments/assets/06a76d03-1f79-4b83-a33a-819c09e1982f" width="60%" />
</p>

<p align="center">
  <em><strong>Figure 2.</strong> PCA plot containing all the samples before and after treatment with heat.</em>
</p>

## 1.2. Volcano Plot

<p align="center">
  <img src="https://github.com/user-attachments/assets/92222722-26bd-40cc-955f-92b8cd31d4d4" width="60%" />
</p>

<p align="center">
  <em><strong>Figure 3.</strong> Volcano plot showcasing the conducted differential expression analysis using DESeq2 where the 10 most relevent genes have been named.</em>
</p>


## 1.3. Heat Map

<p align="center">
  <img src="https://github.com/user-attachments/assets/9d8ef216-f51b-43cb-bf7a-161490266cd1" width="60%" />
</p>

<p align="center">
  <em><strong>Figure 4.</strong> Heat Map showcasing the conducted differential expression analysis. </em>
</p>
