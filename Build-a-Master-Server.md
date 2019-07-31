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
    user: "adminname",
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


# Certificate and TSL/SSL


[ref](https://www.codeproject.com/Articles/1227164/Using-Encryption-and-Authentication-to-Secure-Mong)