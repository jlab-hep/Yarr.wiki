After step in [Quick tutorial](https://github.com/jlab-hep/Yarr/wiki/Quick-tutorial-for-Yarr).

## 2) Create config files
### 1) Ready
   * `Yarr/src/configs/create_config.sh`: To create config files and write component data into database.

     Change 'tx_fix', 'rx_start' in `Yarr/src/configs/create_config.sh` as your YARR HW setup.

     create_fei4b_4chip_config.sh )
     ```
     #!/bin/bash
     
     # Change fixed tx channel and rx start channel
     tx_fix=0      <--- change number as your setup
     rx_start=0    <--- change number as your setup
     ```

     Default setup is 'tx_fix = 0' and 'rx_start = 0'.

### 2) Config creation

     `Yarr/src/configs/create_config.sh` can make following config files:

     ```
     configs
       |--- <rd53a or fei4b /dir>
              |--- <serial number /dir>
                       |--- <chipId#.json /file>
                       |--- <connectivity.json /file>
                       |--- <controller.json /file>
                       |--- <info.json /file>
                       |--- <backup /dir>
     ```
 

## 3) Scan 
1) Create connectivity for DB


   First, create config files. 
   
   usage)
   ```
   $ cd Yarr/src/configs
   $ ./create_config.sh -a 'rd53a/fei4b' -m 'module-serial-number' -i testRunInfo.json -c 'number of chips’ -r 'path-to-controller'
   Write Database ... [ aisc: 'rd53a/fei4b', serial number: 'module-serial-number', user config: testRunInfo.json, number of chips: 'number of chips']
   Continue ... [y/n] y ---> create config files and write database
   ```

   e.g.)
   ```
   $ cd Yarr/src/configs
   $ ./create_config.sh -m fei4b -m KEK-777 -i testRunInfo.json -c 4
   Write Database ... [ aisc: fei4b, serial number: KEK-777, user config: testRunInfo.json, number of chips: 4 ]
   Continue ... [y/n] y
   Create config directory fei4b/KEK-777 
   # chip configs, connectivity config, controller config, and user config will be saved in this directory
   Create connecitivity.json
   Create chipId1.json
   Create chipId2.json
   Create chipId3.json
   Create chipId4.json
   Create controller.json
   Create info.json
   ./bin/dbRegisterComponent -c configs/fei4b/KEK-777/connectivity/json -i configs/fei4b/KEK-777/info.json
   $ 
   ```

   The connectivity config (serialNumber of module and 4 FEI4B chips), the chip configs (chip name), controller config, and user config will be created as follows:
   
   * `Yarr/src/configs/fei4b/KEK-777/connectivity.json`
   * `Yarr/src/configs/fei4b/KEK-777/chipId1.json` contains `"name": "chipId1"
   * `Yarr/src/configs/fei4b/KEK-777/chipId2.json` contains `"name": "chipId2"
   * `Yarr/src/configs/fei4b/KEK-777/chipId3.json` contains `"name": "chipId3"
   * `Yarr/src/configs/fei4b/KEK-777/chipId4.json` contains `"name": "chipId4"
   * `Yarr/src/configs/fei4b/KEK-777/controller.json`
   * `Yarr/src/configs/fei4b/KEK-777/info.json`

   At the same time, component information are written into database.
   ```
   $ mongo
   MongoDB shell version v3.6.8
   connecting to: mongodb://127.0.0.1:28000/
   MongoDB server version: 3.6.8
   > use yarrdb
   switched to db yarrdb
   > db.component.find().pretty()
   {
	"_id" : ObjectId("001"),
	"serialNumber" : "KEK-777_chipId1",
	"componentType" : "FE-I4B",
	"name" : "chipId1",
	"institution" : "Abc_University",
	"userIdentity" : "FirstName_LastName"
   }
   {
	"_id" : ObjectId("002"),
	"serialNumber" : "KEK-777_chipId2",
	"componentType" : "FE-I4B",
	"name" : "chipId2",
	"institution" : "Abc_University",
	"userIdentity" : "FirstName_LastName"
   }
   {
	"_id" : ObjectId("003"),
	"serialNumber" : "KEK-777_chipId3",
	"componentType" : "FE-I4B",
	"name" : "chipId3",
	"institution" : "Abc_University",
	"userIdentity" : "FirstName_LastName"
   }
   {
	"_id" : ObjectId("004"),
	"serialNumber" : "KEK-777_chipId4",
	"componentType" : "FE-I4B",
	"name" : "chipId4",
	"institution" : "Abc_University",
	"userIdentity" : "FirstName_LastName"
   }
   {
	"_id" : ObjectId("005"),
	"serialNumber" : "KEK-777",
	"componentType" : "Module",
	"institution" : "Abc_University",
	"userIdentity" : "FirstName_LastName"
   }
   ```

