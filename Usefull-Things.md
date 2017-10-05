# copy:

```shell
rsync -z -P -r --bwlimit=3000 for_assembly/ /bioinf/transfer/smiksch/
```

# Passwordless ssh 

To avoid entering the password every time you connect to a new MPI machine you can do the following:


1. We need to create public and private keys using ssh-key-gen on the machine where we are logged in:
```shell
ssh-keygen -t rsa
```
2. Then we need to copy the public key to remote-host using ssh-copy-id:
```shell
ssh-copy-id -i ~/.ssh/id_rsa.pub sunray-2
```
3. And now we can try to login to the remote-host without entering the password
```shell
ssh sunray-1
```


# gcc problems:
If you encounter a problem with the very old version of gcc and related software on servers without sudo access.

first download the gcc version you like (advice: the newes might not be the best):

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