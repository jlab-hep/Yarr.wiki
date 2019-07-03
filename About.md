### OS supported by the Wiki
* centOS7

### Pre Requirements
These requirements will be not set by the setting scripts so user have to prepare before the installation.
* sudo user for the installation
* git
* GUI for the Viewer Application

### Requirements
These requirements will be set by the setting scripts.

* DAQ Server: YARR+Local DB

  * Libraries (MongoDB (v3.6.3), mongocxx (v3.2.0), OpenSSL)
    <details><summary>yum packages</summary><div>
    
    yum install ...
    ---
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

* DB Server: MongoDB + Viewer Application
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
    * Flask
    * Flask-PyMongo 
    * pdf2image 
    * Pillow 
    * prettytable
    * pymongo
    * python-dateutil
    * PyYAML
    ---
    </div></details>

  * PyROOT for making plots by the Viewer

### About mongo DB server 3.6.3
* [The MongoDB 3.6 Manual](https://docs.mongodb.com/v3.6/)

### About mongocxx (v3) driver 3.2.0
* [MONGODB C++ DRIVER MANUAL](http://mongocxx.org/)
* [MongoDB C++ Driver  mongocxx-3.2.0](http://mongocxx.org/api/mongocxx-3.2.0/)
* [mongodb/mongo-cxx-driver v3.2 on Github](https://github.com/mongodb/mongo-cxx-driver/tree/releases/v3.2)