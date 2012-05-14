[[конфигурация newrelic|https://newrelic.com/docs/python/python-agent-installation]]

в /etc/hostname прописать хост the-tale.org
выполнить 
```
hostname the-tale.org
```

генерация карты
```
./manage.py map_create_test_map
./manage.py places_sync
```