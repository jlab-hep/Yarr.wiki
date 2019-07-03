
This page is the instruction to install MongoDB libraries.
> requirements
>* centOS7

# Installation

## For DB Server

### 1) yum install
- Add yum repository for MongoDB <span style="color:red">(Support: MongoDB v3.6.3)</span>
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
$ sudo yum install -y　\
epel-release.noarch \
centos-release-scl.noarch \
bc.x86_64 \
wget.x86_64 \
mongodb-org.x86_64 \
gnuplot.x86_64 \
python.x86_64 \
httpd.x86_64 \
python36 \
python36-devel \
python36-pip \
python36-tkinter \
```

- Load path
```bash
$ source /opt/rh/devtoolset-7/enable
```

### 2) pip install
```bash
$ sudo pip3 install \
arguments \
Flask \
Flask-PyMongo \
pdf2image \
Pillow \
prettytable \
pymongo \
python-dateutil \
PyYAML
```

### 3) service start
- Set MongoDB config file
Change host IP address (default: '127.0.0.1') in MongoDB config file `/etc/mongod.conf` if you will access Local DB Server from another DAQ machine:
```bash
# mongod.conf
...
# network interfaces
net:
  bindIp: 127.0.0.1, "host IP address"  # Listen to local interface only, comment to listen on all interfaces.
  port: 27000
```

- Start MongoDB Server
```bash
$ sudo systemctl start mongod httpd
$ sudo systemctl enable mongod httpd
```

- Confirmation
```bash
$ mongo --host localhost --port 27017
MongoDB shell version v3.6.8
connecting to: mongodb://localhost:27017
MongoDB server version: 3.6.8
Server has startup warnings: 
```

### 4) Advance
- PyROOT is required for displaying plots in browser:
```bash
# 1. Check if PyROOT is available
$ for ii in 1 2 3 4; \
do  if pydoc3 modules | \
cut -d " " -f${ii} | \
grep -x ROOT > /dev/null; \
then echo "PyROOT is available"; \
fi; \
done

PyROOT is available # Abailable
"No message"        # Not available 

# 2. Install ROOT software which can use PyROOT by Python3
$ root_install_dir=`pwd`
$ wget https://root.cern.ch/download/root_v6.16.00.source.tar.gz
$ tar zxf https://root.cern.ch/download/root_v6.16.00.source.tar.gz
$ rm -f https://root.cern.ch/download/root_v6.16.00.source.tar.gz
$ mv root-6.16.00 6.16.00
$ mkdir 6.16.00-build
$ cd 6.16.00-build
$ cmake -DCMAKE_INSTALL_PREFIX=${root_install_dir}/6.16.00-install -DPYTHON_EXECUTABLE=/usr/bin/python36 ../6.16.00
$ cmake --build . -- -j4
$ make install

# 3. Confirm if the installation was successful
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

- apache is required for accessing Viewer from another machine
```bash
# 1. Install libraries
$ sudo yum install -y httpd.x86_64

# 2. Setup http protocol
$ sudo /usr/sbin/setsebool -P httpd_can_network_connect 1
$ cp ${db_tools_dir}/scripts/apache/config.conf /etc/httpd/conf.d/localDB-tools.conf

# 3. Open port
$ sudo firewall-cmd --add-service=http --permanent
$ sudo firewall-cmd --reload
$ sudo firewall-cmd --zone=public --add-port=5000/tcp --permanent
$ sudo firewall-cmd --reload

# 4. Start service
$ sudo systemctl start httpd
$ sudo systemctl enable httpd

# 5. Confirm if the setting was successful
---> Access "http://<ip address>:5000/" and Local DB Viewer page should be displayed on browser from another machine.
```

## For DAQ Server

### 1) yum install
```bash
$ sudo yum install -y　\
epel-release.noarch \
centos-release-scl.noarch \
rh-mongodb36-mongo-cxx-driver-devel.x86_64 \
rh-mongodb36-boost-devel.x86_64 \
openssl-devel
bc.x86_64 \
wget.x86_64 \
mongodb-org.x86_64 \
gnuplot.x86_64 \
python.x86_64 \
httpd.x86_64 \
python36 \
python36-devel \
python36-pip \
python36-tkinter \
```




Install mongocxx, bsoncxx, boost libraries by using Software Collections repository.

### 1) Add centos-release-scl repository
```
sudo yum install centos-release-scl
```

### 2) Install
```
sudo yum install devtoolset-7 rh-mongodb36-mongo-cxx-driver-devel rh-mongodb36-boost-devel httpd.x86_64 openssl-devel
```
> Libraries
>* devtoolset-7 
>* rh-mongodb36-mongo-cxx-driver-devel
>* rh-mongodb36-boost-devel
>* httpd.x86_64
>* openssl-devel

### 3) Load Path
```
source /opt/rh/rh-mongodb36/enable
```

# Check

Check the libraries, 
```
echo $(pkg-config --cflags --libs libmongocxx)
```

This will show as below

```
 -I/opt/rh/rh-mongodb36/root/usr/include/mongocxx/v_noabi -I/opt/rh/rh-mongodb36/root/usr/include/bsoncxx/v_noabi -L/opt/rh/rh-mongodb36/root/usr/lib64 -lmongocxx -lbsoncxx  
```

* The header files will be at
`/opt/rh/rh-mongodb36/root/usr/include`

* The libraries will be at
`/opt/rh/rh-mongodb36/root/usr/lib64`

-------

Back to the page: [Installation](https://github.com/jlab-hep/Yarr/wiki/Installation)














-----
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

  ## Manual Installation
  * [Install libraries](https://github.com/jlab-hep/Yarr/wiki/Install-libraries)
  * [Install and start server](https://github.com/jlab-hep/Yarr/wiki/Install-and-start-server)
  * [Compile YARR SW](https://github.com/jlabhep/Yarr/wiki/Conmpile-YARR-SW)
  * [Web interface](https://github.com/jlabhep/Yarr/wiki/Web-interface)