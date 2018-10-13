Local server

Load mongo DB 3.6
`source /opt/rh/rh-mongodb36/enable`

Start server
`mongod --dbpath <databse path> > mongod.log &`

* `dbpath` is to set where data stored.
* `> mongod.log` is to write log into log file 
* `&` is to run at background

For example
`mongod --dbpath $HOME/work/YARR/src/data/db`