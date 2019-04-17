This page describes how to upload data into database by scanConsole in YARR.



## 1) Ready

### 1. Login DB system
Login DB system before the scan (You can do it once when you start the machine.)
<details><summary>Login procedure (click)</summary><div>

```shell-session
$ cd Yarr/src

#######################
#  in the first time  #
#######################
$ source dbLogin.sh <account_name>     # set your account name
User Config file is not exist: /home/kubota/.yarr/kubota_user.json
 
Enter your name (<first name>_<last name>) or 'exit' ... 
<FirstName>_<LastName>     # ex. John_Doe
 
Enter your institution (ABC_Laboratory) or 'exit' ... 
<ABC_Laboratory>
 
Do you want to set identification key? [y/n]
n     # answer 'y' if you want to set identification keyword to distinguish between multiple users with same name in the same machine
 
Logged in User Information
  Account: <account_name>
  Name: <FirstName>_<LastName>
  Institution: <ABC_Laboratory>
  Identity: default
 
Are you sure that's correct? [y/n]
y     # you can login DB system as your account and register your information into local DB
 
Database: Login user: 
	account: <account_name>

Database: Register user's information: 
	user name : <FirstName>_<LastName>
	institution : <ABC_Laboratory>
	user identity : default

Create User Config file: ${HOME}/.yarr/<account_name>_user.json 

###########################
#  after the second time  #
###########################
$ source dbLogin.sh <account_name>     # set your account name
User Config file is exist: ${HOME}/.yarr/<account_name>_user.json
 
Logged in User Information
  Account: <account_name>
  Name: <FirstName>_<LastName>
  Institution: <ABC_Laboratory>
  Identity: default
 
Are you sure that's correct? [y/n]
y
 
Database: Login user: 
	account: <account_name>

Database: Register user's information: 
	user name : <FirstName>_<LastName>
	institution : <ABC_Laboratory>
	user identity : default

Database: Already exist, exit.
 
Create User Config file: ${HOME}/.yarr/<account_name>_user.json 
```
</div></details>

