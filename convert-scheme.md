Please convert the scheme if you use old version of DB (old-db-v/old-sw-old-db-v/db-v0.8) before using DB SW (v1.0).

___Be sure to back up DB before proceeding with the conversion process.___

<details><summary> how to get the backup of DB (click) </summary><div>

```
 $ sudo systemctl stop mongod.service
 $ date=`date +"%y%m%d"`
 $ sudo tar zcvf mongo-${date}.tar.gz /var/lib/mongo
 $ sudo systemctl restart mongod.service
```
</div></details>

# Conversion flow
  ### 1. Replicate : python copyDB.py    : yarrdb      ---> yarrdb_copy
  ### 2. Convert   : python convertDB.py : yarrdb(old) ---> yarrdb(new)
  ### 3. Confirm   : python confirmDB.py : yarrdb(new) ---> yarrdb(confirmed)

# 0. Ready

## 1. Clone
   ```
    $ git clone https://github.com/jlab-hep/localDB-tools.git
    $ cd localDB-tools/scripts/writeDB
   ```

## 2. conf.yml

   Modify conf.yml as your DB in web-app-db-viewer.

   ___Set the old version of DB in conf.yml to 0.5 (old-db-v/old-sw-old-db-v)___ <br>
   ___Set the old version of DB in conf.yml to 0.8 (db-v0.8)___ <br>
   ___Set the version of DB in conf.yml to 1.0___
  
   <details><summary> conf.yml (click) </summary><div> 
   
   ```
   # Configs for web viewer

   mongoDB:
       host: 127.0.0.1
       port: 27017
       db: yarrdb
       userdb: userdb
       oldversion: 0.5            ### set version 0.5 (old-db-v/old-sw-db-v)
#       oldversion: 0.8            ### set version 0.8 (db-v0.8)
       version: 1.0               ### set version 1.0

       # For user authentication 
       #username: user
       #password: pwd

   flask:
       host: 127.0.0.1
       port: 5000

   python: 2                      ### set as your setup
   timezone: 9                    ### set as your setup
   ```

   </div></details>

## 3. database.json
   Prepare config file of database if you don't have `${HOME}/.yarr/database.json`.

   ```
    $ cd Yarr/src
    $ source dbLogin.sh <account>
    ...
    Create DB Config file: ${HOME}/.yarr/database.json
   ```
   
   <details><summary> database.json (click) </summary><div> 

   ```
   {
       "stage": [
           "Bare Module",
           "Wire Bonded",
           "Potted",
           "Final Electrical",
           "Complete",
           "Loaded",
           "Parylene",
           "Initial Electrical",
           "Thermal Cycling",
           "Flex + Bare Module Attachment"
       ],
       "environment": [
           "lv",
           "hv",
           "lv_current",
           "hv_current",
           "temperature"
       ],
       "component": [
           "Front-end Chip",
           "Front-end Chips Wafer",
           "Hybrid",
           "Module",
           "Sensor Tile",
           "Sensor Wafer"
       ]
   }
   ```

   </div></details>

# 1. replicate : copyDB.py

`copyDB.py` can replicate your DB (old) before conversion. <br>
Select the process you want to run from the list. <br>
It might take about 5 min for DB with the size 3.5 GB.

___DO NOT kill the process with ctrl+C.___

  * function list in copyDB.py
    * replicate: yarrdb      ---> yarrdb_copy (overwritten) <br>
      ... __Replicate your DB before conversion__
    * restore:   yarrdb_copy ---> yarrdb      (overwritten) <br>
      ... __If you have some problems in conversion, you can restore the DB from the replica and start over.__
    * remove:    yarrdb_copy ---> drop <br>
      ... __You can drop the replica after conversion succeeded.__
    * exit 

<details><summary> process flow (click) </summary><div>

```
$ python copyDB.py --config ../../conf.yml
# Conversion flow
        1. Replicate : python copyDB.py    : yarrdb      ---> yarrdb_copy
        2. Convert   : python convertDB.py : yarrdb(old) ---> yarrdb(new)
        3. Confirm   : python confirmDB.py : yarrdb(new) ---> yarrdb(confirmed)

# This is the stage of step1. Replicate

--- function list ---  
 0. replicate: yarrdb      ---> yarrdb_copy (overwritten)
 1. restore:   yarrdb_copy ---> yarrdb      (overwritten)
 2. remove:    yarrdb_copy ---> drop
 3. exit
 
# Enter function number >> 0                                 ### answer it
 
# Do you replicate DB: yarrdb ---> yarrdb_copy? (y/n) > y    ### answer it
 
# Replicating database to "yarrdb_copy" for replica ... 
	2019-04-21T20:48:39 [Start]
	2019-04-21T20:48:42 [Finish]
# Succeeded in replicating.
 
# Exit ...
```

