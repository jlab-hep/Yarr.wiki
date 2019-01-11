This page describes how to upload data into database after scan in YARR.

## 0) Select which FE-I4B or RD53A

   * For FE-I4B
   ```
   $ git checkout old-yarr-db
   $ make -j4
   ```

   * For RD53A
   ```
   $ git checkout database
   $ make -j4
   ```

## 1) Ready

### Add environment info
Change `Yarr/src/configs/testRunInfo.json` as test environment.
It looks like below :
```
{
   "assembly": {
        "stage": "encapsulation",              # assembly stage of this module
        "userIdentity": "FirstName_LastName",  # shifter's name
        "institution": "Abc_University"        # shifter's institution
   },
   "environments": [
        {
           "key": "lv",                        # key word of the environment item
           "value": "1.8",                     # value
           "description": "Low voltage [V]"    # description + unit
        },
        {
           "key": "lv_current",
           "value": "1.0",
           "description": "Low voltage current [A]"
        }
   ]
}
```

### Add module/chip info to connectivity
It will read module and chip serial # from connectivity. So, it is necessary to add these to connectivity you will use.

For example, in case of using one RD53A single chip card, create a connectivity config json and add `"serialNumber": "0x7777"`. It looks like below (e.g. Yarr/src/config/connectivity/rd53a_setup.json)
```
{
    "chipType" : "RD53A",
    "chips" : [
        {
            "serialNumber": "0x7777",
            "config" : "configs/rd53a_test.json",
            "tx" : 0,
            "rx" : 0
        }
    ]
}
```


## 2. Use 'scanConsole'

Execute 'Yarr/src/tools/scanConsole.cpp' with option "-W "

e.g.) 
```
/bin/scanConsole -r configs/controller/specCfg.json -p \
-c configs/connectivity/rd53a_setup.json \
-s configs/scans/rd53a/std_analogscan.json -W
```

* It will create component document of module/chips if there is no their.
* It will write all output files on scanConsole output directory to DB.
* For multi chips module, it will find and pick each chip's file by chip's name. So, do not change the chips' name during scan.

## Contents
  * [For FE-I4B](https://github.com/jlab-hep/Yarr/wiki/fei4b-quad)
  * [For RD53A](https://github.com/jlabhep/Yarr/wiki/rd53a)