## Login Local DB system

You need to login Local DB system before the readout test to upload test data associated with the user information. <br>
`YARR/src/dbLogin.sh` can register the user data and create the user config file, and upload test data associated with the user information by loading the user config file. <br>
It also can register the cite data (where you are testing) and create the cite config file, and upload test data associated with the cite information by loading the cite config file.

usage)
```
cd YARR/src
source dbLogin.sh [user account name]
```

### Login Database system / Create user config / Register user data

`dbLogin.sh` set the environment variable `DBUSER` (`DBUSER` is set to be [user account name]), so you need to login Local DB once when you log in this machine. <br>
If there is not your user data in Local DB,
`dbLogin.sh` can register your user data and create the user config file `${HOME}/.yarr/${DBUSER}_user.json`. <br>

<details><summary>flow in the first registration) (click)</summary><div>

![dbLogin flow user 1](https://github.com/jlab-hep/localDB-tools/blob/devel/docs/images/dbLogin_1.png)

</div></details>

<details><summary>flow from the second time) (click)</summary><div>

![dbLogin flow user 2](https://github.com/jlab-hep/localDB-tools/blob/devel/docs/images/dbLogin_2.png)

</div></details>

### Create cite config and Register cite data

If there is not this cite data in Local DB,
`dbLogin.sh` can register the cite data and create the cite config file `${HOME}/.yarr/address`. <br>

<details><summary>flow) (click)</summary><div>

![dbLogin flow cite](https://github.com/jlab-hep/localDB-tools/blob/devel/docs/images/dbLogin_3.png)

</div></details>