### 2. DCS information
Check detail in thie [page](https://github.com/jlab-hep/Yarr/wiki/DCS-information).

## 2) Create config files
### 1. Ready
   * `Yarr/src/configs/createConfig.sh`: To create config files and write component data into database.

     Change 'tx_fix', 'rx_start' in `Yarr/src/configs/createConfig.sh` as your YARR HW setup.

     <details><summary>createConfig.sh (click)</summary><div>

     ```bash
     #!/bin/bash
     
     # Change fixed tx channel and rx start channel
     tx_fix=0      ### change number as your setup 
     rx_start=0    ### change number as your setup  
     ```

     Default setup is 'tx_fix = 0' and 'rx_start = 0'. 
     > chip1: {tx=0, rx=0} <br>
     > chip2: {tx=0, rx=1} <br>
     > chip3: {tx=0, rx=2} <br>
     > chip4: {tx=0, rx=3} <br>

     </div></details>

### 2) Config creation
   * `Yarr/src/configs/createConfig.sh` can make config file set 
      > chip config <br>
      > connectivity config <br>
      > controller config <br>
      > test information config <br>

     <details><summary>usage of createConfig.sh (click)</summary><div>

     ```shell-session
     $ cd Yarr/src/configs
     $ ./createConfig.sh -a 'rd53a-or-fei4b' -m 'module-serial-number' -r 'path/to/controllerCfg' -i 'path/to/testInfoCfg' -c 'number of chips'
     e.g.) 
     $ ./createConfig.sh -a rd53a -m ABC-001 -r controller/specCfg.json -i testRunInfo.json -c 1
     Created config directory rd53a/ABC-001
     Created rd53a/ABC-001/controller.json     <--- copied from controller/specCfg.json
     Created rd53a/ABC-001/info.json           <--- copied from testRunInfo.json
     Created rd53a/ABC-001/connectivity.json
     Create rd53a/ABC-001/ABC-001_chip1.json
     ---------------------
     name: ABC-001_chip1
     chipId: 1
     ---------------------
     Change name ... [<chipName>/n] 
     n
     Change chipId ... [#(chipId)/n] 
     0
     Created ABC-001_chip1.json
     ```

     </div></details>

     config files)
     ```
     <src/configs>
       |--- <rd53a or fei4b>
              |--- <serial number>
                       |--- <serial number>_chip#.json : config file for chip
                       |--- connectivity.json          : connectivity config file
                       |--- controller.json            : controller config file (default is copied from specCfg.json)
                       |--- info.json                  : test information config file
                       |--- <backup>                   : backup directory
     ```
     * connectivity.json)
       ```
       {
           "module": {
               "serialNumber": "'module-serial-number'",
               "componentType": "Module"
           },
           "chipType": "RD53A",
           "chips": [
               {
                   "serialNumber": "'module-serial-number'_chip1",
                   "componentType": "Front-end Chip",
                   "chipId": 1,
                   "config": "configs/rd53a/'module-serial-number'/chip1.json",
                   "tx": 'tx_fix',
                   "rx": 'rx_start'
               },
               {
                   "serialNumber": "'module-serial-number'_chip2",
                   "componentType": "Front-end Chip",
                   "chipId": 2,
                   "config": "configs/rd53a/'module-serial-number'/chip2.json",
                   "tx": 'tx_fix',
                   "rx": 'rx_start'+1
               },
               {
                   "serialNumber": "'module-serial-number'_chip3",
                   "componentType": "Front-end Chip",
                   "chipId": 3,
                   "config": "configs/rd53a/'module-serial-number'/chip3.json",
                   "tx": 'tx_fix',
                   "rx": 'rx_start'+2
               },
               {
                   "serialNumber": "'module-serial-number'_chip4",
                   "componentType": "Front-end Chip",
                   "chipId": 4,
                   "config": "configs/rd53a/'module-serial-number'/chip4.json",
                   "tx": 'tx_fix',
                   "rx": 'rx_start'+3
               }
           ]
       }
       ```

     * <serial number>_chip#.json is copied from default_<asic>.json and changed chipId and name:
       ```
       {
           "ASIC": {
               "Parameter": {
                   "ChipId": #,
                   "Name": "<serial number>_chip1",
               },
           }
       }
       ```

     * info.json) Change as test environment. (ref. `Yarr/src/configs/testRunInfo.json`)
       ```
       {
          "assembly": {
               "stage": "Testing",                    # assembly stage of this module
          },
          "environments": [
              {
                  "key": "lv",                        # key word of the environment item
                  "path": "/tmp/lv.dat",              # path to the environment dat file
                  "description": "Low voltage [V]"    # description + unit
              },
              {
                  "key": "lv_current",                      # key word of the environment item
                  "value": "1.0",                           # value of the environment item
                  "description": "Low voltage current [A]"  # description + unit
              }
          ]
       }
       ```

   * `./createConfig.sh -d` can write component information into database after config creation

     usage)
     ```
     $ cd Yarr/src/configs
     $ ./createConfig.sh -a 'rd53a/fei4b' -m 'module-serial-number' -i 'path-to-userCfg' -c 'number of chips’ -d
     e.g.) 
     $ ./create_config.sh -a rd53a -m ABC-001 -r controller/specCfg.json -i testRunInfo.json -c 1 -d
     Created config directory rd53a/ABC-001
     Created rd53a/ABC-001/controller.json     <--- copied from controller/specCfg.json
     Created rd53a/ABC-001/info.json           <--- copied from testRunInfo.json
     Created rd53a/ABC-001/connectivity.json
     Create rd53a/ABC-001/ABC-001_chip1.json
     ---------------------
     name: ABC-001_chip1
     chipId: 1
     ---------------------
     Change name ... [<chipName>/n] 
     n
     Change chipId ... [#(chipId)/n] 
     0
     Created ABC-001_chip1.json
     ./bin/dbRegister -C configs/rd53a/ABC-001/connectivity.json 
     Database: Register Component:
	     connecitivity config file : configs/rd53a/ABC-001/connectivity.json
     Database: User Information 
	     User name: <FirstName>_<LastName>
	     Institution: <ABC_Laboratory>
	     User identity: default
     Database: MAC Address: XX:XX:XX:XX:XX:XX
     ```

   * `./createConfig.sh` can reset config files based on connectivity.json exist

     usage)
     ```
     $ cd Yarr/src/configs
     $ ./createConfig.sh -a 'rd53a/fei4b' -m 'module-serial-number'
     e.g.) ./create_config.sh -a rd53a -m ABC-001
     Config files of ABC-001 are already exist, then move it to backup directory
     ( Created rd53a/ABC-001/info.json         <--- reset user config if you specify new one with '-i <new user config>' )
     ( Create rd53a/ABC-001/controller.json    <--- reset controller config if you specify new one with '-r <new controller config>' )
     Reset ABC-001_chip1.json                  <--- chipId and name refers to original config
     ```

   * `./createConfig.sh -R` can recreate config files (reset all config files and settings)

     usage)
     ```
     $ cd Yarr/src/configs
     $ ./create_config.sh -a 'rd53a/fei4b' -m 'module-serial-number' -R
     e.g.) ./create_config.sh -a rd53a -m ABC-001 -R
     Reset config files of ABC-001
     Move config files to backup directory before reset
     Continue to remake config files ... [y/n]    <--- you can continue to create configs with "-i 'path-to-userCfg' -c 'number of chips’"
     ```

