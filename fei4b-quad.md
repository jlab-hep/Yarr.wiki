Here, you should use the git branch `old-yarr-db`. You can check it by typing `git branch`. 'old-yarr-db' is developed based on old YARR SW, to use scan for FEI4B CHIP.

## Scan 
Scripts

### 1. create connectivity for DB
A connectivity is used for DB on YARR SW. It contains serialNumber of module and chips.
```
cd old-yarr-db/src/configs
./create_fei4b_4chip_config.sh KEK-777
```

