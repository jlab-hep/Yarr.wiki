# What is it?
A master server is a public server to communication between your lab and outside. Be careful everything and think again WHAT YOU ARE DOING when you follow this article.

## READ BEFORE CREATE A MASTER SERVER
https://www.mongodb.com/blog/post/mongodb-security-part-ii-10-mistakes-that-can



# Manage Users

## Ready
As a administrator, 

### Create a new role
```
use admin
db.createRole(
   { role: "changeOwnPasswordCustomDataRole",
     privileges: [
        {
          resource: { db: "", collection: ""},
          actions: [ "changeOwnPassword", "changeOwnCustomData" ]
        }
     ],
     roles: []
   }
)
```
[ref](https://docs.mongodb.com/manual/tutorial/change-own-password-and-custom-data/)

### Create an administrator user
```
use admin
db.createUser(
  {
    user: "adminuser",
    pwd: "adminpassword",
    roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
  }
)
```

### Create a normal user
* Read and Write privilege
```
use localdb
db.createUser(
   {
     user: "username",
     pwd: "userpassword",
     roles: [ "readWrite", { role:"changeOwnPasswordCustomDataRole", db:"admin" } ]
   }
)
```

* Read only privilege
```
use localdb
db.createUser(
   {
     user: "username",
     pwd: "userpassword",
     roles: [ "read", { role:"changeOwnPasswordCustomDataRole", db:"admin" } ]
   }
)
```

## Start a mongo server with authentication
Add below in the configuration file, then restart the mongo server.
```
security:
    authorization: enabled
```

or add `--auth` when you type `mongodb`


## As a mongo user
### Connect
`mongo --host "your master server ip" --port 27017 -u "your user name" --authenticationDatabase 'localdb' -p`

then, input password

### Change password
```
use localdb
db.updateUser(
   "username",
   {
      pwd: "KNlZmiaNUp0B"
   }
)
```
[ref](https://docs.mongodb.com/manual/tutorial/change-own-password-and-custom-data/)



# Use x.509 Certificates instead of password authentication for TSL/SSL
## Create certification
### for root
```
sudo openssl genrsa -out rootCA.key 2048
sudo openssl req -x509 -new -nodes -key rootCA.key -sha256 -days 1024 -out rootCA.pem
```

### for mongodb
```
sudo openssl genrsa -out mongodb.key 2048
sudo openssl req -new -key mongodb.key -out mongodb.csr
```

common-name should be bound IP address. e.g. 192.168.1.32

### x509
```
sudo openssl x509 -req -in mongodb.csr -CA rootCA.pem -CAkey rootCA.key -CAcreateserial -out mongodb.crt -days 500 -sha256
sudo cat mongodb.key mongodb.crt > mongodb.pem
```

## Copy files
```
sudo cp mongodb.pem /etc/ssl/mongodb.pem
sudo cp rootCA.pem /etc/ssl/ca.pem
```

## Enable TLS/SSL
in /etc/mongod.conf, add ssl
```
net:
  port:27017
  bindIp: 127.0.0.1
  ssl:
    mode: requireSSL
    PEMKeyFile: /etc/ssl/mongodb.pem
    CAFile: /etc/ssl/ca.pem
```

Restart server
```
sudo systemctl restart mongod.service
```

## Create client certification
```
sudo openssl genrsa -out testuser.key 2048
sudo openssl req -new -key testuser.key -out testuser.csr
```
common-name should be bound IP address. e.g. 192.168.1.32

### x509
```
sudo openssl x509 -req -in testuser.csr -CA rootCA.pem -CAkey rootCA.key -CAcreateserial -out testuser.crt -days 500 -sha256
sudo cat testuser.key testuser.crt > testuser.pem
```

Then, give your client, rootCA.pem as as ca.pem, and testuser.pem


## Log in
```
mongo --ssl --sslCAFile ca.pem --sslPEMKeyFile testuser.pem --host "your master server ip" --port 27017 -u "your user name" --authenticationDatabase 'localdb' -p
```
or
```
mongo --ssl --sslCAFile ca.pem --sslPEMKeyFile testuser.pem --host "your master server ip" --port 27017
use localdb
db.auth("your user name", "your password")
```

[ref](https://medium.com/@rajanmaharjan/secure-your-mongodb-connections-ssl-tls-92e2addb3c89)
[ref](https://www.codeproject.com/Articles/1227164/Using-Encryption-and-Authentication-to-Secure-Mong)