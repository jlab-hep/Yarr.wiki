You can check data in database via web interface with [viewer application](https://gitlab.cern.ch/akubota/web-app-db-yarr/blob/master/README.md
) powered by Python and Flask with PyMongo python module.
> requirements
>* centOS7
>* local database is running
>* ROOT software
>* python 2.X or 3.X which can use PyROOT

# Ready
## 0) environmental setting
   ```
   $ source path/to/devtoolset-2/enable
   $ source path/to/bin/thispython.sh
   $ source path/to/bin/thisroot.sh
   ```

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
   ```
   $ cd web-app-db-yarr
   $ cp scripts/yaml/web-conf.yml conf.yml
   ```

# Usage
   Check [Quick tutorial for Viewer](https://github.com/jlab-hep/Yarr/wiki/Quick-tutorial-for-Viewer)