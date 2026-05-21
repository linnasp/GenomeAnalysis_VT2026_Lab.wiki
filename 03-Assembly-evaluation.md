This next part of the project includes evaluations of the de novo assembly as well as the polished one using softwares like *QUAST* and *BUSCO*.

# 1. QUAST
QUAST is a quality assessment tool for genome assemblies. It evaluates the Flye and Pilon assembly and will be able to assess whether the polishing produced an assembly of higher quality. Statistics of the results is seen below in Table 1. 



## Quast
All statistics are based on contigs of size >= 500 bp, unless otherwise noted (e.g., "# contigs (>= 0 bp)" and "Total length (>= 0 bp)" include all contigs).

Table 1
 
Statistics without reference Flye   Pilon (polished)  (title)
# contigs                   43         43       
# contigs (>= 0 bp)         43         43       
# contigs (>= 1000 bp)      43         43       
# contigs (>= 5000 bp)      36         36       
# contigs (>= 10000 bp)     34         35       
# contigs (>= 25000 bp)     25         25       
# contigs (>= 50000 bp)     18         18       
Largest contig              5054216    5064332  
Total length                16823629   16854129 
Total length (>= 0 bp)      16823629   16854129 
Total length (>= 1000 bp)   16823629   16854129 
Total length (>= 5000 bp)   16799781   16830248 
Total length (>= 10000 bp)  16780217   16820662 
Total length (>= 25000 bp)  16625363   16655617 
Total length (>= 50000 bp)  16373424   16403140 
GC (%)                      42.06      41.89    
N50                         2073827    2078026  
N90                         366595     367378   
auN                         2614920.7  2620103.4
L50                         3          3        
L90                         10         10  
Per base quality (title)     
# N's per 100 kbp           0.00       0.00  
# N's           0.00       0.00   

All statistics are based on contigs of size >= 500 bp, unless otherwise noted (e.g., "# contigs (>= 0 bp)" and "Total length (>= 0 bp)" include all contigs).

All statistics are based on contigs of size >= 500 bp, unless otherwise noted (e.g., "\# contigs (>= 0 bp)" and "Total length (>= 0 bp)" include all contigs).

| **Statistics without reference**| **Flye** | **Pilon (Polished)** |
| \# contigs | 43 | 43 |
| \# contigs (>= 0 bp) | 43 | 43 |
| \# contigs (>= 1000 bp) | 43 | 43 |
| \# contigs (>= 5000 bp) | 36 | 36 |
| \# contigs (>= 10000 bp) | 34 | 35 |
| \# contigs (>= 25000 bp) | 25 | 25 |
| \# contigs (>= 50000 bp) | 18 | 18 |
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
| \# N's per 100 kbp | 0.00 | 0.00 |
| \# N's | 0 | 0 |

*Table 1. QUAST assembly statistics comparing the initial de novo Flye assembly (draft) with the post-BWA Pilon polished genome assembly.*

## BUSCO

C:9.3%[S:9.2%,D:0.1%],F:0.4%,M:90.3%,n:1614	   
	150	Complete BUSCOs (C)			   
	148	Complete and single-copy BUSCOs (S)	   
	2	Complete and duplicated BUSCOs (D)	   
	6	Fragmented BUSCOs (F)			   
	1458	Missing BUSCOs (M)			   
	1614	Total BUSCO groups searched		   

Assembly Statistics:
	43	Number of scaffolds
	43	Number of contigs
	16854129	Total length
	0.000%	Percent gaps
	2 MB	Scaffold N50
	2 MB	Contigs N50


Dependencies and versions:
	hmmsearch: 3.4
	bbtools: None
	makeblastdb: 2.16.0+
	tblastn: 2.16.0+
	augustus: 3.5.0
	gff2gbSmallDNA.pl: None
	new_species.pl: None
	etraining: None
	python: sys.version_info(major=3, minor=12, micro=3, releaselevel='final', serial=0)
	busco: 5.8.2

16/191.61x100=8.350
