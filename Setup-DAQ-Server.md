This page describes how to setup Local DB system for YARR SW in DAQ Server

## Pre Requirements

- DAQ Server with [required libraries installed](https://github.com/jlab-hep/Yarr/wiki/Installation)

## Setup

* Setup tool: `YARR/localdb/setup_db.sh`

  <span style="color:red">__recommendation: non-sudo execution__</span>

  <span style="color:red">__This script should be run once for starting Viewer Application.__</span><br>
  <span style="color:red">__After the second run, the existing config could be overwritten.__</span>

  * make cache directory
  * make database config files

    ```bash   
    $ cd YARR/localdb
    $ ./setup_db.sh
    Enter the institution name where this machine (MAC address: ${macaddress}) is or 'exit' ...
    # Answer here and write this information to site config (address.json)
    ABC Laboratyry
  
    MongoDB Server Information
      IP address: 127.0.0.1
      port: 27017

    Test Site Information
      MAC address: XX.XX.XX.XX.XX.XX
      Machine Name: ${HOSTNAME}
      Institution: ABC Laboratyry
    
    Are you sure that's correct? [y/n]
    # Answer here and move on following process
    y
    ```

  Cache Directory `localdb` will be created in `${HOME}/.yarr`
  ```
  ${HOME}
  |-- .yarr
         |-- localdb
                |-- etc
                |    |-- database.json
                |    |-- address.json
                |    |-- ${USER}_user.json
                |-- lib
                |-- tmp
                |    |-- _db
                |    |-- _failed
                |    |-- _log
                |-- var
                     |-- cache
                           |-- _scan
  ```
  
  Default config files for Local DB will be created in `${HOME}/.yarr/localdb/etc`
  
  <details><summary>database.json</summary><div>

    ```json
    {
        "hostIp": "127.0.0.1",
        "hostPort": "27017",
        "dbName": "localdb",
        "cachePath": "${HOME}/.yarr/localdb",
        "stage": [
            "Bare Module",
            "Wire Bonded",
            "Potted",
            "Final Electrical",
            "Complete",
            "Loaded",
            "Parylene",
            "Initial Electrical",
            "Thermal Cycling",
            "Flex + Bare Module Attachment",
            "Testing"
        ],
        "environment": [
            "vddd_voltage",
            "vddd_current",
            "vdda_voltage",
            "vdda_current",
            "hv_voltage",
            "hv_current",
            "temperature"
        ],
        "component": [
            "Front-end Chip",
            "Front-end Chips Wafer",
            "Hybrid",
            "Module",
            "Sensor Tile",
            "Sensor Wafer"
        ]
    }
    ```
  
  </div></details> 

  <details><summary>address.json</summary><div>

    ```json
    {
        "macAddress": "XX.XX.XX.XX.XX.XX",
        "hostname": "HOSTNAME",
        "institution": "ABC_Laboratory"
    }
    ```

  </div></details>

  <details><summary>${USER}_user.json</summary><div>

    ```json
    {
        "userName": "${USER}",
        "institution": "${HOSTNAME}",
        "userIdentity": "default"
    }
    ```
  </div></details>