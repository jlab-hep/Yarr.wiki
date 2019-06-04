This page is the instruction to install MongoDB libraries for centOS7.
> requirements
>* centOS7

# Installation
Install mongocxx, bsoncxx, boost libraries by using Software Collections repository.

### 1) Add centos-release-scl repository
```
sudo yum install centos-release-scl
```

### 2) Install
```
sudo yum install devtoolset-7 rh-mongodb36-mongo-cxx-driver-devel rh-mongodb36-boost-devel httpd.x86_64 openssl-devel
```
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