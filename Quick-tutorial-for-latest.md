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

(e.x.)
```shell-session
$ source dbLogin.sh Arisa
User Config file is not exist: /home/kubota/.yarr/Arisa_user.json
 
Enter your name (<first name> <last name>) or 'exit' ... 
> Arisa Kubota
 
Enter your institution (ABC Laboratory) or 'exit' ... 
> Tokyo Institute of Technology
 
You can set the identification key (e.x. nickname, SW version you use ...)
Do you want to set the identification key? [y/n]
    y => continue to set the identification key
    n => set the identification key 'default'
> n
 
Logged in User Information
  Account: Arisa
  Name: Arisa_Kubota
  Institution: Tokyo_Institute_of_Technology
  Identity: default
 
Are you sure that's correct? [y/n]
> y
 
DBHandler: Login user: 
	account: Arisa

DBHandler: Register user's information: 
	user name : Arisa_Kubota
	institution : Tokyo_Institute_of_Technology
	user identity : default

Create User Config file: /home/kubota/.yarr/Arisa_user.json
 
DBHandler: Register this MAC address XX:XX:XX:XX:XX:XX ... 
	Input institution's name > Tokyo Institute of Technology
	Input machine's name > lazulite

DBHandler: Register site 
	Address: XX:XX:XX:XX:XX:XX
	Institution: Tokyo_Institute_of_Technology
	Name: lazulite
```

<details><summary>(second login) (click)</summary><div>

```
User Config file is exist: /home/kubota/.yarr/Arisa_user.json
 
Logged in User Information
  Account: Arisa
  Name: Arisa_Kubota
  Institution: Tokyo_Institute_of_Technology
  Identity: default
 
Are you sure that's correct? [y/n]
> y
 
DBHandler: Login user: 
	account: Arisa

DBHandler: Register user's information: 
	user name : Arisa_Kubota
	institution : Tokyo_Institute_of_Technology
	user identity : default

DBHandler: Already exist, exit.
Create User Config file: /home/kubota/.yarr/Arisa_user.json
```

---
</div></details>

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

**usage of createConfig.sh**

(basic use procedure)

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
---

<details><summary>to write component information into DB after config creation (click)</summary><div>

`./createConfig.sh -d` can write component information into database after config creation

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
---
</div></details>

<details><summary>to reset config files based on the existing connectivity.json (click)</summary><div>

`./createConfig.sh` can reset chip config files based on existing connectivity.json and chip config files

```
$ cd Yarr/src/configs
$ ./createConfig.sh -a 'rd53a/fei4b' -m 'module-serial-number'
e.g.) ./create_config.sh -a rd53a -m ABC-001
Config files of ABC-001 are already exist, then move it to backup directory
( Created rd53a/ABC-001/info.json         <--- reset user config if you specify new one with '-i <new user config>' )
( Create rd53a/ABC-001/controller.json    <--- reset controller config if you specify new one with '-r <new controller config>' )
Reset ABC-001_chip1.json                  <--- chipId and name refers to existing chip config
```
---
</div></details>

<details><summary>to reset all config files (click)</summary><div>

`./createConfig.sh -R` can recreate config files (reset all config files and settings)

```
$ cd Yarr/src/configs
$ ./create_config.sh -a 'rd53a/fei4b' -m 'module-serial-number' -R
e.g.) ./create_config.sh -a rd53a -m ABC-001 -R
Reset config files of ABC-001
Move config files to backup directory before reset
Continue to remake config files ... [y/n]    <--- you can continue to create configs with "-i 'path-to-userCfg' -c 'number of chips’"
```
---
</div></details>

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
