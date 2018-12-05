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

* Modify setting.sh
```
# set apache ( set true if you use apache, or false if not )
APACHE=false
# set python version ( set true if you use python3 , or false if you use python2 )
PYTHON3=false
# set IP address ( set IP address of the server or "127.0.0.1" if use local server )
CHANGEIP="'127.0.0.1'"
# set port of mongoDB ( set port of mongoDB, default number is 27017 )
CHANGEPORT="27017"
```

* Execute setting.sh
```
./setting.sh
```

* first time to use this application, execute pip install
```
$ cd web-app-db-yarr/scripts/install
$ ./make_pipinstall.sh
$ python pipinstall.py
```

* Run the application
```
python app.py

* Serving Flask app "app" (lazy loading)
* Running on http://localhost:5000/
```
type "localhost:5000" in browser to check the viewer

You can find more detail in https://gitlab.cern.ch/akubota/web-app-db-yarr/blob/master/README.md


