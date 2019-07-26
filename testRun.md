schema

e.g.)
```json
{
	"_id" : ObjectId("5cb6de4d8b6de062447c4c92"),
	"sys" : {
		"rev" : 0,
		"cts" : ISODate("2019-04-17T08:05:33.241Z"),
		"mts" : ISODate("2019-04-17T08:05:33.241Z")
	},
	"testType" : "std_digitalscan",
	"runNumber" : 3120,
	"startTime" : ISODate("2019-04-17T08:05:33.240Z"),
	"passed" : true,
	"problems" : true,
        "qaTest" : false,
        "summary" : false,
        "dummy" : "false",
	"state" : "ready",
	"stage" : "Wire Bonded",
	"targetCharge" : 1000,
	"targetTot" : 9,
        "command" : "-c configs/connectivity/rd53a.json -r configs/controller/specCfg.json -s configs/scans/rd53a/std_digitalscan.json -W ",
	"comments" : [ ],
	"defects" : [ ],
	"dbVersion" : 1.0,
	"address" : "5d3a3d8dcf401b22f5d9b6c6",
	"user_id" : "5cb6dace8b6de042ef053b72",
	"ctrlCfg" : "5cb6de4d8b6de062447cvim4c95",
	"scanCfg" : "5cb6de4d8b6de062447c4c96",
	"finishTime" : ISODate("2019-04-17T08:05:55.337Z"),
	"plots" : [
		"EnMask",
		"L1Dist",
		"OccupancyMap"
	],
        "chipType" : "RD53A",
        "environment" : "...",
}
```

---

* `_id` : document id
* `sys` : system information of this document
  * `rev` : the number of revision
  * `cts` : created date
  * `mts` : modified date
* `testType` : the name of this test
* `runNumber` : the run number of this test
* `startTime` : start time of the test
* `passed`
* `problems`
* `summary` : boolean about representing ( true : this test is represented )
* `dummy`
* `state`
* `stage` : the process stage
* `targetCharge` : the target of the charge in tuning
* `targetTot` : the target of the ToT in tuning
* `command`
* `comments` : comments about this test
* `defects`
* `dbVersion` : the version of Database
* `address` : MAC address of the machine where you run the scanConsole
* `user_id` : document id of the user who run this scan
* `ctrlCfg` : controller config id (document id in 'config' collection)
* `scanCfg`: scan config id (document id in 'config' collection)
* `finishTime` : finish time of the test
* `plots` : names of output plots after scan
* `environment` : document id of the environment data
* `chipType`
