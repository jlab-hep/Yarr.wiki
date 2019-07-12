# Manage Users

## Create a role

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
[ref] (https://docs.mongodb.com/manual/tutorial/change-own-password-and-custom-data/)


## Create an administrator user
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

## Create a normal user
### Read and Write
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

### Read only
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

## Change password
```
use localdb
db.updateUser(
   "username",
   {
      pwd: "KNlZmiaNUp0B"
   }
)
```
[ref] (https://docs.mongodb.com/manual/tutorial/change-own-password-and-custom-data/)


