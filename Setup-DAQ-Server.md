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
    $ git clone https://gitlab.cern.ch/YARR/YARR.git
    $ checkout devel-localdb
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

  <details><summary>directory structure</summary><div>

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
  
  </div></details>

  Check default database config files [here](https://github.com/jlab-hep/Yarr/wiki/database-config-file).