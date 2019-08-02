```json
{
	"_id" : ObjectId("5d434398aa1d05a330d6b851"),
	"sys" : {
		"cts" : ISODate("2019-08-01T19:55:04.087Z"),
		"mts" : ISODate("2019-08-01T19:55:04.087Z"),
		"rev" : 0
	},
	"name" : "FEI4B-001_chip1",
	"chipId" : 1,
	"chipType" : "FE-I4B",
	"component" : "...",
	"address" : "5d434270aeeeeffb7d96892d",
	"user_id" : "5d434270aeeeeffb7d96892e",
	"dbVersion" : 1
}
```

---

* `_id` : document id (unique value created by MongoDB system)
* `sys` : system information of this document
  * `rev` : the number of revision
  * `cts` : created date
  * `mts` : modified date
* `name` : the name of this chip (should be serial number)
* `chipId` : chip ID
* `chipType` : the asic type of the chip
* `component` : document id of this chip in 'component' collection
* `address` : document id of the site where you register this component in 'institution' collection
* `user_id` : document id of the user who registered this component in 'user' collection
* `dbVersion` : the version of Database
