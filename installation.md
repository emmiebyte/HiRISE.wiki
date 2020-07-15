# Installation (Linux)

## install
 - clone [HiRISE](https://github.com/luksab/HiRISE) to any folder on your system.
 - go to the Code folder: `cd Code`
 - create a build folder: `mkdir build`
 - go to the build folder: `cd build`
 - run cmake in the build folder: `cmake ..`
 - make the project (you might want to vary the number of threads): `make -j12`
## download additional assets:
 - Download [HDR-II](https://cubebrush.co/era7/products/umh8tq/free-hq-space-hdri-ii) to `Code/data`
 - Download [DTEEC_048136_1725_041121_1725_A01.img](https://www.uahirise.org/PDS/DTM/ESP/ORB_048100_048199/ESP_048136_1725_ESP_041121_1725/DTEEC_048136_1725_041121_1725_A01.IMG) to `Code/data`
## run
run by launching `./main`
