# copy:

```shell
rsync -z -P -r --bwlimit=3000 for_assembly/ /bioinf/transfer/smiksch/
```

# gcc problems:
If you encounter a problem with the very old version of gcc and related software on servers without sudo access.

first download the gcc version you like (advice: the newes might not be the best):
 https://github.com/gcc-mirror/gcc/releases

 https://ftp.gnu.org/gnu/gcc/

use to unpack in your /home/user:
```shell
tar xvf gcc-your.version.tar.gz
```

go into gcc dir:
```shell
cd gcc-you.version
```

get prerequisites:
```shell
./contrib/download_prerequisites
```

make an instalation dir:
```shell
cd ..
mkdir objdir
cd objdir
```

run configuration:
```shell
$PWD/../gcc-your.versio/configure --prefix=$HOME/GCC-your.version --enable-languages=c,c++,fortran,go
```
if you have problems with the multi-lib rerun with flags on (64bit)
 ```shell 
gcc-your.versio/configure --disable-multilib

```

run the make file:
```shell
make -j your.cores
```
-j is for speeding it up 

install:
```shell
make install
```