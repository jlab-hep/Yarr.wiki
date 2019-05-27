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
./bin/localdbtool-sync.py --config my_configure.yml --sync-opt commit
```

## options
* `--sync-opt`
  * `commit`: commit all new/modified data which taken on the local.
  * `push`: upload committed data to the master server.
  * `fetch`: get commits from the master server.
  * `pull`: get committed data from the master server.