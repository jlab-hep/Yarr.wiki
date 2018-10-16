## Local server?
A local server is an unique server for one user.

### Load mongo DB source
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

## Stop a server
Find job number by typing
`ps aux | grep mongod`

It will show as below

_hoge      359  5.7  0.6 976256 50072 ?        Sl   16:55   0:01 mongod --config mongod.conf_

In this case, the mongod job number is '359'.

Then kill mongod, `kill <job number>`



## Advance
Be careful and think again what you are doing before go on.

### Open port
```
firewall-cmd --zone=public --add-port=27017/tcp --permanent
firewall-cmd --reload
``` 
