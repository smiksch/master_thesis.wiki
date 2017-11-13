For a differential coverage binning we are trying to use a crossassembly 

If we Map-back the reads we get
### A:

```shell
bbmap.sh ref=A_B_C_D_all_assembly_124.fasta in=2745_A_run424_TGGTGTCA_S10_L001_L002_R1_2_interleaved.fasta out=map_A_on_crossassembly.sam bamscript=sam2bam_A_on_crossassembly.sh threads=40
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx888609m -cp /bioinf/software/bbmap/bbmap-35.14/current/ align2.BBMap build=1 overwrite=true fastareadlen=500 ref=A_B_C_D_all_assembly_124.fasta in=2745_A_run424_TGGTGTCA_S10_L001_L002_R1_2_interleaved.fasta out=map_A_on_crossassembly.sam bamscript=sam2bam_A_on_crossassembly.sh threads=40
Executing align2.BBMap [build=1, overwrite=true, fastareadlen=500, ref=A_B_C_D_all_assembly_124.fasta, in=2745_A_run424_TGGTGTCA_S10_L001_L002_R1_2_interleaved.fasta, out=map_A_on_crossassembly.sam, bamscript=sam2bam_A_on_crossassembly.sh, threads=40]

BBMap version 35.14
Set threads to 40
Retaining first best site only for ambiguous mappings.
Writing reference.
Executing dna.FastaToChromArrays2 [A_B_C_D_all_assembly_124.fasta, 1, writeinthread=false, genscaffoldinfo=true, retain, waitforwriting=false, gz=true, maxlen=536670912, writechroms=true, minscaf=1, midpad=300, startpad=8000, stoppad=8000, nodisk=false]

Set genScaffoldInfo=true
Writing chunk 1
Writing chunk 2
Writing chunk 3
Set genome to 1

Loaded Reference:	1.712 seconds.
Loading index for chunk 1-3, build 1
No index available; generating from reference genome: /scratch/smiksch/master_thesis/cross_assembly/ref/index/1/chr1-3_index_k13_c2_b1.block
Indexing threads started for block 0-3
Indexing threads finished for block 0-3
Generated Index:	261.919 seconds.
Finished Writing:	7.595 seconds.
Analyzed Index:   	6.881 seconds.
Started output stream:	0.459 seconds.
Cleared Memory:    	0.318 seconds.
Processing reads in single-ended mode.
Started read stream.
Started 40 mapping threads.
Detecting finished threads: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39

   ------------------   Results   ------------------   

Genome:                	1
Key Length:            	13
Max Indel:             	16000
Minimum Score Ratio:  	0.56
Mapping Mode:         	normal
Reads Used:           	20768934	(5103130487 bases)

Mapping:          	577.458 seconds.
Reads/sec:       	35966.13
kBases/sec:      	8837.23


Read 1 data:      	pct reads	num reads 	pct bases	   num bases

mapped:          	 34.6639% 	  7199330 	 34.6863% 	  1770088896
unambiguous:     	 33.5276% 	  6963315 	 33.5509% 	  1712145538
ambiguous:       	  1.1364% 	   236015 	  1.1354% 	    57943358
low-Q discards:  	  0.0000% 	        0 	  0.0000% 	           0

perfect best site:	  9.6058% 	  1995027 	  9.6119% 	   490507154
semiperfect site:	 10.7073% 	  2223793 	 10.7149% 	   546792880

Match Rate:      	      NA 	       NA 	 94.0757% 	  1680403274
Error Rate:      	 60.1256% 	  4986119 	  4.5129% 	    80609972
Sub Rate:        	 59.7249% 	  4952884 	  3.2299% 	    57692789
Del Rate:        	  5.4573% 	   452561 	  0.9034% 	    16135942
Ins Rate:        	  6.3132% 	   523540 	  0.3796% 	     6781241
N Rate:          	  7.6201% 	   631926 	  1.4114% 	    25211592

Total time:     	875.099 seconds.
```

### B:

