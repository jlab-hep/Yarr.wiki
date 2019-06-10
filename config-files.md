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

* [connectivity.json](https://github.com/jlab-hep/Yarr/wiki/Connectivity)
* controller.json : copied from `YARR/src/configs/controller/*.json`
* [serial number]\_chip#.json : copied from `configs/defaults/default_<asic>.json` and changed chipId and name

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
* [info.json](https://github.com/jlab-hep/Yarr/wiki/Test-information)
