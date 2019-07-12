This page describes how to setup Viewer Application in DB Server

## Pre Requirements

- DB Server with [required libraries installed](https://github.com/jlab-hep/Yarr/wiki/Installation)

## Setup

* Setup tool: `localDB-tools/setting/start_viewer.sh`

  <span style="color:red">__recommendation: non-sudo execution__</span>

  <span style="color:red">__This script should be run once for starting Viewer Application.__</span><br>
  <span style="color:red">__After the second run, the existing config could be overwritten.__</span>

  * create the config file

    ```bash
    $ git clone https://github.com/jlab-hep/localDB-tools.git
    $ cd localDB-tools/setting
    $ ./start_viewer.sh [-i ip address (option)] [-p port (option)]
    # Set ip address and port where MongoDB is running
    # if you run the Viewer Application in the server
    # different from the one MongoDB is running
    Local DB Server IP address: XXX.XXX.XXX.XXX
    Local DB Server port: XXXXX

    Are you sure that's correct? [y/n]
    y
    # Answer here
    # ---> start the Viewer Application
    # ---> you can check the page in the local web browser
    #      by accessing http://localhost:5000/localdb/
    ```