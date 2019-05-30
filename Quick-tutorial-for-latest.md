This page describes how to upload data into database by scanConsole in YARR.



## 1) Ready

### 1. Login DB system
Login DB system before the scan (You can do it once when you start the machine).

(first login)
```shell-session
$ cd Yarr/src
$ source dbLogin.sh <account name>   
  # set account name as you like and answer following questions
```

Required information
* Your name (FirstName LastName)
* Your institution
* Your identification key (if you want to set)

* Location where you test
* Machine's name

[Check detail](https://github.com/jlab-hep/Yarr/wiki/dbLogin).

### 2. Prepare DCS information
[Check detail](https://github.com/jlab-hep/Yarr/wiki/DCS-information).

## 2) Create config files
### 1. Ready
`Yarr/src/configs/createConfig.sh` can create config files and write component data into database.

Change 'tx_fix' and 'rx_start' in `Yarr/src/configs/createConfig.sh` to suit your YARR HW setup.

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
---
</div></details>

### 2. Config creation
`Yarr/src/configs/createConfig.sh` can make [config files](https://github.com/jlab-hep/Yarr/wiki/config-files)

```
$ cd Yarr/src/configs
$ ./createConfig.sh -a 'rd53a/fei4b' -m 'module-serial-number' -i 'path-to-userCfg' -c 'number of chips’ -d
e.g.) 
$ ./create_config.sh -a rd53a -m ABC-001 -r controller/specCfg.json -i testRunInfo.json -c 1 -d
Create rd53a/ABC-001/ABC-001_chip1.json
---------------------
name: ABC-001_chip1
chipId: 1
---------------------
Change name ... [<chipName>/n] 
n
Change chipId ... [#(chipId)/n] 
0
 
serial number: ABC-001
controller config: controller/specCfg.json
dcs config: testRunInfo.json
num of chips: 1
** ABC-001_chip1
    name: ABC-001_chip1
    chipId: 0
 
Make sure? [y/n]
y
Created config directory rd53a/ABC-001
Created rd53a/ABC-001/controller.json
Created rd53a/ABC-001/info.json
Created rd53a/ABC-001/connectivity.json
Created ABC-001_chip1.json
./bin/dbAccessor -C configs/rd53a/ABC-001/connectivity.json 
DBHandler: Register Component:
	connecitivity config file : configs/rd53a/ABC-001/connectivity.json
DBHandler: User Information 
	User name: Arisa_Kubota
	Institution: _Titech
	User identity: default
DBHandler: MAC Address: XX:XX:XX:XX:XX:XX
```
---
</div></details>

[Check detail](https://github.com/jlab-hep/Yarr/wiki/createConfig).

## 3) Scan

### 0. confirmation before scan
  * [info.json](https://github.com/jlab-hep/Yarr/wiki/Test-information)
  * [connectivity config](https://github.com/jlab-hep/Yarr/wiki/Connectivity)

### 1. Do a scan
Basic command: scanConsole with uploading database

<details><summary>Scan procedure (click)</summary><div>

```shell-session
$ ./bin/scanConsole -r <controller> -c <connectivity> -s <scan> -p -W -I <environment info> 
e.g.) 
$ ./bin/scanConsole -r configs/rd53a/ABC-001/controller.json -c configs/rd53a/ABC-001/connectivity.json -s configs/scans/rd53a/std_digitalscan.json -p -W -I configs/rd53a/ABC-001/info.json
``` 
---
</div></details>

You can check the results in '127.0.0.1:5000/localdb/' in browser if the viewer is running.

## 4) Useful scripts

<details><summary> Yarr/src/doScan_rd53a.sh (click)</summary><div>

`doScan_rd53a.sh` can run a single scan for rd53a.

```
$ ./doScan_rd53a.sh -m 'module-serial-number' -s 'scan-type' [-r ControllerCfg] [-n ConnectivityCfg] [-i EnvironmentCfg] [-c TargetCharge] [-t TargetTot] [-p TargetPreamp] [-M mask] [-d #upload into DB] [-l #save log file]
```

For example after creating config file with `createConfig.sh`,
```
$ cd Yarr/src
$ ./doScan_rd53a.sh -m ABC-001 -s std_digitalscan    # not upload into database
---> this can run: ./bin/scanConsole -r configs/rd53a/ABC-001/controller.json -c configs/rd53a/ABC-001/connectivity.json -s configs/scans/rd53a/std_digitalscan.json -p -m -1
$ ./doScan_rd53a.sh -m ABC-001 -s std_digitalscan -d # upload into database
---> this can run: ./bin/scanConsole -r configs/rd53a/ABC-001/controller.json -c configs/rd53a/ABC-001/connectivity.json -s
```
---
</div></details>

<details><summary> Yarr/src/doScan_fei4b.sh (click)</summary><div>

`doScan_fei4b.sh` can run a single scan for fei4b.

```
$ ./doScan_fei4b.sh -m 'module-serial-number' -s 'scan-type' [-r ControllerCfg] [-n ConnectivityCfg] [-i EnvironmentCfg] [-c TargetCharge] [-t TargetTot] [-p TargetPreamp] [-M mask] [-d #upload into DB] [-l #save log file]
```
 
For example after creating config file with `createConfig.sh`,
```
$ cd Yarr/src
$ ./doScan_fei4b.sh -m KEK-777 -s digitalscan    # not upload into database
---> this can run: ./bin/scanConsole -r configs/fei4b/KEK-777/controller.json -c configs/fei4b/KEK-777/connectivity.json -s digitalscan -p -m -1
$ ./doScan_fei4b.sh -m KEK-777 -s digitalscan -d # upload into database
---> this can run: ./bin/scanConsole -r configs/fei4b/KEK-777/controller.json -c configs/fei4b/KEK-777/connectivity.json -s digitalscan -p -m -1 -W -I configs/fei4b/KEK-777/info.json
```
---
</div></details>

<details><summary> Yarr/src/doEverything.sh (click)</summary><div>

`doEverything.sh` can run all scans. (QA)

```
$ ./doEverything.sh -a rd53a -m 'module-serial-number'    # not upload into database
$ ./doEverything.sh -a rd53a -m 'module-serial-number' -d # upload into database
```

For example,
```
$ cd Yarr/src
$ ./doEverything.sh -a rd53a -m ABC-001 -d
```
---
</div></details>