</div></details>

# 2. convert : convertDB.py

`convertDB.py` can convert your DB (old).

It is recommended to run `copyDB.py` before running `convertDB.py`.

The conversion is done automatically after answering the first confirmation.

It might take about 30 min for DB with the size 3.5 GB.

___DO NOT kill the process with ctrl+C.___

<details><summary> process flow (click) </summary><div>

```
$ python convertDB.py --config ../../conf.yml
# Conversion flow
        1. Replicate : python copyDB.py    : yarrdb      ---> yarrdb_copy
        2. Convert   : python convertDB.py : yarrdb(old) ---> yarrdb(new)
        3. Confirm   : python confirmDB.py : yarrdb(new) ---> yarrdb(confirmed)

# This is the stage of step2. Convert
# It is recommended to run "copyDB.py" first.

# Conversion flow
	1. Replicate : python copyDB.py    : yarrdb8      ---> yarrdb8_copy
	2. Convert   : python convertDB.py : yarrdb8(old) ---> yarrdb8(new)
	3. Confirm   : python confirmDB.py : yarrdb8(new) ---> yarrdb8(confirmed)
 
# This is the stage of step2. Convert
# It is recommended to run "copyDB.py" first.
 
       Database information       
----------------------------------
 name: yarrdb
 version (before conversion): 0.5   # 0.8 if the version of your old db is db-v0.8
 version (after conversion):  1.0
----------------------------------
 
# Do you convert db scheme? (y/n) > y                 ### answer it (The conversion will be done automatically after answering.)

# Convert database scheme: yarrdb
        2019-04-21T17:41:43 [Start]
        2019-04-21T17:41:43 Module: <serial number>
        2019-04-21T17:43:07 Done.
        ...
        ... (running automatically)
        ...
        2019-04-21T18:10:16 [Finish]
        # Succeeded in conversion.

# Start time: 2019-04-21T17:40:26
# Finish time: 2019-04-21T18:10:26
# Total time: 0:30:00.551827 [s]

# The path to log file: ./log/logConvert_XXXX_XXXX.txt

# Exit ...
```

</div></details>

# 3. confirm : confirmDB.py

`confirmDB.py` can confirm the scheme of DB after conversion.

___It must be run after running `convertDB.py`.___

  * Confirmation list
    * component data             
      **Need your confirmation** <br>
      It checks whether there is a chip data registered as a child of multiple modules in this stage. <br>
      You select a module from the list to be registered as a parent. <br>
      Also it checks whether there is a module data with no children.

    * stage name             
      **Need your confirmation** <br>
      It checks whether the stage name not listed is registered in this stage. <br>
      You select a stage name from the list to be registered. <br>
      The stage name registered before will be recorded as a comment of test data.

    * environment key         
      **Need your confirmation** <br>
      It checks whether the environmental key not listed is registered in this stage. <br>
      You select a environmental key from the list to be registered. <br>
      The environmental key registered before will be recorded as a comment of test data.

    * test data               
      **Automatically done** <br>
      It checks whether there is any test data for which no relational component has been registered, and delete them in this stage.

    * file data               
      **Automatically done** <br>
      It checks whether there is any broken data (png/pdf/dat/json) registered and delete them in this stage.

    * check all data         
      **Automatically done** <br>
      Check whether all data has been converted and try the basic functions with data.

<details><summary> process flow (click) </summary><div>

