This installation is for CentOS 7


### Add centos-release-scl repository
`sudo yum install centos-release-scl`


### Install libraries, mongocxx-v3 and boost
`sudo yum install rh-mongodb36-mongo-cxx-driver-devel rh-mongodb36-boost-devel`

* The header files will be at
`/opt/rh/rh-mongodb36/root/usr/include`

* The libraries will be at
`/opt/rh/rh-mongodb36/root/usr/lib64`

To load path, type
`source /opt/rh/rh-mongodb36/enable`

Check the libraries, 
`echo $(pkg-config --cflags --libs libmongocxx)`

This will show as below

_-I/opt/rh/rh-mongodb36/root/usr/include/mongocxx/v_noabi -I/opt/rh/rh-mongodb36/root/usr/include/bsoncxx/v_noabi -L/opt/rh/rh-mongodb36/root/usr/lib64 -lmongocxx -lbsoncxx_


### Install mongoDB server and client If need
`sudo yum install rh-mongodb36-mongodb-server rh-mongodb36-mongodb`

The binaries will be at
`/opt/rh/rh-mongodb36/root/usr/bin`