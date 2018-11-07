## Install python-pip and modules

```
sudo yum install python python-pip
sudo pip install flask-pymongo pdf2image
```

## Install apache2 and WSGI

`sudo yum install httpd mod_wsgi`

## Deploy web source on /var/www

```
cd /var/www
sudo mkdir web-app-db-yarr
sudo git clone https://gitlab.cern.ch/akubota/web-app-db-yarr.git
sudo chown -R $USER web-app-db-yarr
sudo chgrp -R $USER web-app-db-yarr
```


## Configure apache2 and wsgi

Create and edit apache config file /etc/httpd/conf.d/web-app-db-yarr.conf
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

Then, create and edit /var/www/web-app-db-yarr/.wsgi
```
# coding: utf-8
import sys
sys.path.insert(0, '/var/www/web-app-db-yarr')

from app import app as application
```

## Allow httpd make network request
This allows apache connect to mongo server

`sudo /usr/sbin/setsebool -P httpd_can_network_connect 1`

## Restart apache service

sudo systemctl restart httpd