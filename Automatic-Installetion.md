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

* Installer: `localDB-tools/setting/db_server_install.sh` 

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
    $ sudo ./db_server_install.sh
    Local DB Server IP address: XXX.XXX.XXX.XXX
      
    Are you sure that's correct? [y/n]
    y
    # Answer here  
    
    [sudo] password for ${USER}: XXXXXX
    # Enter password
    # ---> process will be proceed
    ```

Next step: [Setup Viewer Application](https://github.com/jlab-hep/Yarr/wiki/Setup-Viewer-Application)

## For DAQ Server

* Installer: `YARR/localdb/db_yarr_install.sh`

  <span style="color:red">__requirement: sudo user account__</span>

  <span style="color:red">__This installer should be run once for setting the machine.__</span><br>
  <span style="color:red">__After the second run, the missing one is installed with avoiding duplicate installation.__</span>

  * install libraries

    ```bash
    $ git clone https://gitlab.cern.ch/YARR/YARR.git
    $ cd YARR
    $ git checkout devel-localdb    
    $ cd localdb
    $ sudo ./db_yarr_install.sh
    ```

Next step: [Setup DAQ Server](https://github.com/jlab-hep/Yarr/wiki/Setup-DAQ-Server)

# FAQ

-------

Back to the page: [Installation](https://github.com/jlab-hep/Yarr/wiki/Installation)

  ## Manual Installation
  * [Install libraries](https://github.com/jlab-hep/Yarr/wiki/Install-libraries)
  * [Install and start server](https://github.com/jlab-hep/Yarr/wiki/Install-and-start-server)
  * [Compile YARR SW](https://github.com/jlabhep/Yarr/wiki/Conmpile-YARR-SW)
  * [Web interface](https://github.com/jlabhep/Yarr/wiki/Web-interface)