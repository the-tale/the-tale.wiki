1. создать виртуальное окружение
```
virtualenv /home/the-tale/env
```

1. [[конфигурация apache|deploy-apache]]

1. [[~/conf/503.html|503.html]]

1. [[конфигурация newrelic|https://newrelic.com/docs/python/python-agent-installation]]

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
```
