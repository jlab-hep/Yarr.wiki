After step 0 and 1 in [Quick tutorial](https://github.com/jlab-hep/Yarr/wiki/Quick-tutorial).

## 2) Ready
Change 'tx_fix', 'rx_start' in `Yarr/src/configs/create_fei4b_4chip_config.sh` as your YARR HW setup. 
Default setup is 'tx_fix = 4' and 'rx_start = 4'.

## 3) Scan 
1) Create connectivity for DB
   First, create a connectivity and configs. 

   The connectivity config contains serialNumber of module and 4 FEI4B chips. 

   The chip configs contain chip name. For example,
   ```
   $ cd Yarr/src/configs
   $ ./create_fei4b_4chip_config.sh KEK-777
   ```

   It will create connectivity `KEK-777_fei4module.json`, `KEK-777_fei4b_chipId1.json`, `KEK-777_fei4b_chipId2.json`, `KEK-777_fei4b_chipId3.json`, `KEK-777_fei4b_chipId4.json`.
   
   * `KEK-777_fei4module.json` : in Yarr/src/configs/connectivity
   * `KEK-777_fei4b_chipId1.json` : in Yarr/src/configs, default is `"name": "<module-serialNumber>_chipId1.json", "rxChannel': 4, 'txChannel': 4`
   * For chipId 2, the default `"name": "<module-serialNumber>_chipId2.json", "rxChannel': 5, 'txChannel': 4`
   * For chipId 3, the default `"name": "<module-serialNumber>_chipId3.json", "rxChannel': 6, 'txChannel': 4`
   * For chipId 4, the default `"name": "<module-serialNumber>_chipId4.json", "rxChannel': 7, 'txChannel': 4`


 in Yarr/src/cofigs/connectivity, 
   and chip configs 
2) Do a scan
For example,
```
$ cd Yarr/src
$ ./doScan.sh KEK-777 digitalscan
```

### 3. Do all scan (QA)
For example,
```
cd Yarr/src
./create_fei4b_4chip_config.sh KEK-777
```


There are some useful scripts for FEI4B quad module QA.

* `Yarr/src/configs/create_fei4b_4chip_config.sh` : To create connectivity and 4 chip configs.
  ```
  $ ./create_fei4b_4chip_config.sh 'module-serial-number' 
  ```

* `Yarr/src/doScan.sh` : To run a single scan.
  ```
  $ ./doScan.sh 'module-serial-number' 'scan-type' 
  ```

* `Yarr/src/doEverything.sh` : To run all scans.
  ```
  $ ./doEverything.sh 'module-serial-number'
  ```