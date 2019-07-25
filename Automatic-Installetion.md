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
  * git, net-tools      

    ```bash
    $ sudo yum install git net-tools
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

    ```bash
    $ git clone https://github.com/jlab-hep/localDB-tools.git
    $ cd localDB-tools/setting
    $ ./db_server_install.sh
    This script performs ...

     - Install yum packages: '/work/lazulite/localDB-tools/setting/requirements-yum.txt'
            $ sudo yum install $(cat /work/lazulite/localDB-tools/setting/requirements-yum.txt)
     - Install pip modules: '/work/lazulite/localDB-tools/setting/requirements-pip.txt'
            $ sudo pip3 install $(cat /work/lazulite/localDB-tools/setting/requirements-pip.txt)
     - Start Apache Service:
            $ sudo /usr/sbin/setsebool -P httpd_can_network_connect 1
            $ sudo firewall-cmd --add-service=http --permanent
            $ sudo firewall-cmd --reload
            $ sudo systemctl start httpd
     - Initialize Local DB Server:
            IP address: 192.168.1.43
            port      : 27017
            Backup data in Local DB ('/var/lib/mongo') into '/var/lib/mongo-190726.tar.gz'
            Reset data in Local DB
     - Start MongoDB Service:
            $ sudo firewall-cmd --zone=public --add-port=27017/tcp --permanent
            $ sudo firewall-cmd --reload
            $ sudo systemctl start mongod
            $ sudo systemctl enable mongod

    Continue? [y/n]
    > y
    # Answer here  

    [sudo] password for ${USER}: XXXXXX
    # Enter password
    # ---> process will be proceed
    <lots of texts>

    Finished installation!!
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

-------

Back to the page: [Installation](https://github.com/jlab-hep/Yarr/wiki/Installation)
