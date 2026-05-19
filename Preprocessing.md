The raw data for chromosome 3 was accessed. Using software *FastQC*.   


### Quality Control of Forward Reads (R1)

<figure>
  <table style="border: none; border-collapse: collapse; width: 100%; max-width: 650px; margin: 0 auto;">
    <tr style="border: none;">
      <td style="border: none; text-align: center; width: 50%; padding: 10px;">
        <strong>a) Before Trimmomatic</strong><br>
        <img width="100%" style="max-width: 300px; height: auto; margin-top: 5px;" alt="R1 Before Trimmomatic" src="https://github.com/user-attachments/assets/6bbc0dd5-d643-421f-8a57-4d30fbf0d847" />
      </td>
      <td style="border: none; text-align: center; width: 50%; padding: 10px;">
        <strong>b) After Trimmomatic</strong><br>
        <img width="100%" style="max-width: 300px; height: auto; margin-top: 5px;" alt="R1 After Trimmomatic" src="https://github.com/user-attachments/assets/02ea45c1-4b52-4496-b6bb-e9f5d21a0a25" />
      </td>
    </tr>
  </table>
  <figcaption style="max-width: 650px; margin: 15px auto 0 auto; font-style: italic; text-align: left;">
    <strong>Figure 1.</strong> MultiQC summary of per base sequence quality for Forward reads (R1) (a) before and (b) after quality trimming with Trimmomatic. The trimming removes low-quality bases at the read ends, resulting in an improved overall quality score.
  </figcaption>
</figure>

---

### Quality Control of Reverse Reads (R2)

<figure>
  <table style="border: none; border-collapse: collapse; width: 100%; max-width: 650px; margin: 0 auto;">
    <tr style="border: none;">
      <td style="border: none; text-align: center; width: 50%; padding: 10px;">
        <strong>a) Before Trimmomatic</strong><br>
        <img width="100%" style="max-width: 300px; height: auto; margin-top: 5px;" alt="R2 Before Trimmomatic" src="https://github.com/user-attachments/assets/951429bd-9eb4-4e63-80b0-ed8079122a9a" />
      </td>
      <td style="border: none; text-align: center; width: 50%; padding: 10px;">
        <strong>b) After Trimmomatic</strong><br>
        <img width="100%" style="max-width: 300px; height: auto; margin-top: 5px;" alt="R2 After Trimmomatic" src="https://github.com/user-attachments/assets/83a3ce4a-bd29-417d-96de-71896c2dd55d" />
      </td>
    </tr>
  </table>
  <figcaption style="max-width: 650px; margin: 15px auto 0 auto; font-style: italic; text-align: left;">
    <strong>Figure 2.</strong> MultiQC summary of per base sequence quality for Reverse reads (R2) (a) before and (b) after quality trimming with Trimmomatic. Note the characteristic lower initial quality of R2 compared to R1, which is successfully rectified post-trimming.
  </figcaption>
</figure>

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
