This page describes how to install libraries for using Local DB system in scan by YARR SW.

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
  * YARR SW    
  ```bash
  git clone https://gitlab.cern.ch/YARR/YARR.git
  git checkout devel-localdb
  ```
  * Local DB Tools
  ```bash
  
  ```
# Libraries
  * Required libraries for Local Database system: [check](https://github.com/jlab-hep/Yarr/wiki/Install-libraries)
  * Required libraries for Viewer Application: [check](https://github.com/jlabhep/Yarr/wiki/Web-interface)

  ## (a) Automatic installation by the installer

  Libraries can be installed by the installer: `db_install.sh`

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

  ## (b) Manual Installation
  * [Install libraries](https://github.com/jlab-hep/Yarr/wiki/Install-libraries)
  * [Install and start server](https://github.com/jlab-hep/Yarr/wiki/Install-and-start-server)
  * [Compile YARR SW](https://github.com/jlabhep/Yarr/wiki/Conmpile-YARR-SW)
  * [Web interface](https://github.com/jlabhep/Yarr/wiki/Web-interface)