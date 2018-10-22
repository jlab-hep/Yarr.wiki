## Local server?
A local server is an unique server for one user.

## 1.  Installed from centos-release-scl repository
### Load mongo DB source
If you installed mongo DB server from centos-release-scl repository, type below to load.

`source /opt/rh/rh-mongodb36/enable`


### Create a config file for `mongod`
Create and open a config file named "mongod.conf", then copy below into config
```
# for documentation of all options, see:
#   http://docs.mongodb.org/manual/reference/configuration-options/

# Where and how to store data.
storage:
  dbPath: db
  journal:
    enabled: true
#  engine:
#  mmapv1:
#  wiredTiger:

# where to write logging data.
systemLog:
  destination: file
  logAppend: true
  path: mongod.log

# network interfaces
net:
  port: 27017
  bindIp: 127.0.0.1

# how the process runs
processManagement:
  timeZoneInfo: /usr/share/zoneinfo
```

Caution
* "dbPath: db" in "storage:" means the data directory is 'db'. You need to make directory before start server
* "path: mongod.log" in "systemLog:" means the log will be stored into 'mongod.log'. 


### Start a server
`mongod --config mongod.conf &`

### Stop a server
Find job number by typing
`ps aux | grep mongod`

It will show as below

_hoge      359  5.7  0.6 976256 50072 ?        Sl   16:55   0:01 mongod --config mongod.conf_

In this case, the mongod job number is '359'.

Then kill mongod, `kill <job number>`


## 2. Installed from mongoDB repository
### Start a server
`systemctl start mongod.service`

### Ensure that MongoDB will start following a system reboot
`systemctl enable mongod.service`

### Stop a server
`systemctl stop mongod.service`
