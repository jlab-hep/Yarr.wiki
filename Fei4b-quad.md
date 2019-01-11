After step 0 and 1 in previous page
Here, you should use the git branch `old-yarr-db`. You can check it by typing `git branch`. 'old-yarr-db' is developed based on old YARR SW, to use scan for FEI4B CHIP.

## Before scan
Please change 'tx_fix', 'rx_start' in `Yarr/src/configs/create_fei4b_4chip_config.sh` as your YARR HW setup. Default setup is 'tx_fix = 4' and 'rx_start = 4'.


## Scan 
There are some useful scripts for FEI4B quad module QA.

* Yarr/src/configs/create_fei4b_4chip_config.sh: To create connectivity and 4 chip configs. <br>
Usge: `./create_fei4b_4chip_config.sh 'module-serial-number'`

* Yarr/src/doScan.sh: To run a single scan. <br>
Usage: `./doScan.sh 'module-serial-number' 'scan-type'`

* Yarr/src/doEverything.sh: To run all scans. <br>
Usage: `./doEverything.sh 'module-serial-number'`


### 1. Create connectivity for DB
First, create a connectivity and configs. The connectivity config contains serialNumber of module and 4 FEI4B chips. The chip configs contain chip name. For example,
```
cd Yarr/src/configs
./create_fei4b_4chip_config.sh KEK-777
```
It will create connectivity `Yarr/src/configs/connectivity/KEK-777_fei4module.json`, and chip configs `Yarr/src/configs/KEK-777_fei4b_chipId1.json, KEK-777_fei4b_chipId2.json, KEK-777_fei4b_chipId3.json, KEK-777_fei4b_chipId4.json`. 

For chipId 1, the default 'txChannel' = 4, 'rxChannel' = 4 and 'name' = "module-serialNumber"_chipId1.json.<br> 
For chipId 2, the default 'txChannel' = 4, 'rxChannel' = 5 and 'name' = "module-serialNumber"_chipId2.json.<br> 
For chipId 3, the default 'txChannel' = 4, 'rxChannel' = 6 and 'name' = "module-serialNumber"_chipId3.json.<br> 
For chipId 4, the default 'txChannel' = 4, 'rxChannel' = 7 and 'name' = "module-serialNumber"_chipId4.json.<br> 


### 2. Do a scan
For example,
```
cd Yarr/src
./doScan.sh KEK-777 digitalscan
```

### 3. Do all scan (QA)
For example,
```
cd Yarr/src
./create_fei4b_4chip_config.sh KEK-777
```