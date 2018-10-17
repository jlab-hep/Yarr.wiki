## Advance
Be careful and think again what you are doing before go on.

To open a server, we recommend to install mongo DB server from official rpm repository.

After install a mongo DB server.

* Start mongod
```
systemctl enable mongod
systemctl start mongod
```


* Open port
```
firewall-cmd --zone=public --add-port=27017/tcp --permanent
firewall-cmd --reload
``` 
