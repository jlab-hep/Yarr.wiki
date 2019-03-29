This page describes how to upload data into database after scan in YARR.

## 1) Ready

### Login DB system
Login DB system before the scan (You can do it once when you start the machine.)
```
cd Yarr/src
source db_login.sh <account_name>
User Config file is not exist: /home/kubota/.yarr/ttt_user.json
 
Enter your name (<first name>_<last name>) or 'exit' ... 
<FirstName>_<LastName>     # ex. John_Doe

Enter your institution (ABC_Laboratory) or 'exit' ... 
<ABC_Laboratory>

Do you want to set identification key? [y/n]
n     # you can answer 'n' if you use the other YARR SW in the same machine

Logged in User Information
  Account: <account_name>
  Name: <FirstName>_<LastName>
  Institution: <ABC_Laboratory>
  Identity: default
 
Are you sure that's correct? [y/n]
y     # you can login DB system as your account and register your information into local DB

Create User Config file: <account_name>_user.json                
```

### Add environment info
Change `Yarr/src/configs/testRunInfo.json` as test environment.
It looks like below :
```
{
   "assembly": {
        "stage": "encapsulation",              # assembly stage of this module
   },
   "environments": [
        {
           "key": "lv",                        # key word of the environment item
           "value": "1.8",                     # value
           "description": "Low voltage [V]"    # description + unit
        },
        {
           "key": "lv_current",
           "value": "1.0",
           "description": "Low voltage current [A]"
        }
   ]
}
```

## 2) Do scan
  * [For FE-I4B](https://github.com/jlab-hep/Yarr/wiki/fei4b-quad)
  * [For RD53A](https://github.com/jlabhep/Yarr/wiki/rd53a)