Following genome masking, transcriptomic analyses were initiated to investigate the moss's response to exposure of heat. RNA sequencing gives us the possibility to get a snap shot of all the active genes in the mos at a specific time under specific conditions. A differential expression analysis is to be conducted to determine which genes are involved in heat shock response. The identified genes are then related to annotation findings in order to draw functional interpretations about heat shock response on chromosome 3 of the moss. 

The workflow included read alignment to the reference genome, quantification of gene expression levels, and later differential expression analysis to identify genes affected by heat stress.

# 1. Mapping using HISAT2
The first step of the RNA sequencing analysis was to align the RNA-seq reads to the masked genome assembly using *HISAT2*. First, a *HISAT2* index of the masked genome was generated to facilitate the mapping. Then, the trimmed RNA reads were mapped to the genome using this index. Finally, using SAMtools, the resulting `SAM-files` to sorted `BAM-files`. 

Mapping statistics produced by *HISAT2* of overall alignment rates:
* **Control\_1**: 9.53%  
* **Control\_2**: 8.59%  
* **Control\_3**: 8.65%  
* **Heat\_1**: 8.96%  
* **Heat\_2**: 8.82%  
* **Heat\_3**: 9.50%

The alignment of chromosome 3 constituted around 8.8% of the entire genome. Therefore, an overall alignment rate of 8.5-9.5% seems accurate as the reads were mapped only to chromosome 3, and not the entire genome.

# 2. Annotation
Annotation was then conducted as described in [Annotation](https://github.com/linnasp/GenomeAnalysis_VT2026_Lab/wiki/06-Annotation).

# 3. Read quantification using featureCount
The output of *featureCounts* is a count matrix that displays the exact number of raw RNA-Seq reads mapped to each gene across all samples, allowing observations of gene activity and the essential data to later conduct a differential expression analysis (DEA).


