# (in edit)

Prepare the environmental dat file or json file to upload DCS data in scan into DB.

## A. Environmental Dat File
Prepare the environmental dat file written in this format.

![DCS data](https://github.com/jlab-hep/localDB-tools/blob/devel/docs/images/dcs_file.png)

```
%Y-%m-%dT%H:%M:%S DCS_value
```
e.g.) /tmp/lv.dat
```
2019-06-05T12:00 1.80
2019-06-05T12:10 1.81
2019-06-05T12:20 1.80
2019-06-05T12:30 1.81
2019-06-05T12:40 1.80
2019-06-05T12:50 1.80
2019-06-05T13:00 1.81
2019-06-05T13:10 1.81
```

And set path to dat file for the DCS key in json file.

<details><summary>e.g.) info.json (click)</summary><div>

```
{
    "environments":[
        {
            "key": "lv",
            "path": "/tmp/lv.dat"
        }
    ]
}
```
</div></details>

Set description to distinguish between the data with the same key.

<details><summary>e.g.) info.json (click)</summary><div>

```
{
    "environments":[
        {
            "key": "temperature",
            "path": "/tmp/temperature_Module.dat",
            "description": "Module temperature [C]"
        },
        {
            "key": "temperature",
            "path": "/tmp/temperature_Room.dat",
            "description": "Room temperature [C]"
        }
    ]
}
```
</div></details>


DCS data while scanning (from one minute before the start of the scan to the finish of the scan) will be uploaded into DB by scanConsole with option `-I path/to/info.json` if the key of DCS has been registered in DB.

The key of DCS can be registered using dbRegister:
```
$ cd Yarr/src
$ ./bin/dbRegister -K <key of DCS> -d <description (DON'T USE SPACE but UNDERBAR '_')>
$ e.g.) ./bin/dbRegister -K lv -d Low_Voltage_[V]
```

## B. Environmental Json File
Prepare the environmental json file written in this format.

<details><summary>e.g.) info.json (click)</summary><div>

```
{
    "environments":[
        {
            "key": "lv",
            "value": 1.8
        }
    ]
}
```
</div></details>

DCS data will be uploaded into DB by scanConsole with option `-I path/to/info.json` if the key of DCS has been registered in DB.

Set description to distinguish between the data with the same key.

<details><summary>e.g.) info.json (click)</summary><div>

```
{
    "environments":[
        {
            "key": "temperature",
            "value": 25,
            "description": "Module temperature [C]"
        },
        {
            "key": "temperature",
            "value": 25,
            "description": "Room temperature [C]"
        }
    ]
}
```
</div></details>
