# bash skript for running a binning and reassembly pipline 

```shell
 
#!/bin/bash

#needs contigs of first assembly and reads of that in contig1 and read1

echo "lests start binning"
#binning step 1
for file in contigs1/*.fasta ; do
       contig1=$(echo $file | cut -d"/" -f2 | cut -d"." -f1)
       metabat -i $file -o ./bin1/${contig1} -m 1500 -t 50 --seed 1
       echo "binning" ${contig1} "is done"
done

#for masppaing step 1
for file in bin1/*.fa ; do
       read1=$(echo $file | cut -d"/" -f2 | cut -d"." -f1 )
       read_out=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2 )
       bbmap.sh ref=$file  in=./reads1/${read1}.fasta outm=./reads2/${read_out}.fasta nodisk threads=50
       echo "mapping" $file "is done"
done

#assembly step 2
for file in reads2/*.fasta ; do
       contig2=$(echo $file | cut -d"/" -f2 )
       /bioinf/software/idba/idba-1.1.1/bin/idba_ud --mink 21 --maxk 187 --step 10 --seed_kmer 55 --min_contig 500 --num_threads 50 -l $file -o ./contigs2/$contig2
       rsync -zPr --bwlimit=5000 ./contigs2/$contig2/contig.fa ./contigs2/${contig2}.fasta
       rm -r ./contigs2/$contig2/
       echo "assembly" $contig2 "is done"
done

#binning step 2
for file in contigs2/*.fasta ; do
        contig3=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2)
        metabat -i $file -o ./bin2/${contig3} -m 1500 -t 50 --seed 1
        echo "binning" ${contig3} "is done"
done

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


# Version 2.0 

```shell
#!/bin/bash

#needs contigs of first assembly and reads of that in contig1 and read1

#parameters
 #general
 THREADS=60
 #binning
 SEED_BIN=1
 MIN_CONTIG_LENGTH=1500
 #assembly
 KMIN=21
 KMAX=187
 MIN_CONTIG_LENGTH=500
 SEED_ASSEMBLY=55

echo "lests start binning"