```shell
$ -> bbmap.sh in=2745_B_run424_GTCCGCGA_S11_L001_L002_R1_2_interleaved.fasta out=map_B_on_crossassembly.sam bamscript=sam2bam_B_on_crossassembly.sh threads=40java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx888415m -cp /bioinf/software/bbmap/bbmap-35.14/current/ align2.BBMap build=1 overwrite=true fastareadlen=500 in=2745_B_run424_GTCCGCGA_S11_L001_L002_R1_2_interleaved.fasta out=map_B_on_crossassembly.sam bamscript=sam2bam_B_on_crossassembly.sh threads=40
Executing align2.BBMap [build=1, overwrite=true, fastareadlen=500, in=2745_B_run424_GTCCGCGA_S11_L001_L002_R1_2_interleaved.fasta, out=map_B_on_crossassembly.sam, bamscript=sam2bam_B_on_crossassembly.sh, threads=40]

BBMap version 35.14
Set threads to 40
Retaining first best site only for ambiguous mappings.
Set genome to 1

Loaded Reference:	7.824 seconds.
Loading index for chunk 1-3, build 1
Generated Index:	12.942 seconds.
Analyzed Index:   	7.650 seconds.
Started output stream:	0.405 seconds.
Cleared Memory:    	0.334 seconds.
Processing reads in single-ended mode.
Started read stream.
Started 40 mapping threads.
Detecting finished threads: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39

   ------------------   Results   ------------------   

Genome:                	1
Key Length:            	13
Max Indel:             	16000
Minimum Score Ratio:  	0.56
Mapping Mode:         	normal
Reads Used:           	25685338	(6310204575 bases)

Mapping:          	711.132 seconds.
Reads/sec:       	36118.97
kBases/sec:      	8873.47


Read 1 data:      	pct reads	num reads 	pct bases	   num bases

mapped:          	 31.6274% 	  8123616 	 31.6474% 	  1997012544
unambiguous:     	 30.5544% 	  7847995 	 30.5750% 	  1929345155
ambiguous:       	  1.0731% 	   275621 	  1.0723% 	    67667389
low-Q discards:  	  0.0000% 	        0 	  0.0000% 	           0

perfect best site:	  8.6445% 	  2220376 	  8.6501% 	   545838394
semiperfect site:	  9.6903% 	  2488985 	  9.6973% 	   611920426

Match Rate:      	      NA 	       NA 	 93.9474% 	  1892918445
Error Rate:      	 59.7402% 	  5646250 	  4.5963% 	    92610155
Sub Rate:        	 59.3285% 	  5607339 	  3.3033% 	    66557428
Del Rate:        	  5.5670% 	   526153 	  0.8863% 	    17857652
Ins Rate:        	  6.5220% 	   616414 	  0.4067% 	     8195075
N Rate:          	  7.7546% 	   732915 	  1.4563% 	    29341596

Total time:     	740.504 seconds.
```

### C:

```shell
$ -> bbmap.sh in=2745_C_run424_run428_GCATGAAC_S12_S7_L001_L002_R1_2_interleaved.fasta out=map_C_on_crossassembly.sam bamscript=sam2bam_C_on_crossassembly.sh threads=40
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx888609m -cp /bioinf/software/bbmap/bbmap-35.14/current/ align2.BBMap build=1 overwrite=true fastareadlen=500 in=2745_C_run424_run428_GCATGAAC_S12_S7_L001_L002_R1_2_interleaved.fasta out=map_C_on_crossassembly.sam bamscript=sam2bam_C_on_crossassembly.sh threads=40
Executing align2.BBMap [build=1, overwrite=true, fastareadlen=500, in=2745_C_run424_run428_GCATGAAC_S12_S7_L001_L002_R1_2_interleaved.fasta, out=map_C_on_crossassembly.sam, bamscript=sam2bam_C_on_crossassembly.sh, threads=40]

BBMap version 35.14
Set threads to 40
Retaining first best site only for ambiguous mappings.
Set genome to 1

Loaded Reference:	8.819 seconds.
Loading index for chunk 1-3, build 1
Generated Index:	12.549 seconds.
Analyzed Index:   	6.811 seconds.
Started output stream:	0.412 seconds.
Cleared Memory:    	0.289 seconds.
Processing reads in single-ended mode.
Started read stream.
Started 40 mapping threads.
Detecting finished threads: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39

   ------------------   Results   ------------------   

Genome:                	1
Key Length:            	13
Max Indel:             	16000
Minimum Score Ratio:  	0.56
Mapping Mode:         	normal
Reads Used:           	30515560	(7518914550 bases)

Mapping:          	794.122 seconds.
Reads/sec:       	38426.80
kBases/sec:      	9468.21


Read 1 data:      	pct reads	num reads 	pct bases	   num bases

mapped:          	 28.1979% 	  8604758 	 28.2144% 	  2121414916
unambiguous:     	 27.1457% 	  8283657 	 27.1627% 	  2042343499
ambiguous:       	  1.0523% 	   321101 	  1.0516% 	    79071417
low-Q discards:  	  0.0000% 	        0 	  0.0000% 	           0

perfect best site:	  7.6397% 	  2331312 	  7.6450% 	   574821964
semiperfect site:	  8.6102% 	  2627457 	  8.6168% 	   647890116

Match Rate:      	      NA 	       NA 	 93.8609% 	  2007554853
Error Rate:      	 59.0916% 	  5990231 	  4.6406% 	    99255132
Sub Rate:        	 58.7054% 	  5951089 	  3.4324% 	    73413631
Del Rate:        	  5.1277% 	   519810 	  0.8157% 	    17445665
Ins Rate:        	  6.1118% 	   619570 	  0.3925% 	     8395836
N Rate:          	  7.9204% 	   802911 	  1.4985% 	    32050596

Total time:     	823.199 seconds.
```

