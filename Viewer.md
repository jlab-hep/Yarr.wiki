# Introduction
The Viewer is a beautiful and convenient web interface for LocalDB.

We can:
* check data
* register module/chip (under construct)
* sync (not implemented yet)


# Install

## 0) Configuration file

1) Change `localDB-tools/viewer/conf.yml` as your setup. 

   It looks like below :
   ```
   mongoDB:
     host: 127.0.0.1 # IP address where mongodb running
     port: 27017     # port of mongodb
     db: localdb
     userdb: userdb
     version: 1.0
 
   # For user authentication
   #username: viewer     # not required
   #password: viewerpass # not required

   flask:
     host: 127.0.0.1 # IP address where the viewer running
     port: 5000      # port of the viewer
 
   python: 2         # version of python you use
   ```


## 1) Start a web server
```
$ cd path/to/localDB-tools/viewer
$ python app.py --config conf.yml

* Serving Flask app "app" (lazy loading)
* Running on http://127.0.0.1:5000/
```
> type "127.0.0.1:5000/localdb/" in browser to check the viewer <br>
> also type "127.0.0.1/localdb/" is avalable to check after starting apache system (ref : [installation](https://github.com/jlab-hep/Yarr/wiki/Web-interface)/Advance)