# quality trimming and Merging with bbtools
## 21.09.2017
```shell
bbmerge.sh in=2745_A_run424_TGGTGTCA_S10_L001_R1_001.fastq.gz in2=2745_A_run424_TGGTGTCA_S10_L001_R2_001.fastq.gz out=2745_A_run424_TGGTGTCA_S10_L001_merged_q21_o16.fastq.gz qtrim=r trimq=21 minlength=230 useoverlap=t merge=t minoverlap=16 strict=r
```

output:

```shell
Total time: 79.428 seconds.

Pairs:                  19626411
Joined:                 3022624         15.401%
Ambiguous:              10100604        51.464%
No Solution:            164             0.001%
Too Short:              0               0.000%

Avg Insert:             387.7
Standard Deviation:     63.0
Mode:                   432

Insert range:           35 - 488
90th percentile:        461
75th percentile:        438
50th percentile:        400
25th percentile:        347
10th percentile:        293
```
try to alter parameters:
```shell
BBMerge version 8.0
Revised arguments: [in=2745_A_run424_TGGTGTCA_S10_L001_R1_001.fastq.gz, in2=2745_A_run424_TGGTGTCA_S10_L001_R2_001.fastq.gz, out=2745_A_run424_TGGTGTCA_S10_L001_merged_q21_o10.fastq.gz, qtrim=r, trimq=21, minlength=230, useoverlap=t, merge=t, minoverlap=10]

Writing mergable reads merged.
Started output threads.
Finished reading
Total time: 71.180 seconds.

Pairs:                  19626411
Joined:                 3126957         15.932%
Ambiguous:              9996271         50.933%
No Solution:            164             0.001%
Too Short:              0               0.000%

Avg Insert:             390.3
Standard Deviation:     63.7
Mode:                   438

Insert range:           35 - 493
90th percentile:        464
75th percentile:        441
50th percentile:        403
25th percentile:        349
10th percentile:        295

BBMerge version 8.0
Revised arguments: [in=2745_A_run424_TGGTGTCA_S10_L001_R1_001.fastq.gz, in2=2745_A_run424_TGGTGTCA_S10_L001_R2_001.fastq.gz, out=2745_A_run424_TGGTGTCA_S10_L001_merged_q25_o16.fastq.gz, qtrim=r, trimq=25, minlength=230, useoverlap=t, merge=t, minoverlap=16]

Writing mergable reads merged.
Started output threads.
Finished reading
Total time: 71.759 seconds.

Pairs:                  19626411
Joined:                 2309020         11.765%
Ambiguous:              7954556         40.530%
No Solution:            25              0.000%
Too Short:              0               0.000%

Avg Insert:             380.0
Standard Deviation:     61.3
Mode:                   426

Insert range:           35 - 488
90th percentile:        452
75th percentile:        428
50th percentile:        391
25th percentile:        339
10th percentile:        288
```
for the first tests i will use this parameters:
```shell
BBMerge version 8.0
Revised arguments: [in=2745_A_run424_TGGTGTCA_S10_L001_R1_001.fastq.gz, in2=2745_A_run424_TGGTGTCA_S10_L001_R2_001.fastq.gz, out=2745_A_run424_TGGTGTCA_S10_L001_merged_q21_o16.fastq.gz, qtrim=r, trimq=21, minlength=230, useoverlap=t, merge=t, minoverlap=16]

Writing mergable reads merged.
Started output threads.
Finished reading
Total time: 69.582 seconds.

Pairs:                  19626411
Joined:                 3022624         15.401%
Ambiguous:              10100604        51.464%
No Solution:            164             0.001%
Too Short:              0               0.000%

Avg Insert:             387.7
Standard Deviation:     63.0
Mode:                   432

Insert range:           35 - 488
90th percentile:        461
75th percentile:        438
50th percentile:        400
25th percentile:        347
10th percentile:        293
```
second Sample A:
```shell
BBMerge version 8.0
Revised arguments: [in=2745_A_run424_TGGTGTCA_S10_L002_R1_001.fastq.gz, in2=2745_A_run424_TGGTGTCA_S10_L002_R2_001.fastq.gz, out=2745_A_run424_TGGTGTCA_S10_L002_merged_q21_o16.fastq.gz, qtrim=r, trimq=21, minlength=230, useoverlap=t, merge=t, minoverlap=16]

Writing mergable reads merged.
Started output threads.
Finished reading
Total time: 71.595 seconds.

Pairs:                  18971802
Joined:                 3012478         15.879%
Ambiguous:              9920318         52.290%
No Solution:            240             0.001%
Too Short:              0               0.000%

Avg Insert:             388.8
Standard Deviation:     63.2
Mode:                   432

Insert range:           35 - 488
90th percentile:        462
75th percentile:        439
50th percentile:        401
25th percentile:        348
10th percentile:        294
```


