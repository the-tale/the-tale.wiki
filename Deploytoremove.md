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

1. Сгенерировать ssh ключ и добавить в список разрешённых на github

1. генерация карты
```
./manage.py map_create_test_map
./manage.py places_sync
```