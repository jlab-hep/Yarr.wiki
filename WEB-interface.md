You can check data in database via web interface with [viewer application](https://gitlab.cern.ch/akubota/web-app-db-yarr/blob/master/README.md
) powered by Python and Flask with PyMongo python module.
> requirements
>* centOS7
>* local database is running
>* ROOT software
>* python 2.X or 3.X which can use PyROOT

# Ready

## 1) Install pip and modules

1) Download web-app-db-yarr
   ```
   $ git clone https://gitlab.cern.ch/akubota/web-app-db-yarr.git
   ```

2) Install pip
   * python2
     ```
     $ sudo yum install epel-release
     $ sudo yum install python python-pip poppler-utils
     ```

   * python3
     ```
     sudo yum install epel-release
     sudo yum install python36 python36-devel python36-setuptools
     sudo easy_install-3.6 pip
     ```

   * In case of none-sudo user, do below to install on local.
     ```
     $ curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
     $ python get-pip.py --user
     ```

3) Install python modules
   ```
   $ cd web-app-db-yarr/scripts/install
   $ ./make_pipinstall.sh    # change PIPPATH in this script if you use python3
   $ sudo python pipinstall.py
   ```

## 2) Create configuration file
1) Copy yaml file
   ```
   $ cd web-app-db-yarr
   $ cp scripts/yaml/web-conf.yml conf.yml
   ```

2) Change `web-app-db-yarr/conf.yml` as your setup. 

   It looks like below :
   ```
   mongoDB:
     host: 127.0.0.1 # IP address where mongodb running
     port: 27017     # port of mongodb
     db: yarrdb
     userdb: userdb
 
   # For user authentication
   #username: viewer
   #password: viewerpass

   flask:
     host: 127.0.0.1 # IP address where the viewer running
     port: 5000      # port of the viewer
 
   # For summary.py
   summary:
     serial: AA-11        # serial number of module to add summary
     stage: encapsulation # stage to add summary
 
   python: 2
   ```
   
3) other setting
   ```
   $ source path/to/devtoolset-2/enable
   $ source path/to/bin/thispython.sh
   $ source path/to/bin/thisroot.sh
   ```

## 3) Start a web server
```
$ python app.py --config conf.yml

* Serving Flask app "app" (lazy loading)
* Running on http://127.0.0.1:5000/
```
> type "127.0.0.1:5000/yarrdb/" in browser to check the viewer
