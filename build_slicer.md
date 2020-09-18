# Linux Mint 18.3编译Slicer 20180327
## Fresh installed Linux Mint 18.3 (Based on Ubuntu 16.04 LTS)
## Common Pre-requisites
```bash
sudo apt-get install subversion git-core git-svn
sudo apt-get install make gcc g++ libx11-dev libxt-dev libgl1-mesa-dev libglu1-mesa-dev libfontconfig-dev libxrender-dev libncurses5-dev
```

## CMake
* The cmake coming with system does not work. Plus, the system does not pre-install ccmake. You want to install the one from Cmake's website.
* Slicer wiki gives a way for this, but I found the alias way below is easier.
* Download cmake binary (newer than 3.8.2) from cmake website, unpack
* In .bashrc, or .bash_alias, set:
```bash
alias cmake='~/usr/package/cmake-3.8.2-Linux-x86_64/bin/cmake'
alias ccmake='~/usr/package/cmake-3.8.2-Linux-x86_64/bin/ccmake'
alias cm='ccmake ..'
```  

## Qt

### Qt4
* As of 20180331, the Qt4 still works. Just
```bash
sudo apt-get install qt-sdk
```
**如果这里用了系统的Qt4，下面cmake Slicer的时候用`DSlicer_USE_SYSTEM_QT:BOOL=1`选项**


## Now Slicer
### Check out Slicer to a path without space, Chinese, etc.
```bash
git clone git://github.com/Slicer/Slicer.git
cd Slicer
./Utilities/SetupForDevelopment.sh
``` 
### Cmake Slicer
* Cmake configure
*  * 如果用系统安装的Qt4
```bash
    mkdir Slicer-SB
    cd Slicer-SB
    ccmake -DCMAKE_BUILD_TYPE:STRING=Release -DSlicer_USE_SYSTEM_QT:BOOL=1 ../Slicer
```

### Build
* If memory <= 4G
```bash
make -j2
```
* If memory <= 8G
```bash
make -j4
```
* If memory > 8G
```bash
make -j<number of CPU cores>
```