```
$ python cofirmDB.py --config ../../conf.yml
# Conversion flow
        1. Replicate : python copyDB.py    : yarrdb      ---> yarrdb_copy
        2. Convert   : python convertDB.py : yarrdb(old) ---> yarrdb(new)
        3. Confirm   : python confirmDB.py : yarrdb(new) ---> yarrdb(confirmed)
                1. component data          ### need your confirmation
                2. stage name              ### need your confirmation
                3. environment key         ### need your confirmation
                4. test data               ### automatically done
                5. file data               ### automatically done
                6. check all data          ### automatically done

# This is the stage of step3. Confirm
# It must be run after step2. Convert

       Database information       
----------------------------------
 name: yarrdb8
 version (before conversion): 0.5   # 0.8 if the version of your old db is db-v0.8
 version (after conversion):  1.0
----------------------------------

# Do you confirm new db? (y/n) > y   ### answer it
# Confirm the module data ...

# The chip <chip serial number> has more than one parent module
# Select one from the list.
 
----- parent list -----
 0  : <module serial number 1> (children:  4  )
 1  : <module serial number 2> (children:  4  )
 2  : unknown ---> skip to select this module
 
# Enter module number >> 0   ### answer it
 
###### Confirmation before the convert ###### 
--------------------------------------------- 
 0  : <module serial number 1> (children:  4  ) ---> select
 1  : <module serial number 2> (children:  4  ) ---> delete
 
# Do you continue to convert for changing DB scheme? (y/n) > y   ### answer it
 
# Start the convert...
# Done.
 
# Finish

# Confirm the stage name ...

#########################################
###    <unregistered stage name>      ###
#########################################
   Module    :    from    -     to
-----------------------------------------
   <serial>  : 2019.02.26 - 2019.02.26       ### module serial number and registered period on the stage
-----------------------------------------

# This stage name is not written in ${HOME}/.yarr/database.json
# Then, it must be changed to the name in following list. (The stage name registered before is recorded as comment.)
# Select the stage from the list after checking data (ref ./log/logConfirm_XXXX_XXXX.txt)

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

# Enter stage number >> 2   ### answer it
###### Confirmation before the convert ######
---------------------------------------------
 before the convert  --->  after the convert
<unregistered stage> --->        Potted
---------------------------------------------

# Do you continue to convert their names for changing DB scheme? (y/n) > y  ### answer it

# Start the convert... 
# Complete the convert of the stage name.
# Finish

# Confirm the environmental key ...

#############################################################
###  <unregistered key>  :     registered description     ###
#############################################################

# This key is not written in ${HOME}/.yarr/database.json
# Then, it must be changed to the name in following list. (The key name registered before is recorded as comment.)
# Select the environmental key from the list after checking data (ref ./log/logConfirm_XXXX_XXXX.txt)

----- key list -----   
 0   : lv
 1   : hv
 2   : lv_current
 3   : hv_current
 4   : temperature
 5   : unknown ---> skip to convert this stage name

# Enter key number >> 4   ### answer it

###### Confirmation before the convert ######
---------------------------------------------
 before the convert  --->  after the convert
 <unregistered key>  --->     temperature
---------------------------------------------

# Do you continue to convert their key names for changing DB scheme? (y/n) > y   ### answer it

# Start the convert... 

# Complete the convert of the environmental key name.

# Finish

# Checking test data ...

# Finish

# Checking broken data ...

# Finish

# Checking fs.files ...

# Finish

# Checking every collection ...

# Confirmed no problems with the conversion of DB scheme.
# The replica of DB can be deleted by python copyDB.py.

# Finish

# Start time: 2019-04-21T18:39:26
# Finish time: 2019-04-21T18:41:29
# Total time: 0:02:03.551827 [s]

# The path to log file: ./log/logConfirm_XXXX_XXXX.txt

# Exit ...
```

> If the conversion is successful <br>
>   `# Confirmed no problems with the conversion of DB scheme.` <br>
> <br>
> If the conversion is failure <br>
>   `# Confirmed some problems with the conversion of DB scheme.` <br>
>   Check log file for errors.

</div></details>

# 4. FAQ

  ## retry the conversion

  If there were some problems in the conversion, you can restore DB from replica one and retry the conversion. <br>
  Select the function "1" in copyDB.py for restoring DB.

  <details><summary> process flow (click) </summary><div>

  ```
  $ python copyDB.py --config ../../conf.yml
  # Conversion flow
          1. Replicate : python copyDB.py    : yarrdb      ---> yarrdb_copy
          2. Convert   : python convertDB.py : yarrdb(old) ---> yarrdb(new)
          3. Confirm   : python confirmDB.py : yarrdb(new) ---> yarrdb(confirmed)

  # This is the stage of step1. Replicate

  --- function list ---  
   0. replicate: yarrdb      ---> yarrdb_copy (overwritten)
   1. restore:   yarrdb_copy ---> yarrdb      (overwritten)
   2. remove:    yarrdb_copy ---> drop
   3. exit
 
  # Enter function number >> 1                                 ### answer it

  # yarrdb_copy is found. 

  # Do you make it back to the original DB: yarrdb_copy ---> yarrdb? (y/n) > y    ### answer it
 
  # Restoring ... 
          2019-04-21T20:48:39 [Start]
          2019-04-21T20:48:42 [Finish]
  # Succeeded in Restoring.
 
  # Exit ...
  ```

  </div></details>
