# Getting start
## download
```
git clone https://github.com/jlab-hep/localDB-tools.git
cd localDB-tools/sync-tool
source setup_sync_tool.sh
```

## configure servers
edit `my_configure.yml` to config your local mongoDB server and master mongoDB server.

## (ADVANCE) install to run sync-tool automatically
`make install` with root privileges. Then edit the configure file `/etc/localdbtools/default.yml`. The sync-tool `usr/bin/localdbtool-sync.py` will be run automatically as schedule task by `cron`. The `cron` configure is `/etc/cron.d/localdbtool-sync`. By default, the task will be Execute every day 3:00 am except Sunday.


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
  * `auto`: will do `commit`, `fetch`, `pull` and `push` in order.
* `-f|--config`: path to configure file.