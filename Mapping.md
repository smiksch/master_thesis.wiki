## 28.09.17
 Mapping reads on the assembled contigs with bbmap:

### Test:

```shell
$ -> /bioinf/software/bbmap/bbmap-35.14/bbmap.sh in=2745_A_run424_TGGTGTCA_S10_L001_R1_2_interleaved.fasta ref=test_idba_ud_inter_187/contig.fa path=/scratch/smiksch/master_thesis t=40
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx778603m -cp /bioinf/software/bbmap/bbmap-35.14/current/ align2.BBMap build=1 overwrite=true fastareadlen=500 in=2745_A_run424_TGGTGTCA_S10_L001_R1_2_interleaved.fasta ref=test_idba_ud_inter_187/contig.fa path=/scratch/smiksch/master_thesis t=40
Executing align2.BBMap [build=1, overwrite=true, fastareadlen=500, in=2745_A_run424_TGGTGTCA_S10_L001_R1_2_interleaved.fasta, ref=test_idba_ud_inter_187/contig.fa, path=/scratch/smiksch/master_thesis, t=40]

BBMap version 35.14
Set threads to 40
Retaining first best site only for ambiguous mappings.
No output file.
NOTE:   Ignoring reference file because it already appears to have been processed.
NOTE:   If you wish to regenerate the index, please manually delete /scratch/smiksch/master_thesis/ref/genome/1/summary.txt
Set genome to 1

Loaded Reference:       0.982 seconds.
Loading index for chunk 1-1, build 1
Generated Index:        2.053 seconds.
Analyzed Index:         3.615 seconds.
Cleared Memory:         0.542 seconds.
Processing reads in single-ended mode.
Started read stream.
Started 40 mapping threads.
Detecting finished threads: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39

   ------------------   Results   ------------------

Genome:                 1
Key Length:             13
Max Indel:              16000
Minimum Score Ratio:    0.56
Mapping Mode:           normal
Reads Used:             10124442        (2487089718 bases)

Mapping:                104.446 seconds.
Reads/sec:              96934.60
kBases/sec:             23812.18


Read 1 data:            pct reads       num reads       pct bases          num bases

mapped:                  11.4624%         1160501        11.4715%          285306603
unambiguous:             11.3603%         1150165        11.3695%          282769063
ambiguous:                0.1021%           10336         0.1020%            2537540
low-Q discards:           0.0000%               0         0.0000%                  0

perfect best site:        1.9447%          196885         1.9469%           48419996
semiperfect site:         2.3239%          235278         2.3268%           57868863

Match Rate:                   NA               NA        91.3975%          265815282
Error Rate:              64.6746%          925434         6.8081%           19800366
Sub Rate:                64.3890%          921347         4.4432%           12922357
Del Rate:                 5.8717%           84019         1.9006%            5527693
Ins Rate:                 7.2662%          103973         0.4643%            1350316
N Rate:                   8.9577%          128176         1.7944%            5218648

Total time:             111.762 seconds.
_________________________________
```

## Dataset:

mapping with bbmap:
```shell
bbmap.sh ref=/scratch/smiksch/assembly_out/idba_ud_out_X/contig.fa  in=/scratch/smiksch/for_assembly/2745_X_reads.fasta out=mapping_out_X nodisk threads=60
```

### A
```shell
   ------------------   Results   ------------------

Genome:                 1
Key Length:             13
Max Indel:              16000
Minimum Score Ratio:    0.56
Mapping Mode:           normal
Reads Used:             20768934        (5103130487 bases)

Mapping:                213.346 seconds.
Reads/sec:              97348.55
kBases/sec:             23919.49


Read 1 data:            pct reads       num reads       pct bases          num bases

mapped:                  17.7012%         3676351        17.7149%          904012656
unambiguous:             17.4030%         3614408        17.4168%          888801489
ambiguous:                0.2982%           61943         0.2981%           15211167
low-Q discards:           0.0000%               0         0.0000%                  0

perfect best site:        3.5052%          728000         3.5087%          179051643
semiperfect site:         4.0140%          833666         4.0183%          205061406

Match Rate:                   NA               NA        92.7933%          847090102
Error Rate:              64.9576%         2844079         5.6804%           51855334
Sub Rate:                64.6271%         2829609         4.2334%           38645377
Del Rate:                 6.0095%          263117         0.9712%            8865828
Ins Rate:                 7.4104%          324453         0.4759%            4344129
N Rate:                   7.8653%          344373         1.5263%           13933048
```

