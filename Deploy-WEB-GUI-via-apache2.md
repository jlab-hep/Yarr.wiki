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
sudo chown -R apache web-app-db-yarr
sudo chgrp -R apache  web-app-db-yarr
```

## Add user to www-data
`sudo usermod -a -G apache $USER`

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

Create and edit /var/www/web-app-db-yarr/.wsgi
```
# coding: utf-8
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello, Flask!"

if __name__ == "__main__":
    app.run()
```

sudo systemctl restart httpd