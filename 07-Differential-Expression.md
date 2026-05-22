Differential expression analysis (DEA) was performed using *DESeq2* in R. The purpose of conducting a DEA was to observe what genes of the moss were up- or downregulated after exposure to heat. 

# 1. Differential Expression Analysis using DESeq2

*DESeq2* “estimate variance-mean dependence in the counted reads against gene features under different conditions, and test for differential expression based” (Uppsala University, VT2026). From *featureCounts*, the amount of reads mapped against each gene has been counted. This information is then used to compare gene expression. 

*DESeq2* performs normalisation automatically which corrects for differences in sequencing depth and compositional bias between samples, ensuring that variations in gene expression reflect true biology rather than technical artifacts.

After running *DESeq*, a summary of the results were obtained:
* **Analyzed Genes**: 1,827 genes with non-zero total read counts  
* **Up-regulated**: 353 genes (19%) – increased expression under heat stress  
* **Down-regulated**: 377 genes (21%) – decreased expression under heat stress  
* **Outliers**: 11 genes (0.6%) – removed due to extreme variation within replicates  
* **Low Counts**: 0 genes (0%) – none filtered out due to low read numbers

With *DEseq2*, a PCA plot, volcano plot, and a heat map was created.

## Size per sample
<img width="1088" height="703" alt="size_per_sample" src="https://github.com/user-attachments/assets/35367e21-3dce-4cf3-837a-69cedf1da20a" />


## 1.1. PCA Plot
<img width="1088" height="703" alt="PCA" src="https://github.com/user-attachments/assets/06a76d03-1f79-4b83-a33a-819c09e1982f" />


## 1.2. Volcano Plot
<img width="1088" height="703" alt="volcano_plot" src="https://github.com/user-attachments/assets/92222722-26bd-40cc-955f-92b8cd31d4d4" />


## 1.3. Heat Map
<img width="1088" height="703" alt="heat_map" src="https://github.com/user-attachments/assets/9d8ef216-f51b-43cb-bf7a-161490266cd1" />
