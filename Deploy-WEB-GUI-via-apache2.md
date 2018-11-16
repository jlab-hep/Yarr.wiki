Tested this web app on CentOS 7. The app is powered by python2.7, to use with python3, view below.
## Install python-pip and modules

```
sudo yum install epel-release
sudo yum install python python-pip poppler-utils
sudo pip install flask-pymongo pdf2image
```

## Install apache2 and WSGI

`sudo yum install httpd mod_wsgi`

## Deploy web source on /var/www

```
cd /var/www
sudo git clone https://gitlab.cern.ch/akubota/web-app-db-yarr.git
sudo chown -R $USER web-app-db-yarr
sudo chgrp -R $USER web-app-db-yarr
```


## Configure apache2 and wsgi

Create and edit apache config file `/etc/httpd/conf.d/web-app-db-yarr.conf`
```
<VirtualHost *:80>
    WSGIDaemonProcess app user=apache group=apache threads=5
    WSGIScriptAlias / /var/www/web-app-db-yarr/.wsgi

    <Directory /var/www/web-app-db-yarr>
        WSGIProcessGroup app
        WSGIApplicationGroup %{GLOBAL}
        WSGIScriptReloading On
        Order deny,allow
        Allow from all
    </Directory>
</VirtualHost>
```

Then, create and edit WSGI adapter `/var/www/web-app-db-yarr/.wsgi`
```
#!/bin/python
# coding: utf-8
import sys
sys.path.insert(0, '/var/www/web-app-db-yarr')

from app import app as application
```

## Allow httpd make network request
This allows apache connect to mongo server

`sudo /usr/sbin/setsebool -P httpd_can_network_connect 1`

## Restart apache service

`sudo systemctl restart httpd`


## Open 80 port if need
```
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
```



# Incase of using python3
## Remove python2 mod_wsgi
`sudo yum remove mod_wsgi`

## Install apache2 devel

`sudo yum install httpd httpd-devel`


## Install python3, pip3 and modules (include wsgi)

```
sudo yum install epel-release
sudo yum install python36 python36-devel python36-setuptools
sudo easy_install-3.6 pip
sudo /usr/local/bin/pip3 install flask-pymongo pdf2image mod_wsgi
```

## Additional config setting
add a line on `/etc/httpd/conf.d/web-app-db-yarr.conf`, to tell apache to use python3 wsgi_module.

```
LoadModule wsgi_module /usr/local/lib64/python3.6/site-packages/mod_wsgi/server/mod_wsgi-py36.cpython-36m-x86_64-linux-gnu.so
```