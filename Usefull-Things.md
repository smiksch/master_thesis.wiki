[[Usefull Things copy:]]

# copy:
-z needs pigz
```shell
rsync -zPr --bwlimit=5000 stuff/to/copy /target/lokation
```
# check size of a directory:

```shell
du -hs ./big/ass/directory/
```
but be careful! This command loads the directory partially in your shell, meaning if it is to big it takes forever(especially if you have a lot of recursive directories in there) and can also cause problems(stuck shell) 
 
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

# Get Linuxbrew: 

installing software on linux server:

```shell
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install)"
PATH="$HOME/.linuxbrew/bin:$PATH"
```
```shell 
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/uninstall)"
```

Edit your ~/.bash_profile to add ~/.linuxbrew/bin to your PATH:
```shell
echo 'export PATH="$HOME/.linuxbrew/bin:$PATH"' >>~/.bashrc
```
Update bashrc:
```shell
source .bashrc
```
You're done! Try installing a package:
```shell
brew install hello
```
Use brew doctor to troubleshoot common issues.

Install Git:
```shell
brew install git 
```
error: cant get curl

install curl:

edit in brew:    (needet ones)
```shell
export HOMEBREW_EDITOR=nano
```
or other editor (you decide)

change url:
```shell
brew edit curl
```
paste under url: "https://curl.haxx.se/download/curl-7.56.0.tar.bz2"

close and save editor 

install curl:
```shell
brew install curl
```
contiue install git 
```shell
brew install git
```

new url for git if needed: http://ftp.riken.jp/Linux/kernel.org/software/scm/git/git-2.14.2.tar.xz

new url for git-mapage: http://ftp.riken.jp/Linux/kernel.org/software/scm/git/git-manpages-2.14.2.tar.xz

new url for hit-http: http://ftp.riken.jp/Linux/kernel.org/software/scm/git/git-htmldocs-2.14.2.tar.xz

all need to be changed in editor ```shell brew edit git```

#Error: Failed to download resource "expat"

change url:
```shell
brew edit expat
```
paste under url: "ftp://ftp.netbsd.org/pub/pkgsrc/distfiles/expat-2.2.0.tar.bz2"
```shell
brew install expat 
```
continue install git 
#error cand finde git
new url: http://ftp.mirrorservice.org/sites/distfiles.macports.org/git/git-2.12.2.tar.xz

certificat fix (antonio):
```shell
scp capella:/tmp/*pem .linuxbrew/etc/openssl/
```
#Error: Failed to download resource "git--man"
new url: https://ftp.osuosl.org/pub/blfs/conglomeration/git/git-manpages-2.12.2.tar.xz


# Install pyenv 
We will use pyenv to have multiple versions of python. Check [here](http://akbaribrahim.com/managing-multiple-python-versions-with-pyenv/):

```shell
brew install pyenv
```

Add to your .bash_profile:

```shell
vim ~/.bash_profile
```
```shell
if which pyenv > /dev/null; then eval "$(pyenv init -)"; fi
```

List all python versions availaible to download:
```shell
pyenv install -l
```

We will install miniconda2-latest and miniconda3-latest:
```shell
pyenv install miniconda2-latest
pyenv install miniconda3-latest
```

List versions installed for our user:
```shell
pyenv versions
```

Define a global version of python for our user:
```shell
pyenv global miniconda2-latest
```

To install R first we need to tap the science repo:

```shell
brew tap homebrew/science
```
Then we can install R:

```shell
brew install R --without-x11
```


# gcc problems:
If you encounter a problem with the very old version of gcc and related software on servers without sudo access. Make sure before you do this that there is no linuxbrew installed, and it's not in your PATH.

first download the gcc version you like (advice: the newes might not be the best. 5.3 works):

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

run the make file(this step takes a while):
```shell
make -j your.cores
```
-j is for speeding it up 

install:
```shell
make install
```

then open your bash profile and add:
```shell
export PATH="$HOME/.GCC-5.3.0/bin:$PATH"
```

update bash:
```shell
source .my_bash
```

try out gcc:
```shell
gcc -v
```

This should show your new version and not the old.

If you want to use linuxbrew with the new gcc add to .linuxbrew/bin/ softlinks of gcc, g++ and c++ (do this before you add linuxbrew to your path)


# running stuff in the background:
especially if you us clients for remote logins (like thinlink) you should start remote bash-windows that work on the server to avoid your commands to stop if your terminal is shout down.

## use screen(i know it's the noob version but works easy and well):

start a new terminal:
```shell
screen -S my_new_bash
```

now you can use it like an normal shell.
 
use ctr+A+D to exit this terminal 

re-log with:
```shell
screen -r my_new_bash
```
## MetaWatt

### nice things you don't find in the documentation:

1: you need diamond v0.7.3 or less to run MetaWatt (it calls diamond with ```shell diamond -h``` what is not supported be new versions)

2: you need to put the dependencies in the PATH(example, need to be modified for your sorting):
```shell
#for MetaWat
export PATH="/bioinf/software/bbmap/bbmap-35.14:$PATH"
export PATH="/bioinf/software/mafft/mafft-7.221/bin:$PATH"
export PATH="/home/smiksch/Sebastian/tools/FastTree:$PATH"
export PATH="/home/smiksch/Sebastian/tools:$PATH"
```
They can also be in the bin of linuxbrew, if this is in your path it will be able to call them. 

3: Make sure programs are executable with ``` chmod 755```.(needed for FastTree and diamond)

4: Make sure the programs are called the right why(metawatt is not using the standard name for the executable). If not "rename the with soft linking" (FastTree and USearch normally need this)

List of MetaWatt's names:
```shell
Metawatt [INFO|1:05:28] prodigal -h 
Metawatt [INFO|1:05:28] diamond -h 
Metawatt [INFO|1:05:28] hmmscan -h 
Metawatt [INFO|1:05:28] hmmbuild -h 
Metawatt [INFO|1:05:28] hmmpress -h 
Metawatt [INFO|1:05:28] hmmalign -h 
Metawatt [INFO|1:05:28] nhmmer -h 
Metawatt [INFO|1:05:28] bbmap.sh -h 
Metawatt [INFO|1:05:28] aragorn -h 
Metawatt [INFO|1:05:28] mafft -h 
Metawatt [INFO|1:05:28] FastTreeMP -h 
Metawatt [INFO|1:05:28] usearch 
```

## make a protocol of long scripts

get the entire shell written in a .txt: 
```shell
script log.txt
```