echo "first I unpack your files"
#use pigz to make .fasta files readable for software
 for file in */*.gz ; do
  pigz -d $file
 done

echo "now I map your reads on the contigs to get the coverage"
#initial mapping for coverage
 for file in contigs1/*.fasta ; do
  read0=$(echo $file | cut -d"/" -f2 | cut -d"." -f1)
  contig0=$(echo $file | cut -d"/" -f2 | cut -d"." -f1)
  bbmap.sh ref=$file  in=./reads1/${read0}.fasta out=./map1/${read0}.sam bamscript=./map1/sam2bam_${read0}.sh nodisk threads=$THREADS
  echo "mapping" $file "is done"
 done

echo "now we need .bam files"
#prep .bam
 for file in map1/*.sh ; do
  bam0=$(echo $file | cut -d"/" -f2)
  sh $file
  echo "made a .bam of" $bam0
 done

echo "lets make a depth file out of our .bam file"
#get a depth file
 for file in map1/*.bam ; do
  map0=$(echo $file | cut -d"/" -f2)
  jgi_summarize_bam_contig_depths --outputDepth depth_${map0}.txt --pairedContigs paired_${map0}.txt ${file}.bam
  echo "made a depth file of" ${map}
 done

echo "now we can start binning"
#binning step 1
 for file in contigs1/*.fasta ; do
  contig1=$(echo $file | cut -d"/" -f2 | cut -d"." -f1)
  metabat -i $file -a ./map1/depth_${contig1}_sorted.txt -o ./bin1/${contig1} -m $MIN_CONTIG_LENGTH -t $THREADS --seed $SEED_BIN -v
  echo "binning" ${contig1} "is done"
 done

echo "lets see what reads are in our bins"
#masppaing for extracting step 1
 for file in bin1/*.fa ; do
  read1=$(echo $file | cut -d"/" -f2 | cut -d"." -f1 )
  read_out=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2 )
  bbmap.sh ref=$file  in=./reads1/${read1}.fasta outm=./reads2/${read_out}.fasta nodisk threads=$THREADS
  echo "mapping" $file "is done"
 done

echo "and now we reassemble the reads from the bins"
#assembly step 2
 for file in reads2/*.fasta ; do
  contig2=$(echo $file | cut -d"/" -f2 )
  idba_ud --mink $KMIN --maxk $KMAX --step 10 --seed_kmer $SEED_ASSEMBLY --min_contig $MIN_CONTIG_LENGTH --num_threads $THREADS -l $file -o ./contigs2/$contig2
  rsync -zPr --bwlimit=5000 ./contigs2/$contig2/contig.fa ./contigs2/${contig2}.fasta
  rm -r ./contigs2/$contig2/
  echo "assembly" $contig2 "is done"
 done

echo "lets see how mutch we can map back now"
#mapping for coverage step 2
 for file in contigs2/*.fasta ; do
  read1=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2)
         contig3=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2)
         bbmap.sh ref=$file  in=./reads2/${read1}.fasta out=./map2/${read1}.sam bamscript=./map2/sam2bam_${read1}.sh nodisk threads=$THREADS
         echo "mapping" $file "is done"
 done

echo ".bam file Nr.2"
#prep .bam step 2
 for file in map2/*.sh ; do
  bam1=$(echo $file | cut -d"/" -f2)
         sh $file
         echo "made a .bam of" $bam1
 done

echo "giving us the second depth files"
#get a depth file step 2
 for file in map2/*.bam ; do
  map1=$(echo $file | cut -d"/" -f2)
         jgi_summarize_bam_contig_depths --outputDepth depth_${map1}.txt --pairedContigs paired_${map1}.txt ${file}.bam
         echo "made a depth file of" ${map1}
 done

echo "lets bin again"
#binning step 2
 for file in contigs2/*.fasta ; do
  contig3=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2)
         metabat -i $file -a ./map1/depth_${contig3}_sorted.txt -o ./bin2/${contig3} -m $MIN_CONTIG_LENGTH -t $THREADS --seed $SEED_BIN -v
         echo "binning" ${contig3} "is done"
 done

echo "how many reads can we finde again"
#for mapping step 2
 for file in bin2/*.fa ; do
  read2=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2 )
  read_out2=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2,3 )
         bbmap.sh ref=$file  in=./reads2/${read2}.fasta outm=./reads3/${read_out2}.fasta nodisk threads=$THREADS
         echo "mapping" $file "is done"
 done

echo "and another assembly ;-)"
#assembly step 3
 for file in reads3/*.fasta ; do
         contig4=$(echo $file | cut -d"/" -f2 )
         idba_ud --mink $KMIN --maxk $KMAX --step 10 --seed_kmer $SEED_ASSEMBLY --min_contig $MIN_CONTIG_LENGTH --num_threads $THREADS -l $file -o ./contigs3/$contig4
         rsync -zPr --bwlimit=5000 ./contigs3/$contig4/contig.fa ./contigs3/${contig4}.fasta
         rm -r ./contigs3/$contig4/
         echo "assembly" $contig4 "is done"
 done

echo "lets see how mutch coverage we have now"
#mapping for coverage step 3
 for file in contigs3/*.fasta ; do
         read2=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2,3)
         contig4=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2,3)
         bbmap.sh ref=$file  in=./reads3/${read2}.fasta out=./map3/${read2}.sam bamscript=./map3/sam2bam_${read2}.sh nodisk threads=$THREADS
         echo "mapping" $file "is done"
 done

echo "you know we need another .bam file"
#prep .bam step 3
 for file in map3/*.sh ; do
         bam3=$(echo $file | cut -d"/" -f2)
         sh $file
         echo "made a .bam of" $bam3
 done

echo "and another depth file"
#get a depth file step 3
 for file in map3/*.bam ; do
         map3=$(echo $file | cut -d"/" -f2)
         jgi_summarize_bam_contig_depths --outputDepth depth_${map3}.txt --pairedContigs paired_${map3}.txt ${file}.bam
         echo "made a depth file of" ${map3}
 done

echo "so now we can make our final bins"
#finall binning
 for file in contigs3/*.fasta ; do
         contig5=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2,3)
         metabat -i $file -a ./map3/depth_${contig5}_sorted.txt -o ./bin3/${contig5} -m $MIN_CONTIG_LENGTH -t $THREADS --seed $SEED_BIN -v
         echo "binning" ${contig5} "is done"
 done

echo "i am donen with binning and reassembly"

echo "lets pack our stuff to avoid using to mutch space"
#use pigz to reduce memory needed in the harddrive
 for file in */*.fasta */*.fa ; do
  pigz $file
 done

echo "finale we do a backup"
#use rsync to save my files on a save part of the server
 rsync -zPr --bwlimit=5000 * /bioinf/home/smiksch/master_thesis/autobinning_mk2/

echo "now everything is done. Have Fun with your bins!"
```

## Version 3.0

```shell
#!/bin/bash

#needs contigs of first assembly and reads of that in contig1 and read1 

#parameters
        #general
        THREADS=40
        #binning 
        SEED_BIN=1
        MIN_CONTIG_LENGTH_BIN=1500
        BIN_LENGTH=100000
        #assembly
        KMIN=21
        KMAX=187
        MIN_CONTIG_LENGTH=500
        SEED_ASSEMBLY=55

echo "lests start binning"

echo "first I unpack your files"
#use pigz to make .fasta files readable for software
        for file in */*.gz ; do
                pigz -p $THREADS -d $file
        done

