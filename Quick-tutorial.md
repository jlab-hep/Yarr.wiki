### 1. Ready
component types: Front-end Chip, Module

In case of using one RD53A single chip card, create and edit connectivity config json (e.g. Yarr/src/config/connectivity/rd53a_setup.json)
```
{
    "chipType" : "RD53A",
    "chips" : [
        {
            "serialNumber": "0x0707",
            "config" : "configs/rd53a_test.json",
            "tx" : 0,
            "rx" : 0
        }
    ]
}
```


### 2. Use 'scanConsole'

Execute 'Yarr/src/tools/scanConsole.cpp' with option "-W \<Serial Number\>"

e.g.) `/bin/scanConsole -r configs/controller/specCfg.json -c configs/connectivity/rd53a_setup.json -p -s configs/scans/rd53a/std_analogscan.json -W 0x0707`


***

It will create "testRun" and "componentTestRun" document, at "testRun", "componentTestRun" collection in "yarrdb" database.

testRun looks like
```
> db.testRun.find().pretty()
{
        "_id" : ObjectId("5bc76aec859129609a53ea22"),
        "sys" : {
                "rev" : 0,
                "cts" : ISODate("2018-10-17T17:01:32.836Z"),
                "mts" : ISODate("2018-10-17T17:01:32.836Z")
        },
        "testType" : "digitalscan",
        "runNumber" : 275,
        "date" : ISODate("2018-10-17T17:01:32.836Z"),
        "institution" : "...",
        "userIdentity" : "...",
        "passed" : true,
        "problems" : true,
        "state" : "ready",
        "comments" : [ ],
        "attachments" : [
                {
                        "code" : "5bc76aec859129609a53ea24",
                        "dateTime" : ISODate("2018-10-17T17:01:32.864Z"),
                        "title" : "title",
                        "description" : "descrip",
                        "contentType" : "type",
                        "filename" : "JohnDoe.json"
                },
                {
                        "code" : "5bc76aec859129609a53ea27",
                        "dateTime" : ISODate("2018-10-17T17:01:32.869Z"),
                        "title" : "title",
                        "description" : "descrip",
                        "contentType" : "type",
                        "filename" : "JohnDoe_EnMask"
                },
                {
                        "code" : "5bc76aec859129609a53ea29",
                        "dateTime" : ISODate("2018-10-17T17:01:32.874Z"),
                        "title" : "title",
                        "description" : "descrip",
                        "contentType" : "type",
                        "filename" : "JohnDoe_EnMask"
                },
                {
                        "code" : "5bc76aec859129609a53ea2b",
                        "dateTime" : ISODate("2018-10-17T17:01:32.879Z"),
                        "title" : "title",
                        "description" : "descrip",
                        "contentType" : "type",
                        "filename" : "JohnDoe_L1Dist"
                },
                {
                        "code" : "5bc76aec859129609a53ea2d",
                        "dateTime" : ISODate("2018-10-17T17:01:32.883Z"),
                        "title" : "title",
                        "description" : "descrip",
                        "contentType" : "type",
                        "filename" : "JohnDoe_L1Dist"
                },
                {
                        "code" : "5bc76aec859129609a53ea2f",
                        "dateTime" : ISODate("2018-10-17T17:01:32.889Z"),
                        "title" : "title",
                        "description" : "descrip",
                        "contentType" : "type",
                        "filename" : "JohnDoe_OccupancyMap"
                },
                {
                        "code" : "5bc76aec859129609a53ea31",
                        "dateTime" : ISODate("2018-10-17T17:01:32.893Z"),
                        "title" : "title",
                        "description" : "descrip",
                        "contentType" : "type",
                        "filename" : "JohnDoe_OccupancyMap"
                }
        ],
        "defects" : [ ]
}
```

componentTestRun look like,
```
> db.componentTestRun.find().pretty()
{
        "_id" : ObjectId("5bc76aec859129609a53ea23"),
        "sys" : {
                "rev" : 0,
                "cts" : ISODate("2018-10-17T17:01:32.837Z"),
                "mts" : ISODate("2018-10-17T17:01:32.837Z")
        },
        "component" : "5bc76aa885912960524c2f32",
        "state" : "...",
        "stage" : "...",
        "testType" : "digitalscan",
        "testRun" : "5bc76aec859129609a53ea22",
        "qaTest" : false,
        "runNumber" : 275,
        "passed" : true,
        "problems" : true
}
```

