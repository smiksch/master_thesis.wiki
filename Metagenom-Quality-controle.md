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
