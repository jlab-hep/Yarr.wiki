### 1. Register some component
component types: Front-end Chip, Module

In case of using 1 FE-I4B chip, create a component json (e.g. component-MA-00.json)
```
{
  "serialNumber": "MA-00",
  "componentType": "Front-end Chip"
}
```
Then, use 'Yarr/src/tools/localUploader.cpp' to write into DB.

`./bin/localUploader component component-MA-00.json`

The data will be at "component" collection in "yarrdb" database


### 2. Use 'scanConsole'

Execute 'Yarr/src/tools/scanConsole.cpp' with option "-W \<Serial Number\>"

e.g.) `./bin/scanConsole -r configs/specCfg.json -c configs/test-fei4b.json -p -s digitalscan -W MA-00`

It will create "testRun" and "componentTestRun" document, at "testRun", "componentTestRun" collection in "yarrdb" database.

