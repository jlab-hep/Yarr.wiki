Please convert the scheme if you use old ver of DB (old-sw-old-db/old-db) before using DB SW (v1.0).

# 0. Ready


```
# Configs for web viewer

mongoDB:
    host: 127.0.0.1
    port: 28000
    db: yarrdb
    #db: yarrdb_test
    #db: yarrdb_latest
    userdb: userdbA
    version: 1.0

    # For user authentication
    #username: user
    #password: pwd

flask:
    host: 192.168.1.43
    #host: 127.0.0.1 
    port: 5000
# For summary.py
summary:
    serial: KEK-149        # serial number of module to add summary
    #stage: encapsulation # stage to add summary
    stage:

python: 2
timezone: 9 
```

# 1. replicate

```
$ python copyDB.py --config ../../conf.yml
# Converting flow
        1. Replicate : python copyDB.py    : yarrdb      ---> yarrdb_copy
        2. Convert   : python convertDB.py : yarrdb(old) ---> yarrdb(new)
        3. Confirm   : python confirmDB.py : yarrdb(new) ---> yarrdb(confirmed)

# This is the stage of step1. Replicate

--- function list ---  
 0. replicate: yarrdb      ---> yarrdb_copy (overwritten)
 1. restore:   yarrdb_copy ---> yarrdb      (overwritten)
 2. remove:    yarrdb_copy ---> drop
 3. exit

# Enter function number >> 1

# yarrdb_copy is found.

# Do you make it back to the original DB: yarrdb_copy ---> yarrdb? (y/n) > y

# Restoring ...
        [Start]  2019-04-21T17:17:30
        [Finish] 2019-04-21T17:23:42
# Succeeded in Restoring.

# Exit ...
```

# 2. convert

```
$ python convertDB.py --config ../../conf.yml
# Converting flow
        1. Replicate : python copyDB.py    : yarrdb      ---> yarrdb_copy
        2. Convert   : python convertDB.py : yarrdb(old) ---> yarrdb(new)
        3. Confirm   : python confirmDB.py : yarrdb(new) ---> yarrdb(confirmed)

# This is the stage of step2. Convert
# It is recommended to run "copyDB.py" first.

# Do you convert db scheme? (y/n) > y
# Convert database scheme: yarrdb
        2019-04-21T17:41:43 [Start]
        2019-04-21T17:41:43 Module: <serial number>
        2019-04-21T17:43:07 Done.
        2019-04-21T18:10:16 [Finish]
        # Succeeded to convert.

# The path to log file: ./log/logCh_0421_1741.txt

# Exit ...
```

# 3. confirm

```
$ python cofirmDB.py --config ../../conf.yml
# Converting flow
        1. Replicate : python copyDB.py    : yarrdb      ---> yarrdb_copy
        2. Convert   : python convertDB.py : yarrdb(old) ---> yarrdb(new)
        3. Confirm   : python confirmDB.py : yarrdb(new) ---> yarrdb(confirmed)
                1. module data
                2. stage name
                3. environment key
                4. file data
                5. chip data
                6. check all data

# This is the stage of step3. Confirm
# It must be run after step2. Convert

# Do you confirm new db? (y/n) > y
# Confirm the module data ...

# Finish

# Confirm the stage name ...

#########################################
###        encapsulation(HV0)         ###
#########################################
   Module    :    from    -     to
-----------------------------------------
     QU-10    : 2019.02.26 - 2019.02.26
-----------------------------------------

# This stage name is not written in /home/kubota/.yarr/database.json
# Then, it must be changed to the name in following list.
# Select the stage from the list after checking data (ref ./log/logCo_0421_1839.txt)

----- stage list ----- 
 0   : Bare Module
 1   : Wire Bonded
 2   : Potted
 3   : Final Electrical
 4   : Complete
 5   : Loaded
 6   : Parylene
 7   : Initial Electrical
 8   : Thermal Cycling 
 9   : Flex + Bare Module Attachment
 10  : unknown ---> skip to convert this stage name

# Enter stage number >> 2
###### Confirmation before the convert ######
---------------------------------------------
 before the convert  --->  after the convert
 encapsulation(HV0)  --->        Potted
     __stage__       --->     Wire Bonded
    encapslation     --->        Potted
   encapsulation     --->        Potted
       (HV0)         --->     Wire Bonded
     __STAGE__       --->     Wire Bonded
      wirebond       --->     Wire Bonded
   wirebond(HV0)     --->     Wire Bonded
---------------------------------------------

# Do you continue to convert their names for changing DB scheme? (y/n) > y

# Start the convert... 
# Complete the convert of the stage name.
# Finish

# Confirm the environmental key ...

#############################################################
###  module_temperature  :   Temperature on Al side [C]   ###
#############################################################

# This key is not written in /home/kubota/.yarr/database.json
# Then, it must be changed to the name in following list.
# Select the environmental key from the list after checking data (ref ./log/logCo_0421_1839.txt)

----- key list -----   
 0   : lv
 1   : hv
 2   : lv_current
 3   : hv_current
 4   : temperature
 5   : unknown ---> skip to convert this stage name

# Enter key number >> 4

###### Confirmation before the convert ######
---------------------------------------------
 before the convert  --->  after the convert
 module_temperature  --->     temperature
---------------------------------------------

# Do you continue to convert their key names for changing DB scheme? (y/n) > y

# Start the convert... 

# Complete the convert of the environmental key name.

# Finish

# Checking broken data ...

# Finish

# Checking fs.files ...

# Finish

# Checking chip data ...

# Finish

# Checking every collection ...

# Confirmed no problems with the conversion of DB scheme.
# The replica of DB can be deleted by python copyDB.py.

# Finish

# Start time: 2019-04-21T18:39:26
# Finish time: 2019-04-21T18:41:29
# Total time: 0:02:03.551827 [s]

# The path to log file: ./log/logCo_0421_1839.txt

# Exit ...
```