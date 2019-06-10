`YARR/src/configs/createConfig.sh` can create config files and write component data into database.

basic usage)
```
cd YARR/src/configs

./createConfig.sh \
-a [rd53a/fei4b] \
-m [serial number] \
-c [number of chips] \
-r [path/to/controller] \
-i [path/to/DCSconfig] \
-d

e.g.) 
./createConfig.sh \
-a rd53a \
-m ABC-001 \
-c 1 \
-r controller/specCfg.json \
-i testRunInfo.json \
-d
```

## structure

* YARR/src/configs
  * rd53a or fei4b
    * serial number
      * <serial number>_chip#.json : config file for chip
      * connectivity.json          : connectivity config file
      * controller.json            : controller config file (default is copied from specCfg.json)
      * info.json                  : test information config file
      * <backup>                   : backup directory

## config files

<details><summary>connectivity.json (click)</summary><div>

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
            "config": "configs/rd53a/'module-serial-number'/'module-serial-number'_chip1.json",
            "tx": 'tx_fix',
            "rx": 'rx_start'
        },
        {
            "serialNumber": "'module-serial-number'_chip2",
            "componentType": "Front-end Chip",
            "chipId": 2,
            "config": "configs/rd53a/'module-serial-number'/'module-serial-number'_chip2.json",
            "tx": 'tx_fix',
            "rx": 'rx_start'+1
        },
        {
            "serialNumber": "'module-serial-number'_chip3",
            "componentType": "Front-end Chip",
            "chipId": 3,
            "config": "configs/rd53a/'module-serial-number'/'module-serial-number'_chip3.json",
            "tx": 'tx_fix',
            "rx": 'rx_start'+2
        },
        {
            "serialNumber": "'module-serial-number'_chip4",
            "componentType": "Front-end Chip",
            "chipId": 4,
            "config": "configs/rd53a/'module-serial-number'/'module-serial-number'_chip4.json",
            "tx": 'tx_fix',
            "rx": 'rx_start'+3
        }
    ]
}
```
---
</div></details>

<details><summary>controller.json (click)</summary><div>

Make it by copying specCfg.json in default.

```
{
    "ctrlCfg" : {
        "type": "spec",
        "cfg" : {
            "specNum" : 0,
            "spiConfig" : 541200,
            "autoZero" : {
                "word" : 1549575846,
                "interval" : 500
            },
            "cmdPeriod" : 6.25e-9
        }
    }
}
```
---
</div></details>

<details><summary> [serial number]_chip#.json (click) </summary><div>

Chip config is copied from default_<asic>.json and changed chipId and name:

```
{
    "ASIC": {
        "Parameter": {
            "ChipId": #,
            "Name": "<serial number>_chip1"
        }
    }
}
```
---
</div></details>

<details><summary>info.json (click)</summary><div>
Make it to suit test environment. (ref. `Yarr/src/configs/testRunInfo.json`)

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
---
</div></details>
