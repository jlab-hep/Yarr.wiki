(e.x.)
```shell-session
$ source dbLogin.sh Arisa
User Config file is not exist: /home/kubota/.yarr/Arisa_user.json
 
Enter your name (<first name> <last name>) or 'exit' ... 
> Arisa Kubota
 
Enter your institution (ABC Laboratory) or 'exit' ... 
> Tokyo Institute of Technology
 
You can set the identification key (e.x. nickname, SW version you use ...)
Do you want to set the identification key? [y/n]
    y => continue to set the identification key
    n => set the identification key 'default'
> n
 
Logged in User Information
  Account: Arisa
  Name: Arisa_Kubota
  Institution: Tokyo_Institute_of_Technology
  Identity: default
 
Are you sure that's correct? [y/n]
> y
 
DBHandler: Login user: 
	account: Arisa

DBHandler: Register user's information: 
	user name : Arisa_Kubota
	institution : Tokyo_Institute_of_Technology
	user identity : default

Create User Config file: /home/kubota/.yarr/Arisa_user.json
 
DBHandler: Register this MAC address XX:XX:XX:XX:XX:XX ... 
	Input institution's name > Tokyo Institute of Technology
	Input machine's name > lazulite

DBHandler: Register site 
	Address: XX:XX:XX:XX:XX:XX
	Institution: Tokyo_Institute_of_Technology
	Name: lazulite
```

<details><summary>(second login) (click)</summary><div>

```
User Config file is exist: /home/kubota/.yarr/Arisa_user.json
 
Logged in User Information
  Account: Arisa
  Name: Arisa_Kubota
  Institution: Tokyo_Institute_of_Technology
  Identity: default
 
Are you sure that's correct? [y/n]
> y
 
DBHandler: Login user: 
	account: Arisa

DBHandler: Register user's information: 
	user name : Arisa_Kubota
	institution : Tokyo_Institute_of_Technology
	user identity : default

DBHandler: Already exist, exit.
Create User Config file: /home/kubota/.yarr/Arisa_user.json
```

---
</div></details>