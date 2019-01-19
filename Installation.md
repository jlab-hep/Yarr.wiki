## Requirements
  * centOS7

## Installer for FE-I4B
   You can install and compile following software and startby installer : 
`https://gitlab.cern.ch/hirose/mongodb_install/blob/master/db_install_fei4.sh`
   * libraries (python27, mongodb36, ... [[ref:Install libraries](https://github.com/jlab-hep/Yarr/wiki/Install-libraries)])
   * Yarr software for database ([[ref:Compile YARR SW](https://github.com/jlabhep/Yarr/wiki/Conmpile-YARR-SW)])
   * Viewer application software ([[ref:Web interface](https://github.com/jlabhep/Yarr/wiki/Web-interface)])

   usage)
   ```
   $ git clone https://gitlab.cern.ch/hirose/mongodb_install.git
   $ cd mongodb_install
   $ ./db_install_fei4.sh <dir_name>
   ---> Yarr SW will be installed in ./<dir_name> or ./Yarr without argument
   ---> Viewer application SW will be installed in /var/www/web-app-db-yarr
   ```

## For Installation Manually (Contents of Installer)
  * [Install libraries](https://github.com/jlab-hep/Yarr/wiki/Install-libraries)
  * [Compile YARR SW](https://github.com/jlabhep/Yarr/wiki/Conmpile-YARR-SW)
  * [Install and start server](https://github.com/jlab-hep/Yarr/wiki/Install-and-start-server)
  * [Web interface](https://github.com/jlabhep/Yarr/wiki/Web-interface)