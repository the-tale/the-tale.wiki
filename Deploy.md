1. Сгенерировать статические файлы и добавить в репозиторий
```
./manage.py portal_prepair_release
```

2. обновить пакеты:
```
pip install git+git@github.com:Tiendil/django-next.git#egg=DjangoNext -r https://raw.github.com/Tiendil/django-next/master/requirements.txt

pip install git+git@github.com:Tiendil/pynames.git#egg=Pynames

pip install git@github.com:Tiendil/the-tale.git#egg=TheTale



```