This next part of the project includes evaluations of the de novo assembly as well as the polished one using softwares like *QUAST* and *BUSCO*.

# 1. QUAST
QUAST is a quality assessment tool for genome assemblies. It evaluates the Flye and Pilon assembly and will be able to assess whether the polishing produced an assembly of higher quality. Statistics of the results is seen below in Table 1. 

*Table 1. QUAST assembly statistics comparing the initial de novo Flye assembly with the post-BWA Pilon polished genome assembly.*

| **Statistics without reference** | **Flye** | **Pilon (Polished)** |
| :--- | :---: | :---: |
| No. contigs | 43 | 43 |
| No. contigs (>= 0 bp) | 43 | 43 |
| No. contigs (>= 1000 bp) | 43 | 43 |
| No. contigs (>= 5000 bp) | 36 | 36 |
| No. contigs (>= 10000 bp) | 34 | 35 |
| No. contigs (>= 25000 bp) | 25 | 25 |
| No. contigs (>= 50000 bp) | 18 | 18 |
| Largest contig (bp) | 5 054 216 | 5 064 332 |
| Total length (bp) | 16 823 629 | 16 854 129 |
| Total length (>= 0 bp) | 16 823 629 | 16 854 129 |
| Total length (>= 1000 bp) | 16 823 629 | 16 854 129 |
| Total length (>= 5000 bp) | 16 799 781 | 16 830 248 |
| Total length (>= 10000 bp) | 16 780 217 | 16 820 662 |
| Total length (>= 25000 bp) | 16 625 363 | 16 655 617 |
| Total length (>= 50000 bp) | 16 373 424 | 16 403 140 |
| GC (%) | 42.06 | 41.89 |
| N50 (bp) | 2 073 827 | 2 078 026 |
| N90 (bp) | 366 595 | 367 378 |
| auN | 2 614 920.7 | 2 620 103.4 |
| L50 | 3 | 3 |
| L90 | 10 | 10 |
| **Per base quality** | | |
| No. N's per 100 kbp | 0.00 | 0.00 |
| No. N's | 0 | 0 |

  
From *QUAST* it is seen that the number of contigs, N50, N90, and GC content stayed the same while a slight increase in contig length was observed possibly due to missing deletions being filled in by *Pilon*. This suggests that polishing improved base-level accuracy without affecting the overall structure, order, or organization of the assembly. Moving forward, the *Pilon* assembly will be used. \`Figure 1A\` in the reference article (Zhou X *et al*., 2023), reports a GC ratio of 41.86%, highly consistent with the GC ratio of 41.89% from the polished assembly.

The cumulative length of both assemblies, shown below in Figure 1, shows a high degree of consistency between them. The conclusion that *Pilon* did not introduce any major structural differences can be drawn.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c99eaad1-0683-48ab-a438-32c3600579ac" width="60%" />
</p>

<p align="center">
  <em><strong>Figure 1.</strong> QUAST cumulative length plot between the Flye assembly and the polished Pilon assembly.</em>
</p>

## BUSCO (genome assembly completeness)
  
BUSCO (Benchmarking Universal Single-Copy Orthologs) is a tool to assess “genome assembly completeness based on evolutionarily conserved genes” (Uppsala University VT2026). The pre-computed lineage dataset `embryophyta_odb10` (found at https://busco.ezlab.org/list\_of\_lineages.html) was used with 1 614 conserved plant orthologs (the *N. japonicum* moss is part of the embryophyta).

**Table 2.** *BUSCO completeness assessment of the polished Pilon assembly using the embryophyta_odb10 lineage dataset.*

| BUSCO Status | Count | Percentage (%) |
| :--- | :---: | :---: |
| **Complete BUSCOs (C)** | **150** | **9.3%** |
| &nbsp;&nbsp;&nbsp;&nbsp;*Single-copy (S)* | 148 | 9.2% |
| &nbsp;&nbsp;&nbsp;&nbsp;*Duplicated (D)* | 2 | 0.1% |
| **Fragmented BUSCOs (F)** | **6** | **0.4%** |
| **Missing BUSCOs (M)** | **1 458** | **90.3%** |
| **Total BUSCO groups searched (n)** | **1 614** | **100.0%** |

A score of 9.3% indicates that 9.3% of the expected near-universal single-copy orthologs were found in the assembly when compared to the `embryophyta_odb10` lineage dataset. 

The total length of the Pilon assembly for chromosome 3 was 16,854,129 bp, which corresponds to approximately 8.8% of the complete genome size of 191,608,406 bp reported in \`Table 1\` of the reference article (Zhou X *et al*., 2023). Consequently, the presumably low BUSCO completeness score of 9.3% is proportional to the fraction of the genome that was actually assembled and it seems that the vast majority of the relevant information of chromosome 3 has been assembled. 