### D:
```shell
$ -> bbmap.sh in=2745_D_run424_run428_GCATGAAC_S13_S8_L001_L002_R1_2_interleaved.fasta out=map_D_on_crossassembly.sam bamscript=sam2bam_D_on_crossassembly.sh threads=40
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx888609m -cp /bioinf/software/bbmap/bbmap-35.14/current/ align2.BBMap build=1 overwrite=true fastareadlen=500 in=2745_D_run424_run428_GCATGAAC_S13_S8_L001_L002_R1_2_interleaved.fasta out=map_D_on_crossassembly.sam bamscript=sam2bam_D_on_crossassembly.sh threads=40
Executing align2.BBMap [build=1, overwrite=true, fastareadlen=500, in=2745_D_run424_run428_GCATGAAC_S13_S8_L001_L002_R1_2_interleaved.fasta, out=map_D_on_crossassembly.sam, bamscript=sam2bam_D_on_crossassembly.sh, threads=40]

BBMap version 35.14
Set threads to 40
Retaining first best site only for ambiguous mappings.
Set genome to 1

Loaded Reference:	6.940 seconds.
Loading index for chunk 1-3, build 1
Generated Index:	12.149 seconds.
Analyzed Index:   	7.395 seconds.
Started output stream:	0.403 seconds.
Cleared Memory:    	0.298 seconds.
Processing reads in single-ended mode.
Started read stream.
Started 40 mapping threads.
Detecting finished threads: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39

   ------------------   Results   ------------------   

Genome:                	1
Key Length:            	13
Max Indel:             	16000
Minimum Score Ratio:  	0.56
Mapping Mode:         	normal
Reads Used:           	31935618	(7886319899 bases)

Mapping:          	857.439 seconds.
Reads/sec:       	37245.33
kBases/sec:      	9197.52


Read 1 data:      	pct reads	num reads 	pct bases	   num bases

mapped:          	 27.9215% 	  8916898 	 27.9354% 	  2203076821
unambiguous:     	 26.8180% 	  8564481 	 26.8325% 	  2116092866
ambiguous:       	  1.1035% 	   352417 	  1.1030% 	    86983955
low-Q discards:  	  0.0000% 	        0 	  0.0000% 	           0

perfect best site:	  7.3653% 	  2352170 	  7.3709% 	   581289431
semiperfect site:	  8.3140% 	  2655134 	  8.3207% 	   656199295

Match Rate:      	      NA 	       NA 	 93.5512% 	  2080476166
Error Rate:      	 59.4148% 	  6274961 	  4.9331% 	   109706286
Sub Rate:        	 59.0544% 	  6236896 	  3.5816% 	    79651316
Del Rate:        	  5.6454% 	   596227 	  0.9359% 	    20813605
Ins Rate:        	  6.6317% 	   700388 	  0.4155% 	     9241365
N Rate:          	  7.9973% 	   844619 	  1.5157% 	    33707974

Total time:     	884.795 seconds.
```

to get the needed .bam files:

```shell
samtools view -bSh1 -@ 40 map_X_on_crossassembly.sam | samtools sort -m 100G -@ 40 -o map_X_on_crossassembly_sorted.bam
samtools index -@ 40 map_X_on_crossassembly_sorted.bam
```

then you can put more bam files in on depth file 
```shell
jgi_summarize_bam_contig_depths map_A_on_crossassembly_sorted.bam map_B_on_crossassembly_sorted.bam map_C_on_crossassembly_sorted.bam map_D_on_crossassembly_sorted.bam
```