## 3) Do a scan
   * Basic command: scanConsole with uploading database

     ```
     $ ./bin/scanConsole -r <controller> -c <connectivity> -s <scan> -p -W -I <environment info> 
     e.g.) 
     $ ./bin/scanConsole -r configs/rd53a/ABC-001/controller.json -c configs/rd53a/ABC-001/connectivity.json -s configs/scans/rd53a/std_digitalscan.json -p -W -I configs/rd53a/ABC-001/info.json
     ``` 

## 4) Useful scripts
   * `Yarr/src/doScan_rd53a.sh` : To run a single scan for rd53a
     ```
     $ ./doScan_rd53a.sh -m 'module-serial-number' -s 'scan-type' [-r ControllerCfg] [-n ConnectivityCfg] [-i EnvironmentCfg] [-c TargetCharge] [-t TargetTot] [-p TargetPreamp] [-M mask] [-d #upload into DB] [-l #save log file]
     ```

     For example after creating config file with `create_config.sh`,
     ```
     $ cd Yarr/src
     $ ./doScan_rd53a.sh -m ABC-001 -s std_digitalscan    # not upload into database
     ---> this can run: ./bin/scanConsole -r configs/rd53a/ABC-001/controller.json -c configs/rd53a/ABC-001/connectivity.json -s configs/scans/rd53a/std_digitalscan.json -p -m -1
     $ ./doScan_rd53a.sh -m ABC-001 -s std_digitalscan -d # upload into database
     ---> this can run: ./bin/scanConsole -r configs/rd53a/ABC-001/controller.json -c configs/rd53a/ABC-001/connectivity.json -s configs/scans/rd53a/std_digitalscan.json -p -m -1 -W -I configs/rd53a/ABC-001/info.json
     ```

   * `Yarr/src/doScan_fei4b.sh` : To run a single scan for fei4b
     ```
     $ ./doScan_fei4b.sh -m 'module-serial-number' -s 'scan-type' [-r ControllerCfg] [-n ConnectivityCfg] [-i EnvironmentCfg] [-c TargetCharge] [-t TargetTot] [-p TargetPreamp] [-M mask] [-d #upload into DB] [-l #save log file]
     ```

     For example after creating config file with `create_config.sh`,
     ```
     $ cd Yarr/src
     $ ./doScan_fei4b.sh -m KEK-777 -s digitalscan    # not upload into database
     ---> this can run: ./bin/scanConsole -r configs/fei4b/KEK-777/controller.json -c configs/fei4b/KEK-777/connectivity.json -s digitalscan -p -m -1
     $ ./doScan_fei4b.sh -m KEK-777 -s digitalscan -d # upload into database
     ---> this can run: ./bin/scanConsole -r configs/fei4b/KEK-777/controller.json -c configs/fei4b/KEK-777/connectivity.json -s digitalscan -p -m -1 -W -I configs/fei4b/KEK-777/info.json
     ```

   * `Yarr/src/doEverything.sh` : To run all scans. (QA)
     ```
     $ ./doEverything.sh -a rd53a -m 'module-serial-number'    # not upload into database
     $ ./doEverything.sh -a rd53a -m 'module-serial-number' -d # upload into database
     ```

     For example,
     ```
     $ cd Yarr/src
     $ ./doEverything.sh -a rd53a -m ABC-001 -d
     ```
