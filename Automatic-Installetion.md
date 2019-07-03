This page describes how to install [libraries](https://github.com/jlab-hep/Yarr/wiki/libraries) and setup machine automatically using the installation.

Contents
---
* [Pre Requirements](#Pre-Requirements)
* [Libraries Installation](#Libraries-Installation)
  * [For DB Server](#For-DB-Server)
  * [For DAQ Server](#For-DAQ-Server)
* [FAQ](#FAQ)

# Pre Requirements
  * centOS7
  * sudo user account (for installation)
  * git         

    ```bash
    $ sudo yum install git
    ```
  * net-tools

    ```bash
    $ sudo yum install net-tools
    ```

# Libraries Installation

## For DB Server

* Installer: `localDB-tools/setting/setup_db_server.sh` 

  <span style="color:red">__requirement: sudo user account__</span>

  <span style="color:red">__This installer should be run once for setting the machine.__</span><br>
  <span style="color:red">__After the second run, the missing one will be installed with avoiding duplicate installation.__</span><br>
  <span style="color:red">__But Local DB will be initialized.__</span>

  * Install libraries
  * Open firewall port
  * Initialize Local DB
  * Start MongoDB service
  * <span style="color:red">required user account who is authorized for sudo in computer</span>

    ```bash
    $ git clone https://github.com/jlab-hep/localDB-tools.git
    $ cd localDB-tools/setting
    $ sudo ./setup_db_server.sh
    Local DB Server IP address: XXX.XXX.XXX.XXX
      
    Are you sure that's correct? [y/n]
    y
    # Answer here  
    
    [sudo] password for ${USER}: XXXXXX
    # Enter password
    # ---> process will be proceed
    ```
  
* Setup tool: `localDB-tools/setting/start_viewer.sh`

  <span style="color:red">__recommendation: non-sudo execution__</span>

  <span style="color:red">__This script should be run once for starting Viewer Application.__</span><br>
  <span style="color:red">__After the second run, the existing config could be overwritten.__</span>

  * create the config file

    ```bash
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

## For DAQ Server

* Installer: `YARR/localdb/setup_db_yarr.sh`

  <span style="color:red">__requirement: sudo user account__</span>

  <span style="color:red">__This installer should be run once for setting the machine.__</span><br>
  <span style="color:red">__After the second run, the missing one is installed with avoiding duplicate installation.__</span>

  * install libraries

    ```bash
    $ git clone https://gitlab.cern.ch/YARR/YARR.git
    $ cd YARR
    $ git checkout devel-localdb    
    $ cd localdb
    $ sudo ./setting_db_yarr.sh
    ```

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

  After installation, you can upload data into database with Yarr SW and check them with Viewer Application following tutorials:
  * [usage of Yarr SW with Local DB](https://github.com/jlab-hep/Yarr/wiki/Quick-tutorial-for-latest)
  * [usage of Viewer Application]()

# FAQ

-------

Back to the page: [Installation](https://github.com/jlab-hep/Yarr/wiki/Installation)

  ## Manual Installation
  * [Install libraries](https://github.com/jlab-hep/Yarr/wiki/Install-libraries)
  * [Install and start server](https://github.com/jlab-hep/Yarr/wiki/Install-and-start-server)
  * [Compile YARR SW](https://github.com/jlabhep/Yarr/wiki/Conmpile-YARR-SW)
  * [Web interface](https://github.com/jlabhep/Yarr/wiki/Web-interface)