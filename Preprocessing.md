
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

---

# FastQC

## FastQC raw Illumina

### R1

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/6bbc0dd5-d643-421f-8a57-4d30fbf0d847" />

### R2

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/951429bd-9eb4-4e63-80b0-ed8079122a9a" />

# Trimmomatic

Input Read Pairs: 20979851 Both Surviving: 20737992 (98.85%) Forward Only Surviving: 147044 (0.70%) Reverse Only Surviving: 88049 (0.42%) Dropped: 6766 (0.03%)


### FastQC with trimmed Illumina, output from Trimmomatic

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/02ea45c1-4b52-4496-b6bb-e9f5d21a0a25" />

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/83a3ce4a-bd29-417d-96de-71896c2dd55d" />

# FastQC RNA
A lot of results, will be summarized with MultiQC
<img width="1200" height="800" alt="fastqc_per_base_sequence_quality_plot" src="https://github.com/user-attachments/assets/51073ef1-6a4f-46bf-aa86-968c41f0dca7" />

After trimming RNA
<img width="1200" height="800" alt="fastqc_per_base_sequence_quality_plot (1)" src="https://github.com/user-attachments/assets/3e1dded7-fd77-4107-a308-1dcb74312cbd" />
