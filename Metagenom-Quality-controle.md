# quality trimming and Merging with bbtools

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
