This page describes about libraries required for Local DB

### OS supported by the Wiki
* centOS7

## For DAQ Server
  * [YARR](https://gitlab.cern.ch/YARR/YARR)
    (currently "devel-localdb" branch is development branch of Localdb)
  
  * Libraries (MongoDB (v3.6.3), mongocxx (v3.2.0), OpenSSL)
    <details><summary>yum packages</summary><div>
    
    yum install ...
    ---
    * git
    * net-tools
    * epel-release.noarch
    * centos-release-scl.noarch
    * bc.x86_64
    * rh-mongodb36-mongo-cxx-driver-devel.x86_64 (v3.2.0)
    * rh-mongodb36-boost-devel.x86_64
    * mongodb-org.x86_64
    * devtoolset-7.x86_64
    * gnuplot.x86_64
    * openssl-devel
    ---
    </div></details>

    <details><summary>pip modules</summary><div>

    pip install ...
    ---
    * arguments
    * coloredlogs
    * Flask
    * Flask-PyMongo
    * Flask-HTTPAuth 
    * pdf2image 
    * Pillow 
    * prettytable
    * pymongo
    * python-dateutil
    * PyYAML
    * pytz
    * matplotlib
    * numpy
    * plotly
    * requests
    * tzlocal
    ---
    </div></details>

## For DB Server
  * [Local DB Tools](https://github.com/jlab-hep/localDB-tools.git)
  * Libraries (MongoDB (v3.6.3), Python3)
    <details><summary>yum packages</summary><div>
    
    yum install ...
    ---
    * epel-release.noarch
    * centos-release-scl.noarch
    * bc.x86_64
    * mongodb-org.x86_64
    * devtoolset-7.x86_64
    * gnuplot.x86_64
    * python.x86_64
    * httpd.x86_64
    * python36
    * python36-devel
    * python36-pip
    * python36-tkinter
    ---
    </div></details>

    <details><summary>pip modules</summary><div>

    pip install ...
    ---
    * arguments
    * coloredlogs
    * Flask
    * Flask-PyMongo
    * Flask-HTTPAuth 
    * pdf2image 
    * Pillow 
    * prettytable
    * pymongo
    * python-dateutil
    * PyYAML
    * pytz
    * matplotlib
    * numpy
    * plotly
    * requests
    * tzlocal
    ---
    </div></details>

  * PyROOT for making plots by the Viewer
