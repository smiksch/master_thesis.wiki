# MaxBin

use of maxbin:
```shell
/home/smiksch/Sebastian/tools/MaxBin-2.2.4/run_MaxBin.pl -contig ../assembly_out/idba_ud_out_A/contig.fa -out maxbin_A -reads ../for_assembly/2745_A_run424_TGGTGTCA_S10_L001_L002_R1_2_interleaved.fasta -thread 20
```

# MetaWatt

## CheckM output:
```shell 
----------------------------------------------------------------------------------------------------------------------------------------------------------------
  Bin Id   Marker lineage   # genomes   # markers   # marker sets     0      1      2     3     4     5+   Completeness   Contamination   Strain heterogeneity
----------------------------------------------------------------------------------------------------------------------------------------------------------------
  BE          N/A (0)           -1        12882           1          9739   1088   748   458   258   591      24.40           73.09               0.52
  BC          N/A (0)           -1        12882           1          9917   1382   652   363   181   387      23.02           40.57               0.29
  BD          N/A (0)           -1        12882           1         10163   1333   610   290   152   334      21.11           36.19               1.24
  BB          N/A (0)           -1        12882           1         10281   1404   485   243   149   320      20.19           32.24               0.22
  BA          N/A (0)           -1        12882           1         10405   1424   517   215   117   204      19.23           22.90               2.72
--------------------------------------------------------------------------------------------------------------------------------------------------
```

# MetaBat
run metabat:
```shell
```

## CheckM output:
```shell
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Bin Id            Marker lineage   # genomes   # markers   # marker sets     0      1      2     3     4     5+    Completeness   Contamination   Strain heterogeneity
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  idba_ud_A_bin.4      N/A (0)           -1        12882           1          8735   1134   821   603   413   1176      32.19           134.47              0.48
  idba_ud_A_bin.7      N/A (0)           -1        12882           1          9471   1293   839   442   239   598       26.48           72.05               0.34
  idba_ud_A_bin.2      N/A (0)           -1        12882           1          9726   1375   848   387   178   368       24.50           41.31               1.19
  idba_ud_A_bin.8      N/A (0)           -1        12882           1         10203   1532   615   205   129   198       20.80           25.17               3.07
  idba_ud_A_bin.3      N/A (0)           -1        12882           1         10746   1435   393   144    64   100       16.58           13.00               1.95
  idba_ud_A_bin.5      N/A (0)           -1        12882           1         11158   1212   259   106    52    95       13.38           10.57               1.39
  idba_ud_A_bin.6      N/A (0)           -1        12882           1         11484   908    296    92    43    59       10.85            7.85               4.80
  idba_ud_A_bin.9      N/A (0)           -1        12882           1         11591   553    430   154    56    98       10.02           12.06              16.81
  idba_ud_A_bin.1      N/A (0)           -1        12882           1         11776   746    175    75    33    77        8.59            8.00               0.39
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```

# Anvio

anvio data inport and profiling:

```shell
 anvi-profile -i ../bam_files/mapping_out_A_corected_init.bam -c anvio_contigA_database.db --min-contig-length 1000 --output-dir ./march_0.5-2cm/ --sample-name metagenom_A_march_0_5_2cm
Auxiliary Data .....................: Found: anvio_contigA_database.h5 (v. 1)
Contigs DB .........................: Initialized: anvio_contigA_database.db (v. 8)

WARNING
=====================================
Amino acid linkmer frequencies will not be characterized for this profile.

anvio ..............................: 2.1.0
profiler_version ...................: 17
sample_id ..........................: metagenom_A_march_0_5_2cm
profile_db .........................: /scratch/smiksch/anvio/march_0.5-2cm/PROFILE.db
contigs_db .........................: True
contigs_db_hash ....................: 4c588ebc
cmd_line ...........................: /usr/local/bin/anvi-profile -i ../bam_files/mapping_out_A_corected_init.bam -c anvio_contigA_database.db --min-contig-length 1000 --output-dir ./march_0.5-2cm/ --sample-name metagenom_A_march_0_5_2cm
merged .............................: False
blank ..............................: False
split_length .......................: 20,000
min_contig_length ..................: 1,000
min_mean_coverage ..................: 0
clustering_performed ...............: False
min_coverage_for_variability .......: 10
skip_SNV_profiling .................: False
profile_AA_frequencies .............: False
report_variability_full ............: False
gene_coverages_computed ............: 1
input_bam ..........................: ../bam_files/mapping_out_A_corected_init.bam
output_dir .........................: /scratch/smiksch/anvio/march_0.5-2cm
total_reads_mapped .................: 3,676,351
num_contigs ........................: 141,589
num_contigs_after_M ................: 60,837
num_splits .........................: 60,837
total_length .......................: 104,088,727
split_coverage_values ..............: stored in /scratch/smiksch/anvio/march_0.5-2cm/AUXILIARY-DATA.h5
runinfo ............................: /scratch/smiksch/anvio/march_0.5-2cm/RUNINFO.cp
_________________________________
```
