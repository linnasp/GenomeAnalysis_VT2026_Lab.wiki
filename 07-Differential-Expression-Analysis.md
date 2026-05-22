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

A principal component analysis (PCA) was conducted. A PCA uses linear combinations in order to reduce the number of variables to plot allowing for quick overview of patterns in samples. The PCA plot, below in Figure 2, showcases grouping of the heat treated samples in the lower right corner. Partial grouping of the control samples can also be seen in the lower left corner. A possible reason why sample `Control_1` is found in the upper part of the plot, closer to the center, could be a result of improper handling and processing of the sample. Another reason could be that RNA is reactive and easily breaks down. `Control_1` could also at the time have been transcribing slightly different proteins compared to `Control_2` and `Control_3`.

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

*Table 1. Information about the 10 most relevant genes for response to heat shock.*

| Gene ID | log2FoldChange | pvalue | Regulation |
| :--- | :--- | :--- | :--- |
| **g426** | 4.306 | 5.241e-23 | UP |
| **g235** | 5.064 | 6.522e-22 | UP |
| **g413** | 3.742 | 6.363e-22 | UP |
| **g1774** | 4.006 | 4.792e-21 | UP |
| **g921** | -3.747 | 4.099e-19 | DOWN |
| **g1773** | 3.539 | 6.025e-18 | UP |
| **g283** | -2.434 | 1.114e-17 | DOWN |
| **g1241** | 3.711 | 5.341e-17 | UP |
| **g92** | 2.422 | 1.920e-16 | UP |
| **g1035** | 4.381 | 3.204e-16 | UP |


## 1.3. Heat Map

<p align="center">
  <img src="https://github.com/user-attachments/assets/9d8ef216-f51b-43cb-bf7a-161490266cd1" width="60%" />
</p>

<p align="center">
  <em><strong>Figure 4.</strong> Heat Map showcasing the conducted differential expression analysis. </em>
</p>

A heat map is another way to visualize differential expression. The heat map in Figure 4 shows the 30 most variable genes. The figure shows a clear contrast in expression profiles between control and heat treated samples. It is seen that `Control_1` differs slightly from `Control_2` and `Control_3` which can be correlated to the differences also seen in the PCA plot. Therefore, when interpreting differences in regulation it could be logical to focus on `Control_2` and `Control_3`.

# 1.4. Functional annotation analysis

Using the functional annotation (using *eggNOGGmapper*), more information about the 10 most relevant genes was gathered and presented in Table 2 below. If a cell in the table below has been left empty, no information was given by the annotations. A possible reason why no results were found could be that some stress-response genes are yet to be characterised.

Information about the COG one letter code were found here: [https://www.sbg.bio.ic.ac.uk/\~phunkee/html/old/COG\_classes.html](https://www.sbg.bio.ic.ac.uk/~phunkee/html/old/COG_classes.html), KEGG orthology and pathway here: [https://www.genome.jp/kegg/kegg2.html](https://www.genome.jp/kegg/kegg2.html), and Gene Ontology and GO annotations here: [https://www.ebi.ac.uk/QuickGO/](https://www.ebi.ac.uk/QuickGO/). 

*Table 2. Information given by the functional annotation for the 10 most relevant genes for response to heat shock.*

| Gene | Protein | COG one letter code descriptions  | GO terms | KEGG pathway and orthology | Function | Regulation |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| g426 |  |  |  |  |  | UP |
| g235 | Cell Division Cycle Protein 48  | Posttranslational modification, protein turnover, chaperones |  | Protein processing in endoplasmic reticulum  | Protein quality control | UP |
| g413 |  |  |  |  |  | UP |
| g1774 | YGGT family | Function unknown |  |  |  | UP |
| g921 | Nucleobase-ascorbate transporter	  | Nucleotide transport and metabolism | Plasma membrane |  | Transport protein in the cell membrane | DOWN |
| g1773 | YGGT family | Function unknown | Cellular component, Obsolete plastid part |  |  | UP |
| g283 | Myb family transcription factor | Transcription |  |  | Regulation of cellcycle | DOWN |
| g1241 |  |  |  |  |  | UP |
| g92 | Vasohibin | Function unknown |  |  |  | UP |
| g1035 | Heat shock protein 70 family (HSP70) | Posttranslational modification, protein turnover, chaperones | Protein transport, Response to temperature stimulus, Chloroplast  | Spliceosome, MAPK signaling pathway, Protein processing in endoplasmic reticulum  |  | UP |

In general, from the table above, it is possible to observe that genes that are upregulated are connected to protein quality control, protein processing, and heat shock proteins for example located in the endoplasmic reticulum. YGGT family proteins whose functions are unknown, are also upregulated. 

Genes that are downregulated, on the other hand, can be connected to transport proteins in cell membranes and regulate cell cycle. This could imply that during heat shock, the moss focuses less on growing, cell division, and transporting things in and out of the cell suppressing non-essential mechanisms of the cells.