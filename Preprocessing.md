The raw data for chromosome 3 was accessed. The DNA analysis utilises Illumina short-reads and Nanopore long-reads while RNA-seq additionally requires RNA from samples of the moss before and after exposure to heat. Using software *FastQC,* the quality of the reads were evaluated. The reads were trimmed using software *Trimmomatic*.

# 1. Quality control of Nanopore long-reads
The long-reads were already clean and require no preprocessing.

# 2. Quality control of raw Illumina short-reads
## 2.1. FastQC
The Illumina short-reads were assessed using *FastQC*. The per base sequence quality and per base sequence content for R1 and R2 can be seen below. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/3d58e25a-ee50-4497-a399-d0a57e9f51b1" width="45%" />
  <img src="https://github.com/user-attachments/assets/2e2701c4-d330-4828-ab42-4c51780eb80e" width="45%" />
</p>

<p align="center">
  <strong>a)</strong> Per base sequence quality &nbsp;&nbsp;&nbsp;
  <strong>b)</strong> Per base sequence content
</p>

<p align="center">
  <em><strong>Figure 1.</strong> Quality control of raw Illumna Forward Reads (R1) using FastQC showcasing (a) per base sequence quality and (b) per base sequence content.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/d3e50e6c-a48f-4597-bf15-e59f206f6df8" width="45%" />
  <img src="https://github.com/user-attachments/assets/03524e33-fd4e-41b9-a070-cbbbc0eb2cda" width="45%" />
</p>

<p align="center">
  <strong>a)</strong> Per base sequence quality &nbsp;&nbsp;&nbsp;
  <strong>b)</strong> Per base sequence content
</p>

<p align="center">
  <em><strong>Figure 2.</strong> Quality control of raw Illumina Reverse Reads (R2) using FastQC showcasing (a) per base sequence quality and (b) per base sequence content.</em>
</p>

## 2.2 Trimmomatic
Using *Trimmomatic* the Illumina raw reads were trimmed. If bases at the end and beginning had a Phred quality score lower than 3, they were cut off. The sliding window (over 4 bases) clipped reads with a lower Phred score than 15\. 

| Phred Quality Score	 | Base call accuracy |
| :---- | :---- |
| 3 | 50% |
| 15 | 96.8% |

After trimming, the following statistics were given:

* **Total input**: 20,979,851 raw read pairs.  
* **Both surviving (paired)**: 20,737,992 pairs (98.85%) retained for downstream analysis.  
* **Forward only surviving**: 147,044 reads (0.70%) retained as single-end.  
* **Reverse only surviving**: 88,049 reads (0.42%) retained as single-end.  
* **Dropped**: 6,766 pairs (0.03%) discarded due to low quality or short length.

## 2.3 FastQC after trimmming
After trimming, *FastQC* was used again in order to assess the improvement in read quality. The result is seen below.

<p align="center">
  <img src="https://github.com/user-attachments/assets/6d13c713-c18b-4c0c-aaf1-b2f7263713a5" width="45%" />
  <img src="https://github.com/user-attachments/assets/192b7d2c-6b28-49ca-a3ca-7e96e67061f8" width="45%" />
</p>

<p align="center">
  <strong>a)</strong> Per base sequence quality &nbsp;&nbsp;&nbsp;
  <strong>b)</strong> Per base sequence content
</p>

<p align="center">
  <em><strong>Figure 3.</strong> Quality control of trimmed Illumina Forward Reads (R1) using FastQC showcasing (a) per base sequence quality and (b) per base sequence content. After trimming, FastQC was used again in order to assess the improvement in read quality.</em>
</p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/66564027-3e47-498b-ae92-ed212d5c0460" width="45%" />
  <img src="https://github.com/user-attachments/assets/70c92ce3-41ea-47dc-bd0a-695e44909daa" width="45%" />
</p>

<p align="center">
  <strong>a)</strong> Per base sequence quality &nbsp;&nbsp;&nbsp;
  <strong>b)</strong> Per base sequence content
</p>

<p align="center">
  <em><strong>Figure 4.</strong> Quality control of trimmed Illumina Reverse Reads (R2) using FastQC showcasing (a) per base sequence quality and (b) per base sequence content. After trimming, FastQC was used again in order to assess the improvement in read quality.</em>
</p>

No bigger changes after trimming were observed. It can be explained by the fact that both the R1 and R2 before trimming, had zero sequences that were flagged as poor quality. Slight improvements can be seen for per base sequence quality. 

# 3. Quality control of RNA-seq
Following the same steps as above, quality control was conducted of the RNA sequences before and after trimming. In total, 6 samples were used; 3 control and 3 after exposure to heat. *MultiQC*, a software used to create plots from multiple analyses, was used to summarise the results. Looking at the mean quality scores of all the samples, before and after trimming, it is seen that while the overall quality remained consistently high, the end of the samples have seen improvement.

<p align="center">
  <img src="https://github.com/user-attachments/assets/90af0275-da72-492f-b7df-43823f4bc6c8" width="48%" />
  <img src="https://github.com/user-attachments/assets/593ae5c2-f66f-4f2a-b21b-60403edee84e" width="48%" />
</p>

<p align="center">
  <strong>a)</strong> Before trimming &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <strong>b)</strong> After trimming
</p>

<p align="center">
  <em><strong>Figure 4.</strong> MultiQC summary of per base sequence quality for RNA-seq samples (a) before trimming and (b) after trimming. Trimming effectively improved the quality scores, particularly at the end of the sequence.</em>
</p>
