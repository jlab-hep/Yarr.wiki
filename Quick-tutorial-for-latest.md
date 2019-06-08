This page describes how to upload data into database by scanConsole in YARR.

## 0) Compile

```
cd path/to/Yarr
cd src
git checkout devel-localdb
make -j4
```

## 1) Login DB system

Login DB system before the scan (You can do it once when you start the machine).

```shell-session
cd Yarr/src
source dbLogin.sh <account name>   
  # set account name as you like and answer following questions
```
> Required information
>* Your name (FirstName LastName)
>* Your institution
>* Your identification key (if you want to set)
>* Location where you test
>* Machine's name

More detail: [here](https://github.com/jlab-hep/Yarr/wiki/dbLogin).

## 2) Create config files

`Yarr/src/configs/createConfig.sh` can create [config files](https://github.com/jlab-hep/Yarr/wiki/config-files) and write component data into database.

basic usage)
```
./createConfig.sh -a [rd53a/fei4b] -m [serial number] -c 1 -r [path/to/controller] -i [path/to/DCSconfig] -d
e.g.) 
./createConfig.sh -a rd53a -m ABC-001 -c 1 -r controller/specCfg.json -i testRunInfo.json -d
```
> config files are created in Yarr/src/configs/[rd53a/fei4b]/[serial number]
>* chip config files
>* connectivity.json
>* controller.json
>* info.json

<details><summary>flow) (click)</summary><div>

```
cd Yarr/src/configs
./createConfig.sh -a rd53a -m ABC-001 -c 1 -r controller/specCfg.json -i testRunInfo.json -d
Create rd53a/ABC-001/ABC-001_chip1.json
---------------------
chip serial number: ABC-001_chip1
---------------------
Set chipId for chip1... [#(chipId)] 
# set chipId for each chips and overwrite the chipId field in the chip config file
0

serial number: ABC-001
controller config: controller/specCfg.json
dcs config: testRunInfo.json
num of chips: 1
** ABC-001_chip1
    chip serial number: ABC-001_chip1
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
DBHandler: MAC Address: 30:9c:23:ab:70:cf
```
--> config files are created in Yarr/src/configs/rd53a/ABC-001

------
</div></details>

[More detail](https://github.com/jlab-hep/Yarr/wiki/createConfig).

## 3) Scan

### 0. confirmation before scan
  * [info.json](https://github.com/jlab-hep/Yarr/wiki/Test-information) <br>
    There are production information written in this file.
    * production stage name (default: "Testing")
    * DCS (default: None)
  * [connectivity config](https://github.com/jlab-hep/Yarr/wiki/Connectivity) <br>
    There are component information written in this file.
    * Module serial number
    * Chip serial number, config, tx/rx channel

### 1. Do a scan
Basic command: scanConsole with uploading database

```shell-session
./bin/scanConsole -r <controller> -c <connectivity> -s <scan> -p -W -I <environment info> 
e.g.) 
./bin/scanConsole -r configs/rd53a/ABC-001/controller.json -c configs/rd53a/ABC-001/connectivity.json -s configs/scans/rd53a/std_digitalscan.json -p -W -I configs/rd53a/ABC-001/info.json
``` 

You can check the results in '127.0.0.1:5000/localdb/' in browser if the viewer is running.

[More detail](https://github.com/jlab-hep/Yarr/wiki/detailScan).


### 2. Prepare DCS information (option)
More detail: [here](https://github.com/jlab-hep/Yarr/wiki/DCS-information).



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