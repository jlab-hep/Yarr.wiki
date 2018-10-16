## Start a Local server

### Load mongo DB source
`source /opt/rh/rh-mongodb36/enable`

### Create a config file for `mongod`
Create and open a config file named "mongod.conf", then copy below into config
```
# for documentation of all options, see:`
`#   http://docs.mongodb.org/manual/reference/configuration-options/`
`# Where and how to store data.`
`storage:
  dbPath: db
  journal:
    enabled: true`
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

### Start a server
`mongod --dbpath <databse path> > mongod.log &`

* `dbpath` is to set where data stored.
* `> mongod.log` is to write log into log file 
* `&` is to run at background

For example
`mongod --dbpath $HOME/work/YARR/src/data/db`