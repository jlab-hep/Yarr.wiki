This page is the instruction to set Viewer Application(https://github.com/jlab-hep/localDB-tools).<br>
You can check data in database via web interface with Viewer Application powered by Python and Flask with PyMongo python module.
> requirements
>* centOS7
>* Local Database is running
>* ROOT software enabled by `source path/to/bin/thisroot.sh`
>* python 2.X or 3.X which can use PyROOT enabled by `source path/to/thispython.sh`

# Ready
## 0) environmental setting
   ```
   source /opt/rh/devtoolset-7/enable
   source /opr/rh/python27/thispython.sh
   ```

## 1) Install pip and modules

1) Download localDB-tools
   ```
   $ cd /var/www
   $ git clone https://github.com/jlab-hep/localDB-tools
   $ cd localDB-tools/viewer
   $ git checkout devel
   $ cd ../
   $ chown -R $USER localDB-tools
   $ chgrp -R $USER localDB-tools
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

   * In case of none-sudo user, do below to install on local.(not recommended)
     ```
     $ curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
     $ python get-pip.py --user
     ```

3) Install python modules
   ```
   $ cd localDB-tools/scripts/install
   # change PIPPATH in 'make_pipinstall.sh' if you use python3
   $ ./make_pipinstall.sh    
   $ sudo python pipinstall.py
   ```

## 2) Create configuration file
   ```
   $ cd localDB-tools/viewer
   $ cp ../scripts/yaml/web-conf.yml conf.yml
   ```

# Usage
   Check [Quick tutorial for Viewer](https://github.com/jlab-hep/Yarr/wiki/Quick-tutorial-for-Viewer)

---

# Advance : apache

The viewer can be accessed via apache. 

## 1) Configure apache2

   ```
   $ cd /var/www/localDB-tools
   $ sudo cp scripts/apache/config.conf /etc/httpd/conf.d/web-app-db-yarr.conf
   ```

   If you want to limit where to access the viewer, remove comment out and add `Allow from XXX`.

   For example, in case you allow access from `ac.jp`, you change the config file as below:
   ```
   <Proxy *>
       Order deny,allow
       Deny from all
       Allow from ac.jp
   #    Allow from all
   </Proxy>
   <Location /yarrdb/>
       Order deny,allow
       Deny from all
       Allow from ac.jp
   #    Allow from all
   </Location>
   <VirtualHost *:80>
     ProxyPreserveHost On
     ProxyRequests Off
     ProxyPass /yarrdb/ http://localhost:5000/yarrdb/
     ProxyPassReverse /yarrdb/ http://localhost:5000/yarrdb/
   </VirtualHost>
   ```

## 2) Allow httpd make network request
   This allows apache connect to mongo server
   ```
   $ sudo /usr/sbin/setsebool -P httpd_can_network_connect 1
   ```

## 3) Restart apache service
   ```
   $ sudo systemctl start httpd
   $ sudo systemctl enable httpd
   ```

## 4) Open 80 port if need
   ```
   sudo firewall-cmd --add-service=http --permanent
   sudo firewall-cmd --reload
   ```

-------

Back to the page: [Instllation](https://github.com/jlab-hep/Yarr/wiki/Installation)