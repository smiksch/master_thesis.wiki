first co to:
```shell 
cd /vol/gendb/bin
```
then do:
```shell
./create_project -D -p dif_cov_ext_bin.4

./import_EMBL_GBK -p dif_cov_ext_bin_4 -G -f /bioinf/home/smiksch/master_thesis/crossassembly/prokka/dif_cov_ext_bin.4/PROKKA_12062017.gbk
```
now you can open the project with jcoast  

for get mor anotations do: 
```shell 
./tool_creator -p dif_cov_ext_bin_4 -F -v

./submit_job -p dif_cov_ext_bin_4 -F
```
for seeing project:
```shell
./watch_progress -p dif_cov_ext_bin_4
```


