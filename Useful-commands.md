First connect to mongo DB server,for example type `mongo`

* show dbs: List all database name

* use <database name>: switch to specific database. e.g.) `use yarrdb`

* db.getCollectionNames(): List all collection name in the specific database.

* db.<collection name>.find().pretty(): Output all data in the specific collection. e.g.)`db.component.find().pretty()`
