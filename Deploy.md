1. Сгенерировать статические файлы и добавить в репозиторий
```
./manage.py portal_prepair_release
```

2. обновить пакеты:
```
pip install kombu

pip install --upgrade git+git@github.com:Tiendil/django-next.git#egg=DjangoNext -r https://raw.github.com/Tiendil/django-next/master/requirements.txt

pip install --upgrade git+git@github.com:Tiendil/pynames.git#egg=Pynames

pip install --upgrade git+ssh://git@github.com/Tiendil/the-tale.git#egg=TheTale
```

3. Переопределить настройки

```
DCONT_DIR
```