# Aim

The aim of the project is to reconstruct part of the genome (from chromosome 3) of the moss _Niphotrichum japonicum_, as well as study genes expressed during heat stress. This is done by following a similair pipeline as the article written by Zhou _et al._ (2023). 

The project will include an assembly, preprocessing, annotation, evaluation, and differential gene expression using RNA-Seq data. 

# Data

The data that will be used during the project focuses on chromosome 3 of _N. japonicum_, and has been given to us. 

The data set includes:
* Genomic data from chromosome 3
* Transcriptomic data
* Whole genome

The genomic data will be used in this project and consists of sequencing reads from chromosome 3 generated using different sequencing technologies.

* Long-reads (Nanopore):
  + Clean and require no preprocessing
  + FASTQ format
* Short-reads (Illumina):
  + Require preprocessing
  + FASTQ format
  + Paired-end sequencing data where R1 and R2 correspond to forward and reverse reads
* Hi-C data (for chromosome construction):
  + FASTQ format
  + Paired-end sequencing data where R1 and R2 correspond to forward and reverse reads

The differential expression analysis will use transcriptomic data obtained from RNA sequencing at different times during varying levels of heat stress.

# Pipeline

### Preprocessing

The first step is preprocessing of the reads, including trimming and conducting quality control. Quality control will be done before and after trimming, using the software FastQC. Trimming will be done using Trimmomatic.

FastQC
* Quality control 
* Input: Raw Illumina sequencing reads (FASTQ files)
* Output: Quality report
* Running time: ~ 10 min

Trimmomatic
* Trims sequences e.g. by removing adaptors and low quality bases
* Input: Raw Illumina sequencing reads (FASTQ files)
* Output: Four FASTQ files
* Running time: ~ 1hr per file

### DNA assembly

The DNA assembly will then be preformed using Nanopore long-reads an dpolished with Illumina short-reads. The long-reads are assembled using the software Flye, and is then polished with the help of Pilon. In order to use the short-reads for polising, they are first mapped to the assembled long-reads using BWA.

Flye
* Assembler
* Input: Nanopore long-reads (FASTQ files)
* Output: FASTA file containing the assembled contigs + Final repeat graph + Extra information (.txt file)
* Running time: ~ 48 hr

BWA
* Short-read mapping
* Input: Illumina short-reads + FASTA file of genome assembly from Flye
* Output: Sequence Alignment Map (.sam file)

SAMtools 
* Convert SAM-file to BAM-file
* Input: .sam file from BWA
* Output: .bam file

Pilon
* Genome polishing and error correction
* Input: FASTA file of genome assembly from Flye + BAM-file from SAMtools
* Output: FASTA file containing the improved representation of the genome (pilon.fasta)
* Running time: ~ 24 h

## Assembly evaluation

The assembly is then evaluatied using Quast and BUSCO. 

Quast
* Evaluate genome assembly using assembly statistics
* Input: Genom assemly (Flye output [FASTA file]) + Polished genome assembly (Pilon output [FASTA file])
* Output: HTML version of the report ( + other files)
* Running time: < 15 min

BUSCO
* Evaluate genome assembly
* Input: Polished genome assembly (Pilon output [FASTA file]) + Full genome of _N. japonicum_ (FASTQ file)
* Output: "Quantitative assessment of the completeness in terms of expected gene content of the genome assembly" (BUSCO, n.d)
* Running time: ~ 30 min

### Annotation

Using the assembled genome, the different genetic elements are annoted using BRAKER3. BRAKER3 requires softmasking first. Afterwards, eggNOGmapper is used for functional annotation.

RepeatMasker
* Softmasking for annotation
* Input: FASTA file containing the improved representation of the genome (pilon.fasta)
* Output: Softmasked FASTA file
* Running time: ~ 32 h

BRAKER3
* Gene prediction and structural annotation
* Input: Softmasked FASTA file (output of RepeatMasker)
* Output: Map of annotation files 
* Running time: ~ 32 h

eggNOGmapper 
* Functional annotation of predicted genes
* Input: Predicted protein sequences (BRAKER3 output)
* Output: Annotation files
* Running time: ~ 18 h

### Differential Expression

