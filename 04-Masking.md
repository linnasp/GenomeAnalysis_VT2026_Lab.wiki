The next step in the assembly involves identifying and masking repeats and low complexity regions in the genome, such as transposons. According to \`Table 1\` in the reference article (Zhou X *et al*., 2023), 34.74% of the genome is made up out of repeats and 32.34% of transposable elements. This is done before gene annotation in order to prevent annotation software and gene prediction algorithms from mistaking repetitive elements for protein-coding genes resulting in production of false positives genes. The masking is done in two steps with two different softwares; *RepeatModeler* and *RepeatMasker*.

# 1. RepeatModeler

“RepeatModeler is a de novo transposable element (TE) family identification and modeling package” (Hubley R *et al.*, 2026). Therefore, *RepeatModeler* was used in order to create a map of repeated elements in the genome assembly of *N. japonicum*, then used to mask these elements by *RepeatMasker*. RepeatModeler is used in order to generate a library of identified transposable elements tailored to the genome in question. `LTRStruct` (Long Terminal Repeat) was enabled in order to better find longer transposable elements.  Long terminal repeats are among the most abundant transposable elements in plant genomes highlighting the importance of detection.

# 2. RepeatMasker
Afterwards, *RepeatMasker was* used in order to find and mask the repeated sequences. They were softmasked resulting in preservation of sequence information. The repeated elements were simply put to lowercase. The resulting assembly created was then used moving forward. 

The following statistics were produced by *RepeatMasker:*

* **Number of contig**s: 43  
* **Total genome size**: 16,854,129 bp  
* **GC level**: 41.89 %  
* **Bases masked**: 560,373 bp (21.12 %)

Around 21% of the bases were masked. From the article, it was estimated that 34.74% of the genome consisted of repeats. It is possible that the software did not find all the repeated elements or that chromosome 3 simply contains a lower amount of them. 

7.13% of the sequence were classified as retroelements, 7.13% as LTR elements, 0.78% as DNA transposons while 12.29% were unclassified and 20.19% total interspersed repeats        