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

## 1.1. PCA Plot

## 1.2. Volcano Plot

## 1.3. Heat Map