### B
```shell
   ------------------   Results   ------------------

Genome:                 1
Key Length:             13
Max Indel:              16000
Minimum Score Ratio:    0.56
Mapping Mode:           normal
Reads Used:             25685338        (6310204575 bases)

Mapping:                250.377 seconds.
Reads/sec:              102586.74
kBases/sec:             25202.83


Read 1 data:            pct reads       num reads       pct bases          num bases

mapped:                  16.3498%         4199498        16.3628%         1032523574
unambiguous:             16.0062%         4111255        16.0194%         1010854749
ambiguous:                0.3436%           88243         0.3434%           21668825
low-Q discards:           0.0000%               0         0.0000%                  0

perfect best site:        3.1525%          809728         3.1558%          199136260
semiperfect site:         3.6648%          941329         3.6691%          231524688

Match Rate:                   NA               NA        92.6088%          965706191
Error Rate:              64.5150%         3259954         5.7934%           60412910
Sub Rate:                64.1538%         3241703         4.2497%           44315404
Del Rate:                 6.4565%          326249         0.9836%           10256279
Ins Rate:                 8.1416%          411396         0.5602%            5841227
N Rate:                   8.1145%          410028         1.5977%           16660752
```

### C
```shell
  ------------------   Results   ------------------

Genome:                 1
Key Length:             13
Max Indel:              16000
Minimum Score Ratio:    0.56
Mapping Mode:           normal
Reads Used:             30515560        (7518914550 bases)

Mapping:                272.392 seconds.
Reads/sec:              112028.21
kBases/sec:             27603.31


Read 1 data:            pct reads       num reads       pct bases          num bases

mapped:                  14.6642%         4474858        14.6740%         1103324481
unambiguous:             14.2398%         4345350        14.2499%         1071437373
ambiguous:                0.4244%          129508         0.4241%           31887108
low-Q discards:           0.0000%               0         0.0000%                  0

perfect best site:        2.8597%          872652         2.8624%          215224852
semiperfect site:         3.3311%         1016507         3.3347%          250730549

Match Rate:                   NA               NA        92.6734%         1031585989
Error Rate:              63.9852%         3461599         5.7428%           63925235
Sub Rate:                63.6212%         3441906         4.3285%           48181913
Del Rate:                 5.8034%          313964         0.8820%            9817469
Ins Rate:                 7.4998%          405737         0.5324%            5925853
N Rate:                   8.1190%          439236         1.5839%           17630726
```

### D
```shell
   ------------------   Results   ------------------

Genome:                 1
Key Length:             13
Max Indel:              16000
Minimum Score Ratio:    0.56
Mapping Mode:           normal
Reads Used:             31935618        (7886319899 bases)

Mapping:                325.266 seconds.
Reads/sec:              98182.94
kBases/sec:             24245.72


Read 1 data:            pct reads       num reads       pct bases          num bases

mapped:                  15.2344%         4865214        15.2429%         1202102678
unambiguous:             14.7565%         4712592        14.7652%         1164429523
ambiguous:                0.4779%          152622         0.4777%           37673155
low-Q discards:           0.0000%               0         0.0000%                  0

perfect best site:        2.8909%          923216         2.8934%          228181254
semiperfect site:         3.3657%         1074855         3.3689%          265683080

Match Rate:                   NA               NA        92.3608%         1123156308
Error Rate:              64.3686%         3794172         6.0935%           74100479
Sub Rate:                64.0177%         3773493         4.3782%           53241603
Del Rate:                 6.7820%          399762         1.1472%           13950360
Ins Rate:                 8.3751%          493668         0.5681%            6908516
N Rate:                   7.9612%          469267         1.5457%           18796251
```

getting something out of .sam file from bbmap
```shell
/bioinf/software/bbmap/bbmap-35.14/pileup.sh in=mapping_out_A.sam out=depth_bbmap.txt hist=hist_bbmap_A.txt
```