# bash skript for running a binning and reassembly pipline 

```shell
 
#!/bin/bash

#needs contigs of first assembly and reads of that in contig1 and read1

echo "lests start binning"
#binning step 1
#for file in contigs1/*.fasta ; do
#       contig1=$(echo $file | cut -d"/" -f2 | cut -d"." -f1)
#       metabat -i $file -o ./bin1/${contig1} -m 1500 -t 50 --seed 1
#       echo "binning" ${contig1} "is done"
#done

#for masppaing step 1
#for file in bin1/*.fa ; do
#       read1=$(echo $file | cut -d"/" -f2 | cut -d"." -f1 )
#       read_out=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2 )
#       bbmap.sh ref=$file  in=./reads1/${read1}.fasta outm=./reads2/${read_out}.fasta nodisk threads=50
#       echo "mapping" $file "is done"
#done

#assembly step 2
#for file in reads2/*.fasta ; do
#       contig2=$(echo $file | cut -d"/" -f2 )
#       /bioinf/software/idba/idba-1.1.1/bin/idba_ud --mink 21 --maxk 187 --step 10 --seed_kmer 55 --min_contig 500 --num_threads 50 -l $file -o ./contigs2/$contig2
#       rsync -zPr --bwlimit=5000 ./contigs2/$contig2/contig.fa ./contigs2/${contig2}.fasta
#       rm -r ./contigs2/$contig2/
#       echo "assembly" $contig2 "is done"
#done

#binning step 2
#for file in contigs2/*.fasta ; do
#        contig3=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2)
#        metabat -i $file -o ./bin2/${contig3} -m 1500 -t 50 --seed 1
#        echo "binning" ${contig3} "is done"
#done

#for mapping step 2
for file in bin2/*.fa ; do
        read2=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2 )
        read_out2=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2,3 )
        bbmap.sh ref=$file  in=./reads2/${read2}.fasta outm=./reads3/${read_out2}.fasta nodisk threads=50
        echo "mapping" $file "is done"
done

#assembly step 3
for file in reads3/*.fasta ; do
        contig4=$(echo $file | cut -d"/" -f2 )
        /bioinf/software/idba/idba-1.1.1/bin/idba_ud --mink 21 --maxk 187 --step 10 --seed_kmer 55 --min_contig 500 --num_threads 50 -l $file -o ./contigs3/$contig4
        rsync -zPr --bwlimit=5000 ./contigs3/$contig4/contig.fa ./contigs3/${contig4}.fasta
        rm -r ./contigs3/$contig4/
        echo "assembly" $contig4 "is done"
done

#finall binning
for file in contigs3/*.fasta ; do
        contig5=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2,3)
        metabat -i $file -o ./bin3/${contig5} -m 1500 -t 50 --seed 1
        echo "binning" ${contig5} "is done"
done

echo "i am donen with binning and reassembly"
```

this will be run on our server with:
```shell
time automated_binning_and_re_assembly.sh
```

needs directory structure like:
```shell
Thu Oct 19 14:51:52 CEST 2017
/scratch/smiksch/auto_protokol_for_bins
smiksch@bigmem-4:
$ -> ll
total 8
-rwxr-xr-x 1 smiksch marmic 2282 Oct 19 14:29 automated_binning_and_re_assembly.sh
drwxr-xr-x 2 smiksch marmic    2 Oct 19 11:56 bin1
drwxr-xr-x 2 smiksch marmic    2 Oct 19 10:45 bin2
drwxr-xr-x 2 smiksch marmic    2 Oct 19 10:45 bin3
drwxr-xr-x 2 smiksch marmic    6 Oct 19 11:46 contigs1
drwxr-xr-x 2 smiksch marmic    2 Oct 19 10:46 contigs2
drwxr-xr-x 2 smiksch marmic    2 Oct 19 10:46 contigs3
drwxr-xr-x 2 smiksch marmic    2 Oct 19 10:45 map1
drwxr-xr-x 2 smiksch marmic    2 Oct 19 10:45 map2
drwxr-xr-x 2 smiksch marmic    2 Oct 19 10:45 map3
drwxr-xr-x 2 smiksch marmic    7 Oct 19 14:52 reads1
drwxr-xr-x 2 smiksch marmic    2 Oct 19 10:47 reads2
drwxr-xr-x 2 smiksch marmic    2 Oct 19 10:47 reads3
_________________________________
```