The RNA-seq analysis will be conducted first by mapping the sequences using STAR, followed by counting reads mapping to genomic features using featureCounts. Then, Deseq2 will be used to conduct the differential expression analysis.

STAR
* Mapping
* Input: Trimmed RNA-seq reads (FASTQ files) + Polished genome assembly (Pilon output [FASTA file])
* Output: BAM file
* Running time: ~ 30 min

featureCounts
* Quantification of gene expression
* Input: BAM file (STAR output) + Gene annotation file (output from BRAKER3 or eggNOGmapper)
* Output: Count table conting the number of reads mapped
* Running time: ~ 12 h

Deseq2
* Differential expression analysis (R package)
* Input: Counts table (output from featureCounts)
* Output: Information for biologial analysis
* Running time: ~ few minutes

# Extra analysis

If there is time, scaffold assembly with Hi-C data will be done. 

# Time management plan

The estimated times are based on the times from the individual softwares with some added buffer time. 

| Date       | Analysis                | Step / Description                | Software       | Estimated time | Deadline   | Status |
|------------|------------------------|----------------------------------|----------------|----------------|------------|--------|
| 2026-04-15 | Preprocessing          | Quality control                  | FastQC         | 20 min         |            |        |
| 2026-04-15 | Preprocessing          | Read trimming                    | Trimmomatic    | 2 h            |            |        |
| 2026-04-15 | Preprocessing          | Quality control                  | FastQC         | 20 min         |            |        |
| 2026-04-15 | DNA assembly           | Assemble long-reads              | Flye           | 54 h           | 2026-04-16 |        |
| 2026-04-18 | DNA assembly           | Map short-reads                  | BWA            | 2 h        | 2026-04-16 |        |
| 2026-04-18 | DNA assembly           | Convert SAM to BAM               | SAMtools       | 1 h       | 2026-04-16 |        |
| 2026-04-18 | DNA assembly           | Genome polishing                 | Pilon          | 30 h           | 2026-04-16 |        |
| 2026-04-21 | Assembly evaluation    | Assembly quality assessment      | Quast          | 20 min         | 2026-04-21 |        |
| 2026-04-21 | Assembly evaluation    | Evalutation          | BUSCO          | 1 h            | 2026-04-21 |        |
| 2026-04-21 | Annotation             | Repeat masking                   | RepeatMasker   | 48 h           | 2026-04-28 |        |
| 2026-04-24 | Annotation             | Gene prediction                  | BRAKER3        | 48 h           | 2026-04-28 |        |
| 2026-04-26 | Annotation             | Functional annotation            | eggNOGmapper   | 24 h           | 2026-04-28 |        |
| 2026-05-13 | Differential Expression| RNA-seq mapping                  | STAR           | 1 h            | 2026-05-19 |        |
| 2026-05-13 | Differential Expression| Read counting                    | featureCounts  | 12 h           | 2026-05-19 |        |
| 2026-05-13 | Differential Expression| Differential expression analysis | DESeq2         | 1 h            | 2026-05-19 |        |

# Project Organization

Data will follow the ISO 8601 standard format, and dates will be written as YYYY-MM-DD. It can be found after logging in to UPPMAX at the following link: /crex/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/. Large files will be stored on UPPMAX. 

Generative AI was used in order to create te following structure of sorting the data.
```
├── data/
│   ├── meta_data/
│   ├── raw_data/
├── results/
│   ├── 01_preprocessing/
│   ├── 02_assembly/
│   ├── 03_polishing/
│   ├── 04_evaluation/
│   ├── 05_masking/
│   ├── 06_annotation/
│   └── 07_rnaseq/
├── code/
└── logs/
```              

README.md file will be describing pipeline. A README-file will also be present in each subfolder as well. 

# Bibliography

BUSCO. busco.ezlab.org. (n.d.). _User guide BUSCO v5.7.1._ [online] Available at: https://busco.ezlab.org/busco_userguide.html#interpreting-the-results.

Zhou X, Peng T, Zeng Y, Cai Y, Zuo Q, Zhang L, Dong S and Liu Y (2023) Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Front. Plant Sci. 14:1271357. doi: 10.3389/fpls.2023.1271357
