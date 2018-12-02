Here, you should use the git branch `old-yarr-db`. You can check it by typing `git branch`. 'old-yarr-db' is developed based on old YARR SW, to use scan for FEI4B CHIP.

## Scan 
There are some useful scripts for FEI4B quad module QA.

* Yarr/src/create_fei4b_4chip_config.sh: To create connectivity and chip configs. <br>
Usge: `./create_fei4b_4chip_config.sh 'module-serial-number'`

* Yarr/src/doScan.sh: To run a single scan. <br>
Usage: `./doScan.sh 'module-serial-number' 'scan-type'`

* Yarr/src/doEverything.sh: To run all scans. <br>
Usage: `./doEverything.sh 'module-serial-number'`


### 1. Create connectivity for DB
A connectivity is used for DB on YARR SW. It contains serialNumber of module and chips.
```
cd old-yarr-db/src/configs
./create_fei4b_4chip_config.sh KEK-777
```
It will create connectivity `Yarr/src/configs/connectivity/KEK-777_fei4module.json`, and chip configs `Yarr/src/configs/KEK-777_fei4b_chipId1.json, KEK-777_fei4b_chipId2.json, KEK-777_fei4b_chipId3.json, KEK-777_fei4b_chipId4.json`

### 2. 

### 3.
