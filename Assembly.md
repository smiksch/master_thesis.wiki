## 21.09.2017

trying different SPAdes options: 

only assemble with paired end input

```shell
metaspades.py -1 2745_A_run424_TGGTGTCA_S10_L001_R1_001_q21.fastq.gz -2 2745_A_run424_TGGTGTCA_S10_L001_R2_001_q21.fastq.gz -t 20 -m 250 --only-assembler -o spades_output_onlyassembly/
```
assemble and error correction with merged input

```shell
metaspades.py --12 2745_A_run424_TGGTGTCA_S10_L001_merged_q21_o16.fastq.gz -t 20 -m 500 -o spades_output_merged/
```
only assemble with merged input

```shell
metaspades.py --12 2745_A_run424_TGGTGTCA_S10_L001_merged_q21_o16.fastq.gz -t 20 -m 250 --only-assembler -o spades_output_merged_onlyassembly/
```
assemble and error correction with paired end input

```shell
```

## 22.09.2017

cheking assembly with QUAST:

```shell
 /home/smiksch/Sebastian/tools/quast-4.5/quast.py final_contigs.fasta
```
some other options for using merged reads differently

```shell
spades.py -k 21,33,55,77 -s 2745_A_run424_TGGTGTCA_S10_L001_merged_q21_o16.fastq.gz -t 25 -m 500 --only-assembler -o spades_output_merged_s_onlyassembly/
```

try with megahit:
```shell
megahit --k-list 21,49,77 -m 0.25 -t 30 -r ./2745_A_run424_TGGTGTCA_S10_L001_merged_q21_o16.fastq.gz -o megahit_merged
```
check with QUAST

## 26.09.17
megahit with non merged reads:

```shell
/home/smiksch/Sebastian/tools/megahit/megahit --k-min 21 --k-max 127 --k-step 10 -m 0.4 -t 40 --min-contig-len 500 -1 2745_A_run424_TGGTGTCA_S10_L001_R1_001_q21.fastq.gz -2 2745_A_run424_TGGTGTCA_S10_L001_R2_001_q21.fastq.gz -o megahit_R1_R2
```
output(best so far):
```shell
[STAT] 759487 contigs, total 632622984 bp, min 500 bp, max 37864 bp, avg 833 bp, N50 802 bp
--- [Mon Sep 25 20:40:42 2017] ALL DONE. Time elapsed: 20578.823645 seconds ---
```

IDBA-UD:
assembler used often for sediments

```shell
 /bioinf/software/idba/idba-1.1.1/bin/idba_ud --mink 21 --maxk 127 --step 10 --seed_kmer 55 --min_contig 500 --num_threads 50 -l 2745_A_run424_TGGTGTCA_S10_L001_R1_2_interleaved.fasta.gz -o test_idba_ud_merged
```
Problem!!!!! no k-mers produced-> leding to stop of program

Error:
```shell
terminate called after throwing an instance of 'std::logic_error'
  what():  SequenceReader::SequenceReader() istream is invalid
Aborted
```
--> not readabel files -> maybe no .gz?
yes it need to be unziped

Try for nice k-mer sice 

```shell 
/bioinf/software/idba/idba-1.1.1/bin/idba_ud --mink 21 --maxk 187 --step 10 --seed_kmer 55 --min_contig 500 --num_threads 50 -l 2745_A_run424_TGGTGTCA_S10_L001_R1_2_interleaved.fasta -o test_idba_ud_inter_187
```

resulting in good contigs:

```shell 
kmer 187
kmers 51601466 51545416
merge bubble 1
contigs: 55065 n50: 1066 max: 22664 mean: 1111 total length: 61229896 n80: 794
terminate called after throwing an instance of 'std::logic_error'
  what():  SequenceReader::SequenceReader() istream is invalid
Aborted
```
looks like promesing assembler!!!!!!!!

still trying MEGAHIT for comparrison:

```shell
 /home/smiksch/Sebastian/tools/megahit/megahit --k-min 77 --k-max 187 --k-step 10 -m 0.4 -t 40 --min-contig-len 500 -1 2745_A_run424_TGGTGTCA_S10_L001_R1_001_q21.fastq.gz -2 2745_A_run424_TGGTGTCA_S10_L001_R2_001_q21.fastq.gz -o megahit_R1_R2_187
```

merged single read megahit:
```shell
$ -> /home/smiksch/Sebastian/tools/megahit/megahit --k-min 71 --k-max 187 --k-step 10 -m 0.4 -t 50 --min-contig-len 500 -r 2745_A_run424_TGGTGTCA_S10_L001_merged_q21_o16.fastq.gz -o megahit_merge
```
merged test for idba_ud:
```shell
/bioinf/software/idba/idba-1.1.1/bin/idba_ud --mink 71 --maxk 187 --step 10 --seed_kmer 55 --min_contig 500 --num_threads 50 -l 2745_A_run424_TGGTGTCA_S10_L001_merged_q21_o16.fasta -o test_idba_ud_merged_187
```

# For real Data aplication:
```shell
/bioinf/software/idba/idba-1.1.1/bin/idba_ud --mink 21 --maxk 187 --step 10 --seed_kmer 55 --min_contig 500 --num_threads 30 -l for_assembly/2745_A_run424_TGGTGTCA_S10_L001_L002_R1_2_interleaved.fasta -o assembly_out/idba_ud_out_A/
```

# testing for crossassembly mith masch

mash distance:
```shell 
2745_A_run424           2745_A_run424           0               0               400/400
2745_B_run424           2745_A_run424           0.0909306       1.03481e-55     32/400
2745_C_run424_run428    2745_A_run424           0.0801107       3.50182e-74     41/400
2745_D_run424_run428    2745_A_run424           0.0952864       3.39587e-48     29/400
2745_A_run424           2745_B_run424           0.0909306       1.03481e-55     32/400
2745_B_run424           2745_B_run424           0               0               400/400
2745_C_run424_run428    2745_B_run424           0.0909306       5.12211e-53     32/400
2745_D_run424_run428    2745_B_run424           0.0895754       8.99273e-55     33/400
2745_A_run424           2745_C_run424_run428    0.0801107       3.50182e-74     41/400
2745_B_run424           2745_C_run424_run428    0.0909306       5.12211e-53     32/400
2745_C_run424_run428    2745_C_run424_run428    0               0               400/400
2745_D_run424_run428    2745_C_run424_run428    0.0937829       1.85959e-47     30/400
2745_A_run424           2745_D_run424_run428    0.0952864       3.39587e-48     29/400
2745_B_run424           2745_D_run424_run428    0.0895754       8.99273e-55     33/400
2745_C_run424_run428    2745_D_run424_run428    0.0937829       1.85959e-47     30/400
2745_D_run424_run428    2745_D_run424_run428    0               0               400/400
```