# Real data aplication:
## A
```shell
$ -> /bioinf/software/bbmap/bbmap-35.14/bbduk.sh qtrim=r trimq=21 minlength=230 interleaved=t in=2745_A_run424_TGGTGTCA_S10_L002_R1_001.fastq.gz in2=2745_A_run424_TGGTGTCA_S10_L002_R2_001.fastq.gz out=2745_A_run424_TGGTGTCA_S10_L002_R1_2_interleaved.fasta
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx444304m -Xms444304m -cp /bioinf/software/bbmap/bbmap-35.14/current/ jgi.BBDukF qtrim=r trimq=21 minlength=230 interleaved=t in=2745_A_run424_TGGTGTCA_S10_L002_R1_001.fastq.gz in2=2745_A_run424_TGGTGTCA_S10_L002_R2_001.fastq.gz out=2745_A_run424_TGGTGTCA_S10_L002_R1_2_interleaved.fasta
Executing jgi.BBDukF [qtrim=r, trimq=21, minlength=230, interleaved=t, in=2745_A_run424_TGGTGTCA_S10_L002_R1_001.fastq.gz, in2=2745_A_run424_TGGTGTCA_S10_L002_R2_001.fastq.gz, out=2745_A_run424_TGGTGTCA_S10_L002_R1_2_interleaved.fasta]

BBDuk version 35.14
Set INTERLEAVED to true
Reset INTERLEAVED to false because paired input files were specified.
Initial:
Memory: max=446474m, free=430168m, used=16306m

Input is being processed as paired
Started output streams: 0.119 seconds.
Processing time:                59.317 seconds.

Input:                          37943604 reads          9484639844 bases.
QTrimmed:                       32261859 reads (85.03%)         6868599075 bases (72.42%)
Result:                         10644492 reads (28.05%)         2616040769 bases (27.58%)

Time:                           59.444 seconds.
Reads Processed:      37943k    638.31k reads/sec
Bases Processed:       9484m    159.56m bases/sec
_________________________________
```
## B
```shell
$ -> /bioinf/software/bbmap/bbmap-35.14/bbduk.sh qtrim=r trimq=21 minlength=230 interleaved=t in=2745_B_run424_GTCCGCGA_S11_L001_R1_001.fastq.gz in2=2745_B_run424_GTCCGCGA_S11_L001_R2_001.fastq.gz out=2745_B_run424_GTCCGCGA_S11_L001_R1_2_interleaved.fasta
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx444304m -Xms444304m -cp /bioinf/software/bbmap/bbmap-35.14/current/ jgi.BBDukF qtrim=r trimq=21 minlength=230 interleaved=t in=2745_B_run424_GTCCGCGA_S11_L001_R1_001.fastq.gz in2=2745_B_run424_GTCCGCGA_S11_L001_R2_001.fastq.gz out=2745_B_run424_GTCCGCGA_S11_L001_R1_2_interleaved.fasta
Executing jgi.BBDukF [qtrim=r, trimq=21, minlength=230, interleaved=t, in=2745_B_run424_GTCCGCGA_S11_L001_R1_001.fastq.gz, in2=2745_B_run424_GTCCGCGA_S11_L001_R2_001.fastq.gz, out=2745_B_run424_GTCCGCGA_S11_L001_R1_2_interleaved.fasta]

BBDuk version 35.14
Set INTERLEAVED to true
Reset INTERLEAVED to false because paired input files were specified.
Initial:
Memory: max=446474m, free=430168m, used=16306m

Input is being processed as paired
Started output streams: 0.150 seconds.
Processing time:                70.945 seconds.

Input:                          45139346 reads          11280765693 bases.
QTrimmed:                       38607169 reads (85.53%)         8192228196 bases (72.62%)
Result:                         12574366 reads (27.86%)         3088537497 bases (27.38%)

Time:                           71.105 seconds.
Reads Processed:      45139k    634.82k reads/sec
Bases Processed:      11280m    158.65m bases/sec
_________________________________

$ -> /bioinf/software/bbmap/bbmap-35.14/bbduk.sh qtrim=r trimq=21 minlength=230 interleaved=t in=2745_B_run424_GTCCGCGA_S11_L002_R1_001.fastq.gz in2=2745_B_run424_GTCCGCGA_S11_L002_R2_001.fastq.gz out=2745_B_run424_GTCCGCGA_S11_L002_R1_2_interleaved.fasta
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx429555m -Xms429555m -cp /bioinf/software/bbmap/bbmap-35.14/current/ jgi.BBDukF qtrim=r trimq=21 minlength=230 interleaved=t in=2745_B_run424_GTCCGCGA_S11_L002_R1_001.fastq.gz in2=2745_B_run424_GTCCGCGA_S11_L002_R2_001.fastq.gz out=2745_B_run424_GTCCGCGA_S11_L002_R1_2_interleaved.fasta
Executing jgi.BBDukF [qtrim=r, trimq=21, minlength=230, interleaved=t, in=2745_B_run424_GTCCGCGA_S11_L002_R1_001.fastq.gz, in2=2745_B_run424_GTCCGCGA_S11_L002_R2_001.fastq.gz, out=2745_B_run424_GTCCGCGA_S11_L002_R1_2_interleaved.fasta]

BBDuk version 35.14
Set INTERLEAVED to true
Reset INTERLEAVED to false because paired input files were specified.
Initial:
Memory: max=431654m, free=415889m, used=15765m

Input is being processed as paired
Started output streams: 0.142 seconds.
Processing time:                68.647 seconds.

Input:                          43483938 reads          10866627556 bases.
QTrimmed:                       36927768 reads (84.92%)         7644960478 bases (70.35%)
Result:                         13110972 reads (30.15%)         3221667078 bases (29.65%)

Time:                           68.798 seconds.
Reads Processed:      43483k    632.05k reads/sec
Bases Processed:      10866m    157.95m bases/sec
_________________________________
```
## C
```shell
$ -> /bioinf/software/bbmap/bbmap-35.14/bbduk.sh qtrim=r trimq=21 minlength=230 interleaved=t in=2745_C_run424_GCATGAAC_S12_L001_R1_001.fastq.gz in2=2745_C_run424_GCATGAAC_S12_L001_R2_001.fastq.gz out=2745_C_run424_GCATGAAC_S12_L001_R1_2_interleaved.fasta
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx428604m -Xms428604m -cp /bioinf/software/bbmap/bbmap-35.14/current/ jgi.BBDukF qtrim=r trimq=21 minlength=230 interleaved=t in=2745_C_run424_GCATGAAC_S12_L001_R1_001.fastq.gz in2=2745_C_run424_GCATGAAC_S12_L001_R2_001.fastq.gz out=2745_C_run424_GCATGAAC_S12_L001_R1_2_interleaved.fasta
Executing jgi.BBDukF [qtrim=r, trimq=21, minlength=230, interleaved=t, in=2745_C_run424_GCATGAAC_S12_L001_R1_001.fastq.gz, in2=2745_C_run424_GCATGAAC_S12_L001_R2_001.fastq.gz, out=2745_C_run424_GCATGAAC_S12_L001_R1_2_interleaved.fasta]

BBDuk version 35.14
Set INTERLEAVED to true
Reset INTERLEAVED to false because paired input files were specified.
Initial:
Memory: max=430697m, free=414968m, used=15729m

Input is being processed as paired
Started output streams: 0.124 seconds.
Processing time:                58.505 seconds.

Input:                          36978610 reads          9235112843 bases.
QTrimmed:                       31259010 reads (84.53%)         6347293092 bases (68.73%)
Result:                         11746244 reads (31.76%)         2887819751 bases (31.27%)

Time:                           58.641 seconds.
Reads Processed:      36978k    630.60k reads/sec
Bases Processed:       9235m    157.49m bases/sec
_________________________________

$ -> /bioinf/software/bbmap/bbmap-35.14/bbduk.sh qtrim=r trimq=21 minlength=230 interleaved=t in=2745_C_run424_GCATGAAC_S12_L002_R1_001.fastq.gz in2=2745_C_run424_GCATGAAC_S12_L002_R2_001.fastq.gz out=2745_C_run424_GCATGAAC_S12_L002_R1_2_interleaved.fasta
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx444304m -Xms444304m -cp /bioinf/software/bbmap/bbmap-35.14/current/ jgi.BBDukF qtrim=r trimq=21 minlength=230 interleaved=t in=2745_C_run424_GCATGAAC_S12_L002_R1_001.fastq.gz in2=2745_C_run424_GCATGAAC_S12_L002_R2_001.fastq.gz out=2745_C_run424_GCATGAAC_S12_L002_R1_2_interleaved.fasta
Executing jgi.BBDukF [qtrim=r, trimq=21, minlength=230, interleaved=t, in=2745_C_run424_GCATGAAC_S12_L002_R1_001.fastq.gz, in2=2745_C_run424_GCATGAAC_S12_L002_R2_001.fastq.gz, out=2745_C_run424_GCATGAAC_S12_L002_R1_2_interleaved.fasta]

BBDuk version 35.14
Set INTERLEAVED to true
Reset INTERLEAVED to false because paired input files were specified.
Initial:
Memory: max=446474m, free=434827m, used=11647m

Input is being processed as paired
Started output streams: 0.136 seconds.
Processing time:                55.276 seconds.

Input:                          35607944 reads          8892199574 bases.
QTrimmed:                       29842918 reads (83.81%)         5881545792 bases (66.14%)
Result:                         12240018 reads (34.37%)         3010653782 bases (33.86%)

Time:                           55.420 seconds.
Reads Processed:      35607k    642.51k reads/sec
Bases Processed:       8892m    160.45m bases/sec
_________________________________

$ -> /bioinf/software/bbmap/bbmap-35.14/bbduk.sh qtrim=r trimq=21 minlength=230 interleaved=t in=2745_C_run428_GCATGAAC_S7_L001_R1_001.fastq.gz in2=2745_C_run428_GCATGAAC_S7_L001_R2_001.fastq.gz out=2745_C_run428_GCATGAAC_S7_L001_R1_2_interleaved.fasta
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx444304m -Xms444304m -cp /bioinf/software/bbmap/bbmap-35.14/current/ jgi.BBDukF qtrim=r trimq=21 minlength=230 interleaved=t in=2745_C_run428_GCATGAAC_S7_L001_R1_001.fastq.gz in2=2745_C_run428_GCATGAAC_S7_L001_R2_001.fastq.gz out=2745_C_run428_GCATGAAC_S7_L001_R1_2_interleaved.fasta
Executing jgi.BBDukF [qtrim=r, trimq=21, minlength=230, interleaved=t, in=2745_C_run428_GCATGAAC_S7_L001_R1_001.fastq.gz, in2=2745_C_run428_GCATGAAC_S7_L001_R2_001.fastq.gz, out=2745_C_run428_GCATGAAC_S7_L001_R1_2_interleaved.fasta]

BBDuk version 35.14
Set INTERLEAVED to true
Reset INTERLEAVED to false because paired input files were specified.
Initial:
Memory: max=446474m, free=430168m, used=16306m

Input is being processed as paired
Started output streams: 0.131 seconds.
Processing time:                10.443 seconds.

Input:                          6493044 reads           1624066786 bases.
QTrimmed:                       4694541 reads (72.30%)  833460076 bases (51.32%)
Result:                         3186148 reads (49.07%)  790606710 bases (48.68%)

Time:                           10.582 seconds.
Reads Processed:       6493k    613.57k reads/sec
Bases Processed:       1624m    153.47m bases/sec
_________________________________

$ -> /bioinf/software/bbmap/bbmap-35.14/bbduk.sh qtrim=r trimq=21 minlength=230 interleaved=t in=2745_C_run428_GCATGAAC_S7_L002_R1_001.fastq.gz in2=2745_C_run428_GCATGAAC_S7_L002_R2_001.fastq.gz out=2745_C_run428_GCATGAAC_S7_L002_R1_2_interleaved.fasta
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx444304m -Xms444304m -cp /bioinf/software/bbmap/bbmap-35.14/current/ jgi.BBDukF qtrim=r trimq=21 minlength=230 interleaved=t in=2745_C_run428_GCATGAAC_S7_L002_R1_001.fastq.gz in2=2745_C_run428_GCATGAAC_S7_L002_R2_001.fastq.gz out=2745_C_run428_GCATGAAC_S7_L002_R1_2_interleaved.fasta
Executing jgi.BBDukF [qtrim=r, trimq=21, minlength=230, interleaved=t, in=2745_C_run428_GCATGAAC_S7_L002_R1_001.fastq.gz, in2=2745_C_run428_GCATGAAC_S7_L002_R2_001.fastq.gz, out=2745_C_run428_GCATGAAC_S7_L002_R1_2_interleaved.fasta]

BBDuk version 35.14
Set INTERLEAVED to true
Reset INTERLEAVED to false because paired input files were specified.
Initial:
Memory: max=446474m, free=432498m, used=13976m

Input is being processed as paired
Started output streams: 0.122 seconds.
Processing time:                10.638 seconds.

Input:                          6594702 reads           1649353835 bases.
QTrimmed:                       4753466 reads (72.08%)  819519528 bases (49.69%)
Result:                         3343150 reads (50.69%)  829834307 bases (50.31%)

Time:                           10.769 seconds.
Reads Processed:       6594k    612.40k reads/sec
Bases Processed:       1649m    153.16m bases/sec
_________________________________
```
## D
```shell
$ -> /bioinf/software/bbmap/bbmap-35.14/bbduk.sh qtrim=r trimq=21 minlength=230 interleaved=t in=2745_D_run424_CTCAGGCG_S13_L001_R1_001.fastq.gz in2=2745_D_run424_CTCAGGCG_S13_L001_R2_001.fastq.gz out=2745_D_run424_CTCAGGCG_S13_L001_R1_2_interleaved.fasta
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx444304m -Xms444304m -cp /bioinf/software/bbmap/bbmap-35.14/current/ jgi.BBDukF qtrim=r trimq=21 minlength=230 interleaved=t in=2745_D_run424_CTCAGGCG_S13_L001_R1_001.fastq.gz in2=2745_D_run424_CTCAGGCG_S13_L001_R2_001.fastq.gz out=2745_D_run424_CTCAGGCG_S13_L001_R1_2_interleaved.fasta
Executing jgi.BBDukF [qtrim=r, trimq=21, minlength=230, interleaved=t, in=2745_D_run424_CTCAGGCG_S13_L001_R1_001.fastq.gz, in2=2745_D_run424_CTCAGGCG_S13_L001_R2_001.fastq.gz, out=2745_D_run424_CTCAGGCG_S13_L001_R1_2_interleaved.fasta]

BBDuk version 35.14
Set INTERLEAVED to true
Reset INTERLEAVED to false because paired input files were specified.
Initial:
Memory: max=446474m, free=430168m, used=16306m

Input is being processed as paired
Started output streams: 0.135 seconds.
Processing time:                41.751 seconds.

Input:                          26449282 reads          6616583566 bases.
QTrimmed:                       22556522 reads (85.28%)         4634120071 bases (70.04%)
Result:                         8067340 reads (30.50%)  1982463495 bases (29.96%)

Time:                           41.896 seconds.
Reads Processed:      26449k    631.31k reads/sec
Bases Processed:       6616m    157.93m bases/sec
_________________________________

$ -> /bioinf/software/bbmap/bbmap-35.14/bbduk.sh qtrim=r trimq=21 minlength=230 interleaved=t in=2745_D_run424_CTCAGGCG_S13_L002_R1_001.fastq.gz in2=2745_D_run424_CTCAGGCG_S13_L002_R2_001.fastq.gz out=2745_D_run424_CTCAGGCG_S13_L002_R1_2_interleaved.fasta
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx444304m -Xms444304m -cp /bioinf/software/bbmap/bbmap-35.14/current/ jgi.BBDukF qtrim=r trimq=21 minlength=230 interleaved=t in=2745_D_run424_CTCAGGCG_S13_L002_R1_001.fastq.gz in2=2745_D_run424_CTCAGGCG_S13_L002_R2_001.fastq.gz out=2745_D_run424_CTCAGGCG_S13_L002_R1_2_interleaved.fasta
Executing jgi.BBDukF [qtrim=r, trimq=21, minlength=230, interleaved=t, in=2745_D_run424_CTCAGGCG_S13_L002_R1_001.fastq.gz, in2=2745_D_run424_CTCAGGCG_S13_L002_R2_001.fastq.gz, out=2745_D_run424_CTCAGGCG_S13_L002_R1_2_interleaved.fasta]

BBDuk version 35.14
Set INTERLEAVED to true
Reset INTERLEAVED to false because paired input files were specified.
Initial:
Memory: max=446474m, free=432498m, used=13976m

Input is being processed as paired
Started output streams: 0.148 seconds.
Processing time:                40.231 seconds.

Input:                          25667240 reads          6420771488 bases.
QTrimmed:                       21731519 reads (84.67%)         4348645065 bases (67.73%)
Result:                         8428912 reads (32.84%)  2072126423 bases (32.27%)

Time:                           40.390 seconds.
Reads Processed:      25667k    635.49k reads/sec
Bases Processed:       6420m    158.97m bases/sec
_________________________________
$ -> /bioinf/software/bbmap/bbmap-35.14/bbduk.sh qtrim=r trimq=21 minlength=230 interleaved=t in=2745_D_run428_CTCAGGCG_S8_L001_R1_001.fastq.gz in2=2745_D_run428_CTCAGGCG_S8_L001_R2_001.fastq.gz out=2745_D_run428_CTCAGGCG_S8_L001_R1_2_interleaved.fasta
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx444304m -Xms444304m -cp /bioinf/software/bbmap/bbmap-35.14/current/ jgi.BBDukF qtrim=r trimq=21 minlength=230 interleaved=t in=2745_D_run428_CTCAGGCG_S8_L001_R1_001.fastq.gz in2=2745_D_run428_CTCAGGCG_S8_L001_R2_001.fastq.gz out=2745_D_run428_CTCAGGCG_S8_L001_R1_2_interleaved.fasta
Executing jgi.BBDukF [qtrim=r, trimq=21, minlength=230, interleaved=t, in=2745_D_run428_CTCAGGCG_S8_L001_R1_001.fastq.gz, in2=2745_D_run428_CTCAGGCG_S8_L001_R2_001.fastq.gz, out=2745_D_run428_CTCAGGCG_S8_L001_R1_2_interleaved.fasta]

BBDuk version 35.14
Set INTERLEAVED to true
Reset INTERLEAVED to false because paired input files were specified.
Initial:
Memory: max=446474m, free=430168m, used=16306m

Input is being processed as paired
Started output streams: 0.140 seconds.
Processing time:                28.787 seconds.

Input:                          15185726 reads          3801877598 bases.
QTrimmed:                       10885429 reads (71.68%)         1927964879 bases (50.71%)
Result:                         7551994 reads (49.73%)  1873912719 bases (49.29%)

Time:                           28.937 seconds.
Reads Processed:      15185k    524.78k reads/sec
Bases Processed:       3801m    131.38m bases/sec
_________________________________

/bioinf/software/bbmap/bbmap-35.14/bbduk.sh qtrim=r trimq=21 minlength=230 interleaved=t in=2745_D_run428_CTCAGGCG_S8_L002_R1_001.fastq.gz in2=2745_D_run428_CTCAGGCG_S8_L002_R2_001.fastq.gz out=2745_D_run428_CTCAGGCG_S8_L002_R1_2_interleaved.fasta
java -Djava.library.path=/bioinf/software/bbmap/bbmap-35.14/jni/ -ea -Xmx444304m -Xms444304m -cp /bioinf/software/bbmap/bbmap-35.14/current/ jgi.BBDukF qtrim=r trimq=21 minlength=230 interleaved=t in=2745_D_run428_CTCAGGCG_S8_L002_R1_001.fastq.gz in2=2745_D_run428_CTCAGGCG_S8_L002_R2_001.fastq.gz out=2745_D_run428_CTCAGGCG_S8_L002_R1_2_interleaved.fasta
Executing jgi.BBDukF [qtrim=r, trimq=21, minlength=230, interleaved=t, in=2745_D_run428_CTCAGGCG_S8_L002_R1_001.fastq.gz, in2=2745_D_run428_CTCAGGCG_S8_L002_R2_001.fastq.gz, out=2745_D_run428_CTCAGGCG_S8_L002_R1_2_interleaved.fasta]

BBDuk version 35.14
Set INTERLEAVED to true
Reset INTERLEAVED to false because paired input files were specified.
Initial:
Memory: max=446474m, free=430168m, used=16306m

Input is being processed as paired
Started output streams: 0.129 seconds.
Processing time:                28.685 seconds.

Input:                          15375278 reads          3849277058 bases.
QTrimmed:                       10977020 reads (71.39%)         1891459796 bases (49.14%)
Result:                         7887372 reads (51.30%)  1957817262 bases (50.86%)

Time:                           28.825 seconds.
Reads Processed:      15375k    533.40k reads/sec
Bases Processed:       3849m    133.54m bases/sec
_________________________________
```



