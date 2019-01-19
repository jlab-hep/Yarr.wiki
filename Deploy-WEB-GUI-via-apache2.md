The viewer can be accessed via apache. 
> ref) starting [viewer application](https://github.com/jlab-hep/Yarr/wiki/Web-interface)

## 1) Install apache2 
```
$ sudo yum install httpd
```

## 2) Deploy web source on /var/www
```
$ cd /var/www
$ git clone https://gitlab.cern.ch/akubota/web-app-db-yarr.git
$ chown -R $USER web-app-db-yarr
$ chgrp -R $USER web-app-db-yarr
```

## 3) Configure apache2

Copy apache config file `/etc/httpd/conf.d/web-app-db-yarr.conf` from `./web-app-db-yarr/scripts/apache/config.conf`
```
$ cd web-app-db-yarr
$ sudo cp scripts/apache/config.conf /etc/httpd/conf.d/web-app-db-yarr.conf
```

If you want to limit where to access the viewer, remove comment out and add `Allow from XXX`.

For example, in case you allow access from `ac.jp`, you change the config file as below:
```
<Proxy *>
    Order deny,allow
    Deny from all
    Allow from ac.jp
#    Allow from all
</Proxy>
<Location /yarrdb/>
    Order deny,allow
    Deny from all
    Allow from ac.jp
#    Allow from all
</Location>
<VirtualHost *:80>
  ProxyPreserveHost On
  ProxyRequests Off
  ProxyPass /yarrdb/ http://localhost:5000/yarrdb/
  ProxyPassReverse /yarrdb/ http://localhost:5000/yarrdb/
</VirtualHost>
```

## 4) Allow httpd make network request
This allows apache connect to mongo server
```
$ sudo /usr/sbin/setsebool -P httpd_can_network_connect 1
```

## 5) Restart apache service
```
$ sudo apachectl start
$ sudo systemctl start httpd
```

## 6) Open 80 port if need
```
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
```

# Incase of using python3

## Install apache2 devel
```
sudo yum install httpd httpd-devel
```

## Install python3, pip3 and modules (include wsgi)
```
sudo yum install epel-release
sudo yum install python36 python36-devel python36-setuptools
sudo easy_install-3.6 pip
sudo /usr/local/bin/pip3 install flask-pymongo pdf2image mod_wsgi
```
