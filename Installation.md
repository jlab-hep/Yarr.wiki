This page describes how to install libraries for using Local DB system in scan by YARR SW.

* [Pre Requirements](#Pre-Requirements)
* Installer 
  * [for DB Server](#For-DB-Server)
  * [for DAQ Server](#For-DAQ-Server)
* [Manual Instllation](#Manual-Installation)

# Pre Requirements
  * centOS7
  * user account who is authorized for sudo in computer
  * git         
  ```bash
  sudo yum install git
  ```
  * net-tools
  ```bash
  sudo yum install net-tools
  ```

# Libraries

  ## Installer

  Some setting scripts can install libraries and set environments on the server.

  ### For DB Server
    * [Detail Required Libraries](https://github.com/jlabhep/Yarr/wiki/Web-interface)
    * [Detail Required Libraries](https://github.com/jlab-hep/Yarr/wiki/Install-libraries)
    * Installer: `localDB-tools/setting/setup_db_server.sh` 

      install libraries, open firewall port, initialize Local DB by default data set, and start MongoDB service <br>
      <span style="color:red">required user account who is authorized for sudo in computer</span>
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
    * `localDB-tools/setting/start_viewer.sh`

      create the config file and start Viewer Application
      ```bash
      $ cd localDB-tools/setting
      $ ./start_viewer.sh [-i ip address] [-p port]
      # set ip address and port where MongoDB is running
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

  ### For DAQ Server
    * [Detail Required Libraries](https://github.com/jlab-hep/Yarr/wiki/Install-libraries)
    * Installer: `YARR/localdb/setup_db_yarr.sh`

      install libraries, make cache directory, and make database config files
      ```bash
      $ git clone https://gitlab.cern.ch/YARR/YARR.git
      $ cd YARR
      $ git checkout devel-localdb    
      $ cd localdb
      $ sudo ./setting_db_yarr.sh
     ```

TODO


  usage) required user account who is authorized for sudo in computer
  ```
  cd path/to/Yarr
  cd localdb
  ./db_install.sh
  [2019-05-31 05:47:01]  Start installing necessary packages...
  [2019-05-31 05:47:01]  Adding mongodb-org-3.6 repository.
  [sudo] password for user: XXXXXXX:          # Enter password
  ```

  ---> Libraries will be installed

  ---> Viewer Application SW will be installed in /var/www/localDB-tools

  After installation, you can upload data into database with Yarr SW and check them with Viewer Application following tutorials:
  * [usage of Yarr SW with Local DB](https://github.com/jlab-hep/Yarr/wiki/Quick-tutorial-for-latest)
  * [usage of Viewer Application]()

  ## Manual Installation
  * [Install libraries](https://github.com/jlab-hep/Yarr/wiki/Install-libraries)
  * [Install and start server](https://github.com/jlab-hep/Yarr/wiki/Install-and-start-server)
  * [Compile YARR SW](https://github.com/jlabhep/Yarr/wiki/Conmpile-YARR-SW)
  * [Web interface](https://github.com/jlabhep/Yarr/wiki/Web-interface)