echo "now I map your reads on the contigs to get the coverage"
#initial mapping for coverage
        for file in contigs1/*.fasta ; do 
                read0=$(echo $file | cut -d"/" -f2 | cut -d"." -f1)
                contig0=$(echo $file | cut -d"/" -f2 | cut -d"." -f1)
                bbmap.sh ref=$file  in=./reads1/${read0}.fasta out=./map1/${read0}.sam bamscript=./map1/sam2bam_${read0}.sh nodisk threads=$THREADS
                echo "mapping" $file "is done"
        done

echo "now we need .bam files"
#prep .bam
        for file in map1/*.sh ; do
                bam0=$(echo $file | cut -d"/" -f2)
                sh $file
                echo "made a .bam of" $bam0
        done

echo "lets make a depth file out of our .bam file"
#get a depth file 
        for file in map1/*.bam ; do
                map0=$(echo $file | cut -d"/" -f2)
                jgi_summarize_bam_contig_depths --outputDepth map1/depth_${map0}.txt --pairedContigs paired_${map0}.txt ${file}
                echo "made a depth file of" ${map}
        done

echo "now we can start binning"
#binning step 1
        for file in contigs1/*.fasta ; do
                contig1=$(echo $file | cut -d"/" -f2 | cut -d"." -f1)
                metabat -i $file -a ./map1/depth_${contig1}_sorted.bam.txt -o ./bin1/${contig1} -m $MIN_CONTIG_LENGTH_BIN -s $BIN_LENGTH -t $THREADS --seed $SEED_BIN -v
                echo "binning" ${contig1} "is done"
        done

echo "lets see what reads are in our bins"
#masppaing for extracting step 1
        for file in bin1/*.fa ; do
                read1=$(echo $file | cut -d"/" -f2 | cut -d"." -f1 )
                read_out=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2 )
                bbmap.sh ref=$file  in=./reads1/${read1}.fasta outm=./reads2/${read_out}.fasta nodisk threads=$THREADS
                echo "mapping" $file "is done"
        done

echo "and now we reassemble the reads from the bins"
#assembly step 2
        for file in reads2/*.fasta ; do
                contig2=$(echo $file | cut -d"/" -f2 )
                idba_ud --mink $KMIN --maxk $KMAX --step 10 --seed_kmer $SEED_ASSEMBLY --min_contig $MIN_CONTIG_LENGTH --num_threads $THREADS -l $file -o ./contigs2/$contig2 
                rsync -zPr --bwlimit=5000 ./contigs2/$contig2/contig.fa ./contigs2/${contig2}.fasta
                rm -r ./contigs2/$contig2/
                echo "assembly" $contig2 "is done"
        done

echo "lets see how mutch we can map back now"
#mapping for coverage step 2
        for file in contigs2/*.fasta ; do
                read1=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2)
                contig3=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2)
                bbmap.sh ref=$file  in=./reads2/${read1}.fasta out=./map2/${read1}.sam bamscript=./map2/sam2bam_${read1}.sh nodisk threads=$THREADS
                echo "mapping" $file "is done"
        done

echo ".bam file Nr.2"
#prep .bam step 2
        for file in map2/*.sh ; do
                bam1=$(echo $file | cut -d"/" -f2)
                sh $file 
                echo "made a .bam of" $bam1
        done

echo "giving us the second depth files"
#get a depth file step 2
        for file in map2/*.bam ; do
                map1=$(echo $file | cut -d"/" -f2)
                jgi_summarize_bam_contig_depths --outputDepth map2/depth_${map1}.txt --pairedContigs paired_${map1}.txt ${file}
                echo "made a depth file of" ${map1}
        done
echo "lets bin again"
#binning step 2
        for file in contigs2/*.fasta ; do
                contig3=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2)
                metabat -i $file -a ./map2/depth_${contig3}_sorted.bam.txt -o ./bin2/${contig3} -m $MIN_CONTIG_LENGTH_BIN -s $BIN_LENGTH -t $THREADS --seed $SEED_BIN -v
                echo "binning" ${contig3} "is done"
        done

echo "how many reads can we finde again"
#for mapping step 2
        for file in bin2/*.fa ; do
                read2=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2 )
                read_out2=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2,3 )
                bbmap.sh ref=$file  in=./reads2/${read2}.fasta outm=./reads3/${read_out2}.fasta nodisk threads=$THREADS
                echo "mapping" $file "is done"
        done

echo "and another assembly ;-)"
#assembly step 3
        for file in reads3/*.fasta ; do
                contig4=$(echo $file | cut -d"/" -f2 )
                idba_ud --mink $KMIN --maxk $KMAX --step 10 --seed_kmer $SEED_ASSEMBLY --min_contig $MIN_CONTIG_LENGTH --num_threads $THREADS -l $file -o ./contigs3/$contig4
                rsync -zPr --bwlimit=5000 ./contigs3/$contig4/contig.fa ./contigs3/${contig4}.fasta
                rm -r ./contigs3/$contig4/
                echo "assembly" $contig4 "is done"
        done

echo "lets see how mutch coverage we have now"
#mapping for coverage step 3
        for file in contigs3/*.fasta ; do
                read2=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2,3)
                contig4=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2,3)
                bbmap.sh ref=$file  in=./reads3/${read2}.fasta out=./map3/${read2}.sam bamscript=./map3/sam2bam_${read2}.sh nodisk threads=$THREADS
                echo "mapping" $file "is done"
        done

echo "you know we need another .bam file"
#prep .bam step 3
        for file in map3/*.sh ; do
                bam3=$(echo $file | cut -d"/" -f2)
                sh $file
                echo "made a .bam of" $bam3
        done

echo "and another depth file"
#get a depth file step 3
        for file in map3/*.bam ; do
                map3=$(echo $file | cut -d"/" -f2)
                jgi_summarize_bam_contig_depths --outputDepth map3/depth_${map3}.txt --pairedContigs paired_${map3}.txt ${file}
                echo "made a depth file of" ${map3}
        done
echo "so now we can make our final bins"
#finall binning 
        for file in contigs3/*.fasta ; do
                contig5=$(echo $file | cut -d"/" -f2 | cut -d"." -f1,2,3)
                metabat -i $file -a ./map3/depth_${contig5}_sorted.bam.txt -o ./bin3/${contig5} -m $MIN_CONTIG_LENGTH_BIN -s $BIN_LENGTH -t $THREADS --seed $SEED_BIN -v
                echo "binning" ${contig5} "is done"
        done

echo "i am donen with binning and reassembly"

echo "lets pack our stuff to avoid using to mutch space"
#use pigz to reduce memory needed in the harddrive
        for file in */*.fasta */*.fa ; do
                pigz -p $THREADS $file
        done

echo "finale we do a backup"
#use rsync to save my files on a save part of the server 
        rsync -zPr --bwlimit=5000 * /bioinf/home/smiksch/master_thesis/autobinning_crossassembly/

echo "now everything is done. Have Fun with your bins!"
```