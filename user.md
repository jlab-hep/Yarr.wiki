e.g.) 
```json
{
	"_id" : ObjectId("5cb6dace8b6de042ef053b72"),
	"sys" : {
		"rev" : 0,
		"cts" : ISODate("2019-04-17T07:50:39.122Z"),
		"mts" : ISODate("2019-04-17T07:50:39.122Z")
	},
	"userName" : "Arisa_Kubota",
	"userIdentity" : "default",
	"institution" : "Tokyo_Institute_Of_Technology",
        "machine" : "5cb6dace8b6de042ef053abc",
        "machineUser" : "kubota",
        "userType" : "readWrite",
        "dbVersion" : 1.0
}
```

---

* `_id` : document id
* `sys` : system information of this document
  * `rev` : the number of revision
  * `cts` : created date
  * `mts` : modified date
* `userName` : user's name (<first name>_<last name>)
* `userIdentity` : user's identity keyword
* `machine` : document id of the site collection
* `machineUser` : the environmental variable 'USER' of the machine
* `institution` : the name of institution where user belongs
* `userType` : the authority of this user
* `dbVersion` :  the version of Database
