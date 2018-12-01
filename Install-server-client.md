There are 2 choices. Choose one of them.

### A.  Installing from centos-release-scl repository

`$ sudo yum install rh-mongodb36-mongodb-server rh-mongodb36-mongodb`

The binaries will be at
`/opt/rh/rh-mongodb36/root/usr/bin`

then,

`source /opt/rh/rh-mongodb36/enable`

### B. Installing from mongoDB repository
Please look at [Install MongoDB Community Edition on Linux](https://docs.mongodb.com/v3.6/administration/install-on-linux/) to install mongoDB server and client.

* Add repository
Create and open `/etc/yum.repos.d/mongodb-org-3.6.repo`, then insert below and save.
```
[mongodb-org-3.6]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/7Server/mongodb-org/3.6/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-3.6.asc
```
* Install

`$ yum install mongodb-org`<br>

## Check

`mogno --version`

The result will be like below:
```
MongoDB shell version v3.6.9
git version: 167861a164723168adfaaa866f310cb94010428f
OpenSSL version: OpenSSL 1.0.1e-fips 11 Feb 2013
allocator: tcmalloc
modules: none
build environment:
    distmod: rhel70
    distarch: x86_64
    target_arch: x86_64
```

* About mongo DB version

Install **version 3.6 server** because the library is suitable for version 3.6 server.


## If there is problem
* If SELinux is in enforcing mode, 

enable access to the relevant ports that the MongoDB deployment will use (e.g. 27017). <br>
For default settings, this can be accomplished by running: <br>
`$ semanage port -a -t mongod_port_t -p tcp 27017`

