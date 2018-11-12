# Web interface 
This web interface is to view, edit, delete data that token by database for yarr. It is powered by Python and Flask with PyMongo python module.

## Installation

### Install on user directory
In case of none-sudo user, 

* Install pip
```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python get-pip.py --user
```

* Install python modules
```
pip install --user flask-pymongo pdf2image
```

## Start a web server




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