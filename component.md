e.g.) chip component
```
{
	"_id" : ObjectId("5cb6db418b6de04719047503"),
	"sys" : {
		"rev" : 0,
		"cts" : ISODate("2019-04-17T07:52:33.527Z"),
		"mts" : ISODate("2019-04-17T07:52:33.527Z")
	},
	"serialNumber" : "RD53A-002_chip1",
	"componentType" : "Front-end Chip",
	"chipType" : "RD53A",
	"chipId" : 0,
	"address" : "XX:XX:XX:XX:XX:XX",
	"user_id" : "5cb6dace8b6de042ef053b72",
	"dbVersion" : 1.0
}
```

e.g.) module component
```
{
	"_id" : ObjectId("5cb6db408b6de04719047502"),
	"sys" : {
		"rev" : 0,
		"cts" : ISODate("2019-04-17T07:52:33.509Z"),
		"mts" : ISODate("2019-04-17T07:52:33.509Z")
	},
	"serialNumber" : "RD53A-002",
	"chipType" : "RD53A",
	"componentType" : "Module",
	"children" : 1,
	"address" : "XX:XX:XX:XX:XX:XX",
	"user_id" : "5cb6dace8b6de042ef053b72",
	"dbVersion" : 1.0
}
```

---

* `_id` : document id (unique value created by MongoDB system)
* `sys` : system information of this document
  * `rev` : the number of revision
  * `cts` : created date
  * `mts` : modified date
* `serialNumber` : the serial number of this component
* `chipType` : the asic type of the chip
* `componentType` : the type of component (e.g. "Module", "Front-end Chip")
* `chipId` : chip ID (only written in the document of the component "Front-end Chip")
* `children` : the number of children which this component has (only written in the document of parent component)
* `address` : MAC address of the machine where you run the scanConsole
* `user_id` : user's id (the document id in 'user' collection) who registered the component
* `dbVersion` : the version of Database
