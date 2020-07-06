# Installation (Linux)

## Prerequisites
To install you need irrklang installed.
 - Download [irrklang](https://www.ambiera.com/irrklang/downloads.html)
 - copy `.so` files to `/usr/lib/irrklang`

## install
 - clone [HiRISE](https://github.com/luksab/HiRISE) to any folder on your system.
 - go to the build folder: `cd build`
 - run cmake: `cmake ..`
 - make the project (you might want to vary the number of threads): `make -j12`
## run
run by launching `./main`
