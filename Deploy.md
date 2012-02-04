## Подготовка кода

1. Сгенерировать статические файлы и добавить в репозиторий
```
./manage.py portal_prepair_release
```

## Подготовка среды

1. создать пользователя для портала
```
useradd the_tale -d /hone/the_tale -m
passwd the_tale
usermod -s /bin/bash the_tale
```

1. структура каталогов (создавать на надо)
```
/home/the_tale/
               env/
               source/
               dcont/
               conf/
               logs/
```

1. создать каталог dcont
```
chmod -R 777 ./dcont/
```

1. Установить необходимые пакеты
```
aptitude install apache2 postgresql rabbitmq-server python-pip git emacs postgresql-server-dev-all gcc python-dev libapache2-mod-wsgi postfix
pip install virtualenv psycopg2 south postmarkup markdown
```

1. создать виртуальное окружение
```
virtualenv /home/the_tale/env
```

1. Конфигурация postfix (при установке указать сервером the-tale.org)
```
# /etc/postfix/main.cf
myorigin = $mydomain
#relayhost = $mydomain
inet_interfaces = loopback-only
local_transport = error:local delivery is disabled
```

1. Конфигурация apache: /etc/apache2/httpd.conf
```
<IfModule mpm_prefork_module>
    StartServers          5
    MinSpareServers       5
    MaxSpareServers       5
    MaxClients            5
    MaxRequestsPerChild   0
</IfModule>
```

1. Конфигурация apache: /etc/apache2/sites-available/the-tale.org
```
NameVirtualHost the-tale.org:80

<virtualhost the-tale.org:80>
  ServerName the-tale.org
  ServerAdmin a.eletsky@gmail.com

  DocumentRoot /home/the_tale/
  Alias /static/ /home/the_tale/source/the_tale/static/
  Alias /dcont/ /home/the_tale/dcont/
  
  ErrorLog /home/the_tale/logs/apache_errors.log
  CustomLog /home/the_tale/logs/apache_access.log combined

  <directory />
    Options FollowSymLinks
    AllowOverride None
  </directory>

  <directory /home/the_tale/source/the_tale/static>
    Order allow,deny
    allow from all
  </directory>

  <directory /home/the_tale/dcont>
    Order allow,deny
    allow from all
  </directory>

  # WSGIDaemonProcess the_tale.org display-name=lostquery user=www-data processes=2 threads=15
  WSGIScriptAlias / /home/the_tale/conf/wsgi.py
 
  <Directory /home/the_tale/conf/>
    <Files wsgi.py>
      Order deny,allow
      Allow from all
    </Files>
  </Directory>

</virtualhost> 
```

1. в /etc/apache2/sites-enabled/ сделать ссылку на /etc/apache2/sites-available/the-tale.org

1. ./conf/wsgi.py
```python
# coding: utf-8

import os
import sys
import site

#sys.stdout = sys.stderr

# Add the virtual Python environment site-packages directory to the path

site.addsitedir('/home/the_tale/env/lib/python2.7/site-packages')

import django.core.handlers.wsgi

# Avoid ``[Errno 13] Permission denied: '/var/www/.python-eggs'`` messages
#os.environ['PYTHON_EGG_CACHE'] = '/www/lostquery.com/mod_wsgi/egg-cache'

#If your project is not on your PYTHONPATH by default you can add the following
sys.path.append('/home/the_tale/source/the_tale')
os.environ['DJANGO_SETTINGS_MODULE'] = 'settings'

application = django.core.handlers.wsgi.WSGIHandler()
```

1. ./conf/settings_local.py
```python
# coding: utf-8

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'the_tale',
        'USER': 'the_tale',
        'PASSWORD': 'the_tale',
        'HOST': 'localhost',
        'PORT': '',
    }
}

DCONT_DIR = "/home/the_tale/dcont/"

SERVER_EMAIL = 'game@the-tale.org'
ADMINS = (('Tiendil', 'a.eletsky@gmail.com'), )
EMAIL_HOST = 'localhost'
```

1. перезапустить apache
```
a2ensite lostquery
service apache2 reload
```
в /etc/hostname прописать хост the-tale.org
выполнить 
```
hostname the-tale.org
```

1. Конфигурация postgres
```
sudo -u postgres psql postgres
\password postgres
Ctrl^D

sudo -u postgres createuser -D -A -P the_tale
sudo -u postgres createdb -O the_tale the_tale
```

1. Конфигурация RabbitMQ
```
rabbitmqctl add_user the_tale "the_tale"
rabbitmqctl add_vhost "/the_tale"
rabbitmqctl  set_permissions -p "/the_tale" the_tale ".*" ".*" ".*" 
```
Автоматический запуск, если не настроен.

1. Сгенерировать ssh ключ и добавить в список разрешённых на github

1. Обновить питоновские пакеты:
```
. ./env/bin/activate
pip install kombu

pip install --upgrade "git+git://github.com/Tiendil/django-next.git#egg=DjangoNext" -r https://raw.github.com/Tiendil/django-next/master/requirements.txt

pip install --upgrade git+git://github.com/Tiendil/pynames.git#egg=Pynames
```

1. обновить код проекта
```
rm -rf ~/source
git clone git@github.com:Tiendil/the-tale.git ~/source
```

1. Синхронизировать базу
```
cd ~/source/the_tale
./manage.py syncdb
./manage.py migrate
```

1. создать ~/conf/settings_local.py 
```
# coding: utf-8

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'the_tale',
        'USER': 'the_tale',
        'PASSWORD': 'the_tale',
        'HOST': '',
        'PORT': '',
    }
}

DCONT_DIR = "/home/the_tale/dcont/"
```

1. создать символическую ссылку в /home/the_tale/source/the_tale/ на /home/the_tale/conf/settings_local.py
```
cd ~/source/the_tale
ln -s ../../conf/settings_local.py
```

1. создать символическую ссылку в /home/the_tale/source/the_tale/static/ на ~/env/lib/python2.7/site-packages/django/contrib/admin/media
```
cd ~/source/the_tale/static/
ln -s ~/env/lib/python2.7/site-packages/django/contrib/admin/media ./admin
```

1. генерация карты
```
./manage.py map_create_test_map
./manage.py places_sync
```

1. запустить рабочих
```
./scripts/workers.sh start
```