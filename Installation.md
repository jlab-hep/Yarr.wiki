## Requirements
  * centOS7
  * user account who is authorized for sudo in computer
  * git
    ```
    sudo yum install git
    ```
  * Yarr SW
    ```
    git clone https://gitlab.cern.ch/YARR/YARR.git
    git checkout devel-database
    ```

## Installer
  You can install and compile following software and start mongodb and httpd server by this installer : `db_install.sh`

  ```
  cd path/to/Yarr
  cd localdb
  sudo db_install.sh
  ```

  After installation, you can upload data into database with Yarr SW and check them with Viewer application following tutorials:
  * [usage for Yarr SW](https://github.com/jlab-hep/Yarr/wiki/Quick-tutorial-for-latest)

## For Manual Installation
  * [Install libraries](https://github.com/jlab-hep/Yarr/wiki/Install-libraries)
  * [Compile YARR SW](https://github.com/jlabhep/Yarr/wiki/Conmpile-YARR-SW)
  * [Install and start server](https://github.com/jlab-hep/Yarr/wiki/Install-and-start-server)
  * [Web interface](https://github.com/jlabhep/Yarr/wiki/Web-interface)