2) Do a scan
* Basic command: scanConsole with uploading database

     ```
     $ ./bin/scanConsole -r <controller> -c <connectivity> -s <scan> -p -W -I <environment info> # for both of rd53a and fei4b
     e.g.) 
     # fei4b
     $ ./bin/scanConsole -r configs/fei4b/KEK-777/controller.json -c configs/fei4b/KEK-777/connectivity.json -s digitalscan -p -W -I configs/fei4b/KEK-777/info.json 
     # rd53a
     $ ./bin/scanConsole -r configs/rd53a/KEK-777/controller.json -c configs/rd53a/KEK-777/connectivity.json -s configs/scans/rd53a/std_digitalscan.json -p -W -I configs/rd53a/KEK-777/info.json
     ``` 

* Useful scripts

   * `Yarr/src/doScan.sh` : To run a single scan.

     ```
     $ ./doScan.sh -a 'fei4b/rd53a' -i 'module-serial-number' -s 'scan-type' [-c 'targetCharge'] [-t 'targetToT'] [-r 'controllerConfig'] [-n 'connectivityConfig'] [-d] [-i 'userConfig'] [-k <mask>]
     ```

     For example after creating config file with `create_config.sh`,
     ```
     $ cd Yarr/src
     $ ./doScan.sh -a fei4b -m KEK-777 -s digitalscan    # not upload into database
     ---> this can run: ./bin/scanConsole -r configs/fei4b/KEK-777/controller.json -c configs/fei4b/KEK-777/connectivity.json -s digitalscan -p -m -1
     $ ./doScan.sh -a fei4b -m KEK-777 -s digitalscan -d # upload into database
     ---> this can run: ./bin/scanConsole -r configs/fei4b/KEK-777/controller.json -c configs/fei4b/KEK-777/connectivity.json -s digitalscan -p -m -1 -W -I configs/fei4b/KEK-777/info.json
     ```

     For example in other cases,
     ```
     $ cd Yarr/src

     # just run digital scan in emulator without uploading database
     $ ./doScan.sh -a fei4b -s digitalscan -r configs/controller/emuCfg.json -n configs/connectivity/example_fei4b_setup.json 
     ---> this can run: ./bin/scanConsole -r configs/controller/emuCfg.json -c configs/connectivity/example_fei4b_setup.json -s digitalscan -p -m -1

     # just run digital scan for rd53a without uploading database
     $ ./doScan.sh -a rd53a -s configs/scans/rd53a/std_digitalscan.json -r configs/controller/specCfg.json -n configs/connectivity/example_rd53a_setup.json 
     ---> this can run: ./bin/scanConsole -r configs/controller/specCfg.json -c configs/connectivity/example_rd53a_setup.json -s configs/scans/rd53a/std_digitalscan.json -p -m -1

     # run digital scan and upload database for rd53a (must do it after creating config with `create_config.sh`)
     $ ./doScan.sh -a rd53a -m KEK-777 -s configs/scans/rd53a/std_digitalscan.json -d
     ---> this can run: ./bin/scanConsole -r configs/rd53a/KEK-777/controller.json -c configs/rd53a/KEK-777/connectivity.json -s configs/scans/rd53a/std_digitalscan.json -p -m -1 -W -I configs/rd53a/KEK-777/info.json

     # run digital scan with reseting mask
     $ ./doScan.sh -a rd53a -m KEK-777 -s configs/scans/rd53a/std_digitalscan.json -k 1
     ---> this can run: ./bin/scanConsole -r configs/rd53a/KEK-777/controller.json -c configs/rd53a/KEK-777/connectivity.json -s configs/scans/rd53a/std_digitalscan.json -p -m 1
     ```

   * `Yarr/src/doEverything.sh` : To run all scans for FEI4B. (QA)

     ```
     $ ./doEverything.sh -a fei4b -m 'module-serial-number'    # not upload into database
     $ ./doEverything.sh -a fei4b -m 'module-serial-number' -d # upload into database
     ```

     For example,
     ```
     $ cd Yarr/src
     $ ./doEverything.sh -a fei4b -m KEK-777 -d
     ```
