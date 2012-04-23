## Подготовка кода

1. Сгенерировать статические файлы и добавить в репозиторий
```
./manage.py portal_prepair_release
```

## Подготовка среды

1. создать пользователя для портала
```
useradd the-tale -d /home/the-tale -m
passwd the-tale
usermod -s /bin/bash the-tale
```

1. структура каталогов (создавать на надо)
```
/home/the-tale/
               env/
               project/
               dcont/
               conf/
               logs/
               static/
```

1. создать каталоги
```
mkdir /home/the-tale/dcont
mkdir /home/the-tale/conf
mkdir /home/the-tale/logs
mkdir /home/the-tale/static

chmod -R 777 /home/the-tale/dcont/
```

1. Установить необходимые пакеты
```
aptitude update
aptitude upgrade
aptitude install apache2 postgresql rabbitmq-server python-pip git emacs postgresql-server-dev-all gcc python-dev libapache2-mod-wsgi postfix psmisc
pip install virtualenv
```

1. создать виртуальное окружение
```
virtualenv /home/the-tale/env
```

1. Конфигурация postfix (при установке указать сервером the-tale.org)
```
# /etc/postfix/main.cf
myorigin = $mydomain
#relayhost = $mydomain
inet_interfaces = loopback-only
local_transport = error:local delivery is disabled
```

1. [[конфигурация apache|deploy-apache]]

1. [[~/conf/503.html|503.html]]

1. [[конфигурация newrelic|https://newrelic.com/docs/python/python-agent-installation]]

1. ./conf/wsgi.py
```python
# coding: utf-8

import os
import sys
import site

site.addsitedir('/home/the-tale/env/lib/python2.7/site-packages')

import django.core.handlers.wsgi

# Avoid ``[Errno 13] Permission denied: '/var/www/.python-eggs'`` messages
#os.environ['PYTHON_EGG_CACHE'] = '/www/lostquery.com/mod_wsgi/egg-cache'

sys.path.append('/home/the-tale/project')
os.environ['DJANGO_SETTINGS_MODULE'] = 'settings'

import newrelic.agent

newrelic.agent.initialize('/home/the-tale/conf/newrelic.ini')

application = django.core.handlers.wsgi.WSGIHandler()

application = newrelic.agent.wsgi_application()(application)
```

1. ./conf/settings_local.py
```python
# coding: utf-8

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'the-tale',
        'USER': 'the-tale',
        'PASSWORD': 'the-tale',
        'HOST': 'localhost',
        'PORT': '',
    }
}

DCONT_DIR = "/home/the-tale/dcont/"

SERVER_EMAIL = 'game@the-tale.org'
ADMINS = (('Tiendil', 'a.eletsky@gmail.com'), )
EMAIL_HOST = 'localhost'

NEWS_FORUM_CATEGORY_SLUG = 'news'
```

1. перезапустить apache
```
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

sudo -u postgres createuser -D -A -P the-tale
sudo -u postgres createdb -O the-tale the-tale
```

1. Конфигурация RabbitMQ
```
rabbitmqctl add_user the-tale "the-tale"
rabbitmqctl add_vhost "/the-tale"
rabbitmqctl  set_permissions -p "/the-tale" "the-tale" ".*" ".*" ".*" 
```
Автоматический запуск, если не настроен.

1. Сгенерировать ssh ключ и добавить в список разрешённых на github

1. Обновить питоновские пакеты и устнаовить код проекта:
```
. ./env/bin/activate
pip install kombu psycopg2 south postmarkup markdown pymorphy xlrd mock

pip install --upgrade "git+git://github.com/Tiendil/dext.git#egg=Dext" -r https://raw.github.com/Tiendil/dext/master/requirements.txt

pip install --upgrade git+git://github.com/Tiendil/pynames.git#egg=Pynames

pip install --upgrade git+ssh://git@github.com/Tiendil/the-tale.git#egg=TheTale
```

1. создать символическую ссылку на код проекта
```
ln -s ~/env/lib/python2.7/site-packages/the_tale /home/the-tale/project
```

1. создать символическую ссылку в /home/the-tale/project/ на /home/the-tale/conf/settings_local.py
```
ln -s /home/the-tale/conf/settings_local.py  /home/the-tale/project/settings_local.py
```

1. создать символическую ссылку в /home/the-tale/project/static/ на ~/env/lib/python2.7/site-packages/django/contrib/admin/media
```
ln -s ~/env/lib/python2.7/site-packages/django/contrib/admin/media /home/the-tale/project/static/admin
```

1. перейти в каталог проекта
```
cd ~/project
```

1. Разрешить исполнение manage.py
```
chmod +x ./manage.py
```

1. Синхронизировать базу
```
./manage.py syncdb
./manage.py migrate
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