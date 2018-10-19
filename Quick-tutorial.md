### 1. Register chip component
component types: Front-end Chip, Module

In case of using one RD53A chip, create a component json (e.g. component-MA-00.json)
```
{
  "serialNumber": "MA-00",
  "componentType": "Front-end Chip"
}
```
Then, use 'Yarr/src/tools/dbWriteComponent.cpp' to write into DB.

`./bin/dbWriteComponent component-MA-00.json`

The data will be at "component" collection in "yarrdb" database
```
> db.component.find().pretty()
{
        "_id" : ObjectId("5bc76aa885912960524c2f32"),
        "componentType" : "Front-end Chip",
        "serialNumber" : "MA-00"
}
```
### 1.5 Register module

### 2. Use 'scanConsole'

Execute 'Yarr/src/tools/scanConsole.cpp' with option "-W \<Serial Number\>"

e.g.) `./bin/scanConsole -r configs/specCfg.json -c configs/test-fei4b.json -p -s digitalscan -W MA-00`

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

