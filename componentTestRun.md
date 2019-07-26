e.g.) 
```json
{
	"_id" : ObjectId("5cb6db928b6de04a4a3217a4"),
	"sys" : {
		"rev" : 0,
		"cts" : ISODate("2019-04-17T07:53:54.319Z"),
		"mts" : ISODate("2019-04-17T07:53:54.319Z")
	},
	"component" : "5cb6db418b6de04719047503",
	"state" : "...",
	"testType" : "std_digitalscan",
	"testRun" : "5cb6db918b6de04a4a3217a2",
	"qaTest" : false,
	"runNumber" : 3119,
	"passed" : true,
	"problems" : true,
	"tx" : 0,
	"rx" : 0,
        "chipId" : 0,
        "geomId" : 0,
	"dbVersion" : 1,
	"beforeCfg" : "5cb6db958b6de04a4a3217af",
	"afterCfg" : "5cb6dba78b6de04a4a3217b0",
	"attachments" : [
		{
			"code" : "5cb6dba88b6de04a4a3217b1",
			"dateTime" : ISODate("2019-04-17T07:54:16.100Z"),
			"title" : "EnMask",
			"description" : "describe",
			"contentType" : "dat",
			"filename" : "EnMask.dat"
		},
		{
			"code" : "5cb6dba88b6de04a4a3217b3",
			"dateTime" : ISODate("2019-04-17T07:54:16.102Z"),
			"title" : "EnMask",
			"description" : "describe",
			"contentType" : "png",
			"filename" : "EnMask.png"
		}
	]
}

```

---

* `_id` : document id
* `sys` : system information of this document
  * `rev` : the number of revision
  * `cts` : created date
  * `mts` : modified date
* `component` : document id of the component tested
* `state` : 
* `testType` : the name of this test
* `testRun` : document id of this test
* `qaTest` : 
* `runNumber` : the run number of this test
* `passed` : 
* `problems` : 
* `tx` : tx channel of this component in this test
* `rx` : rx channel of this component in this test
* `chipId` : chip ID
* `geomId` : geometrical ID
* `dbVersion` :  the version of Database
* `beforeCfg` : chip config (before the test) id (document id in 'config' collection)
* `afterCfg` : chip config (after the test) id (document id in 'config' collection)
* `attachments` : the output data of Yarr in this test
  * `code` : data id (document id in fs.files)
  * `dateTime` : uploaded date
  * `title` : title of the plot
  * `description`
  * `contentType` : the format of this data
  * `filename` : the name of this data
