# SPAdes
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
