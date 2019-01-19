After step 0 and 1 in [Quick tutorial](https://github.com/jlab-hep/Yarr/wiki/Quick-tutorial).

## 2) Ready
Change 'tx_fix', 'rx_start' in `Yarr/src/configs/create_fei4b_4chip_config.sh` as your YARR HW setup. 
Default setup is 'tx_fix = 4' and 'rx_start = 4'.

## 3) Scan 
1) Create connectivity for DB
   * `Yarr/src/configs/create_fei4b_4chip_config.sh` : To create connectivity and 4 chip configs and write component data into database.
     ```
     $ ./create_fei4b_4chip_config.sh 'module-serial-number' testRunInfo.json
     Write Database ... [ serial number: 'module-serial-number', environmental configuration: testRunInfo.json ]
     Continue ... [y/n] y ---> create config files and write database
     ```

   First, create a connectivity and configs. 

   The connectivity config contains serialNumber of module and 4 FEI4B chips. 

   The chip configs contain chip name. For example,
   ```
   $ cd Yarr/src/configs
   $ ./create_fei4b_4chip_config.sh KEK-777
   ```

   It will create connectivity `KEK-777_fei4module.json`, and chip configs `KEK-777_fei4b_chipId1.json`, `KEK-777_fei4b_chipId2.json`, `KEK-777_fei4b_chipId3.json`, `KEK-777_fei4b_chipId4.json`.
   
   * `Yarr/src/configs/connectivity/KEK-777_fei4module.json`
   * `Yarr/src/configs/KEK-777_fei4b_chipId1.json` : the default `"name": "<module-serialNumber>_chipId1.json", "rxChannel': 4, 'txChannel': 4`
   * `Yarr/src/configs/KEK-777_fei4b_chipId2.json` : the default `"name": "<module-serialNumber>_chipId1.json", "rxChannel': 5, 'txChannel': 4`
   * `Yarr/src/configs/KEK-777_fei4b_chipId3.json` : the default `"name": "<module-serialNumber>_chipId1.json", "rxChannel': 6, 'txChannel': 4`
   * `Yarr/src/configs/KEK-777_fei4b_chipId4.json` : the default `"name": "<module-serialNumber>_chipId1.json", "rxChannel': 7, 'txChannel': 4`

2) Do a scan
   * `Yarr/src/doScan.sh` : To run a single scan.

     ```
     $ ./doScan.sh 'module-serial-number' 'scan-type' 
     ```

     For example,
     ```
     $ cd Yarr/src
     $ ./doScan.sh KEK-777 digitalscan
     ```

   * `Yarr/src/doEverything.sh` : To run all scans. (QA)

     ```
     $ ./doEverything.sh 'module-serial-number'
     ```

     For example,
     ```
     $ cd Yarr/src
     $ ./create_fei4b_4chip_config.sh KEK-777
     ```
