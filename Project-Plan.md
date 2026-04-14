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
* Analyses data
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
* Short read mapping
* Input: Illumina short-reads + FASTA file of genome assembly from Flye
* Output: Sequence Alignment Map (.sam file)

Samtools 
* Convert SAM-file to BAM-file
* Input: .sam file from BWA
* Output: .bam file

Pilon
* Genome polishing and error correction
* Input: FASTA file of genome assembly from Flye + BAM-file from Samtools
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
* Running time: ~

*
* Input:
* Output: 
* Running time: ~

### Annotation



### Differential Expression

# Extra analysis

## Scaffold assembly with HiC data

# Time management plan

# Project Organization

# Bibliography

BUSCO. busco.ezlab.org. (n.d.). _User guide BUSCO v5.7.1._ [online] Available at: https://busco.ezlab.org/busco_userguide.html#interpreting-the-results.

Zhou X, Peng T, Zeng Y, Cai Y, Zuo Q, Zhang L, Dong S and Liu Y (2023) Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Front. Plant Sci. 14:1271357. doi: 10.3389/fpls.2023.1271357
