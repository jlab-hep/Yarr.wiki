This page describes how to install [libraries](https://github.com/jlab-hep/Yarr/wiki/libraries) and setup machine manually.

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

# Libraries Installation

## For DB Server

### 1) MongoDB

Please look at @Install MongoDB Community Edition on Linux](https://docs.mongodb.com/v3.6/administration/install-on-linux/) to install mongoDB server and client.

- version : v3.6

- yum installation for centOS7

  - Add yum repository

    Create `/etc/yum.repos.d/mongodb-org-3.6.repo` as below:

    ```bash
    [mongodb-org-3.6]
    name=MongoDB Repository
    baseurl=https://repo.mongodb.org/yum/redhat/7Server/mongodb-org/3.6/x86_64/
    gpgcheck=1
    enabled=1
    gpgkey=https://www.mongodb.org/static/pgp/server-3.6.asc
    ```

  - Install by yum

    ```bash
    $ sudo yum install -y mongodb-org.x86_64
    ```

- Start and Confirmation

  Add bindIp (default: '127.0.0.1') in MongoDB config file `/etc/mongod.conf`:

  ```yaml
  # mongod.conf
  .
  .
  .
  # network interfaces
  net:
    bindIp: 127.0.0.1,"HOST IP ADDRESS"  
    # Listen to local interface only, comment to listen on all interfaces.
    port: 27017
  ```

  And start MongoDB service and confirm it works.

  ```bash
  $ sudo systemctl start mongod.service
  $ sudo systemctl enable mongod.service
  $ mongo
  MongoDB shell version v3.6.8
  connecting to: mongodb://localhost:27017
  MongoDB server version: 3.6.8
  Server has startup warnings: 
  ```

### 2) Python

- version : v3.6

  Prepared Local DB tools are based on Python3.

- yum installation for centOS7

  ```bash
  $ sudo yum install -y　\
  epel-release.noarch \
  centos-release-scl.noarch \
  devtoolset-7.x86_64 \
  bc.x86_64 \
  python.x86_64 \
  python36 \
  python36-devel \
  python36-pip \
  python36-tkinter \
  ```

- Confirmation

  ```bash
  $ python36 --version
  Python 3.6.8
  ```

- Module Installation

  Local DB tools need some python modules.

  ```bash
  $ sudo pip3 install \
  arguments \
  coloredlogs \
  Flask \
  Flask-PyMongo \
  Flask-HTTPAuth \
  pdf2image \
  Pillow \
  prettytable \
  pymongo \
  python-dateutil \
  PyYAML \
  pytz \
  madplotlib \
  numpy \
  plotly \
  requests \
  tzlocal
  ```

Next step: [Setup Viewer Application](https://github.com/jlab-hep/Yarr/wiki/Setup-Viewer-Application)

## For DAQ Server

### 1) yum install

- Install by yum

  ```bash
  $ sudo yum install -y　\
  epel-release.noarch \
  centos-release-scl.noarch \
  openssl-devel
  bc.x86_64 \
  wget.x86_64 \
  mongodb-org.x86_64 \
  gnuplot.x86_64 \
  python.x86_64 \
  python36 \
  python36-devel \
  python36-pip \
  python36-tkinter \
  ```

### 2) Python Module install

Local DB tools need some python modules.

  ```bash
  $ sudo pip3 install \
  arguments \
  coloredlogs \
  Flask \
  Flask-PyMongo \
  Flask-HTTPAuth \
  pdf2image \
  Pillow \
  prettytable \
  pymongo \
  python-dateutil \
  PyYAML \
  pytz \
  madplotlib \
  numpy \
  plotly \
  requests \
  tzlocal
  ```

Next step: [Setup DAQ Server](https://github.com/jlab-hep/Yarr/wiki/Setup-DAQ-Server)

# FAQ

## Q. "No ROOT Software" is displayed in the browser by Viewer Application.

<details><summary>A. PyROOT is required for displaying plots in browser</summary><div>

1. Check if PyROOT is available

   ```bash
   $ for ii in 1 2 3 4; \
   do  if pydoc3 modules | \
   cut -d " " -f${ii} | \
   grep -x ROOT > /dev/null; \
   then echo "PyROOT is available"; \
   fi; \
   done

   PyROOT is available # Abailable
   "No message"        # Not available
   ``` 

2. Install ROOT software which can use PyROOT by Python3 

   ```bash
   $ root_install_dir=`pwd`
   $ wget https://root.cern.ch/download/root_v6.16.00.source.tar.gz
   $ tar zxf https://root.cern.ch/download/root_v6.16.00.source.tar.gz
   $ rm -f https://root.cern.ch/download/root_v6.16.00.source.tar.gz
   $ mv root-6.16.00 6.16.00
   $ mkdir 6.16.00-build
   $ cd 6.16.00-build
   $ cmake \
   -DCMAKE_INSTALL_PREFIX=${root_install_dir}/6.16.00-install \
   -DPYTHON_EXECUTABLE=/usr/bin/python36 \
   ../6.16.00
   $ cmake --build . -- -j4
   $ make install
   ```

3. Confirm if the installation was successful

   ```bash
   $ source ${root_install_dir}/6.16.00-build/bin/thisroot.sh
   $ for ii in 1 2 3 4; \
   do  if pydoc3 modules | \
   cut -d " " -f${ii} | \
   grep -x ROOT > /dev/null; \
   then echo "PyROOT is available"; \
   fi;  \
   done 

   PyROOT is available
   ```

</div></details>

## Q. How to access the Local DB from another machine (not localhost)

<details><summary>A. Opening firewall port is required for accessing Local DB from another machine</summary><div>

1. Confirm config file

   Add bindIp (default: '127.0.0.1') in MongoDB config file `/etc/mongod.conf`:
 
   ```yaml
   # mongod.conf
   .
   .
   .
   # network interfaces
   net:
     bindIp: 127.0.0.1,"<HOST IP ADDRESS> or <HOSTNAME>"  
     # Listen to local interface only, comment to listen on all interfaces.
     port: 27017
   ```
 
   And start MongoDB service and confirm it works.
 
   ```bash
   $ sudo systemctl restart mongod.service
   ```

2. Open port

   ```bash
   $ sudo firewall-cmd --zone=public --add-port=27017/tcp --permanent
   $ sudo firewall-cmd --reload
   ```

3. Confirm if the setting was successful

   Access `$ mongo --host "HOST IP ADDRESS"` from another machine.

   ```bash
   $ mongo -host "HOST IP ADDRESS"
   MongoDB shell version v3.6.8
   connecting to: mongodb://"HOST IP ADDRESS":27017
   MongoDB server version: 3.6.8
   Server has startup warnings: 
   ```

</div></details>

## Q. How to access the Viewer Application from another machine (not localhost)

<details><summary>A. Apache is required for accessing Viewer from another machine</summary><div>

1. Install libraries

   ```bash
   $ sudo yum install -y httpd.x86_64
   ```

2. Setup http protocol

   ```bash
   $ sudo /usr/sbin/setsebool -P httpd_can_network_connect 1
   $ cp ${db_tools_dir}/scripts/apache/config.conf /etc/httpd/conf.d/localDB-tools.conf
   ```

3. Open port

   ```bash
   $ sudo firewall-cmd --add-service=http --permanent
   $ sudo firewall-cmd --reload
   ```

4. Start service

   ```bash
   $ sudo systemctl start httpd
   $ sudo systemctl enable httpd
   ```

5. Confirm if the setting was successful

   Access "http://<ip address>:5000/" and Local DB Viewer page should be displayed on browser from another machine.

</div></details>

-------

Back to the page: [Installation](https://github.com/jlab-hep/Yarr/wiki/Installation)
