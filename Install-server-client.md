### Install mongoDB server and client If need
There are 2 choices.
1.  One is installing from centos-release-scl repository

`$ sudo yum install rh-mongodb36-mongodb-server rh-mongodb36-mongodb`

The binaries will be at
`/opt/rh/rh-mongodb36/root/usr/bin`

2. Another one is installing from mongoDB repository

`$ sudo vim /etc/yum.repos.d/mongodb-org-3.6.repo`
```
[mongodb-org-3.6]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/7Server/mongodb-org/3.6/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-3.6.asc
```
`$ yum install mongodb-org`<br>
If you are using SELinux, you must configure SELinux to allow MongoDB to start on Red Hat Linux-based systems (Red Hat Enterprise Linux or CentOS Linux).<br>
If SELinux is in enforcing mode, enable access to the relevant ports that the MongoDB deployment will use (e.g. 27017). 
See Default MongoDB Port for more information on MongoDB’s default ports. 
For default settings, this can be accomplished by running:<br>
`$ semanage port -a -t mongod_port_t -p tcp 27017`


Please look at [Install MongoDB Community Edition on Linux](https://docs.mongodb.com/v3.6/administration/install-on-linux/) to install mongoDB server and client. Note, install **version 3.6 server** because the library is suitable for version 3.6 server.