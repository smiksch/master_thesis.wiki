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