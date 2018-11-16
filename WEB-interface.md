# Web interface 
This web interface is to view, edit, delete data that token by database for yarr. It is powered by Python and Flask with PyMongo python module.

## Installation


### Install pip and modules

* Install pip

`sudo yum install python-pip`

In case of none-sudo user, do below to install on local.
```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python get-pip.py --user
```

* Install python modules

`sudo pip install flask-pymongo pdf2image python-dateutil`
In case of non-sudo user, add `--user` option to install on local.


## Start a web server

* requirements
   * mongodb is running
   * added the path to ROOT library where ROOT.py is
   * python 2.X or 3.X which can use PyROOT

* Download web-app-db-yarr
```
git clone https://gitlab.cern.ch/akubota/web-app-db-yarr.git
```

* Modify some codes in app.py

in the beginning part 
```
app.config["MONGO_URI"] = "mongodb://<IP address>:<port>/<dbName>"
client = MongoClient(host=<IP address>, port=<port>)
userdb = client[<User dbName>]
# IP address : "localhost" or IP address of server with mongodb
# port : TCP port used by mongodb (default:27017)
# dbName : select database to show (default:yarrdb)
```
in the last part
```
app.run(host='<IP address>')
# IP address : "127.0.0.1" or IP address of the machine that flask app is running
```

* Run the application
```
python app.py

* Serving Flask app "app" (lazy loading)
* Running on http://localhost:5000/
```
type "localhost:5000" in browser to check the viewer


# mongoui
It is a kind of mongo gui to view data in JSON document. It allows to add, edit, delete documents.

Requires Node.js
```
sudo yum install epel-release
sudo yum install nodejs
```
then, download mongoui
```
git clone https://github.com/azat-co/mongoui.git
cd mongoui
git checkout v4.2.1
npm i
npm i opn
```

To start, type `node .` or `npm start`

It will open http://localhost:3001 automatically