# Getting start
## download
```
git clone https://github.com/jlab-hep/localDB-tools.git
cd localDB-tools/sync-tool
source setup_sync_tool.sh
```

## configure servers
edit `my_configure.yml` to config your local mongoDB server and master mongoDB server.

# Usage
```
./bin/localdbtool-sync.py  --sync-opt commit --config my_configure.yml
```

## options
* `--sync-opt`: options for sync-tool
  * `commit`: commit all new/modified data which taken on the local.
  * `push`: upload committed data to the master server.
  * `fetch`: get commits from the master server.
  * `pull`: get committed data from the master server.
* `-f|--config`: path to configure file.