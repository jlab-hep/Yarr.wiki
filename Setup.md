This page describes how to setup Local DB system for YARR SW with Local DB system in DAQ Server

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
    ```