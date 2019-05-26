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
* `commit`
* `push`
* `fetch`
* `pull`