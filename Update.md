1. от рута 
```
service apache2 stop
```

1. от юзера

```
cd ~/project 
./scripts/workers.sh stop

. ~/env/bin/activate

pip install --upgrade "git+git://github.com/Tiendil/dext.git#egg=Dext" -r https://raw.github.com/Tiendil/dext/master/requirements.txt

pip install --upgrade git+git://github.com/Tiendil/pynames.git#egg=Pynames

pip install --upgrade git+ssh://git@github.com/Tiendil/the-tale.git#egg=TheTale

ln -s ~/env/lib/python2.7/site-packages/the_tale /home/the-tale/project
ln -s /home/the-tale/conf/settings_local.py  /home/the-tale/project/settings_local.py
ln -s ~/env/lib/python2.7/site-packages/django/contrib/admin/media /home/the-tale/project/static/admin

cd ~/project
chmod +x ./manage.py

./manage.py syncdb
./manage.py migrate

./scripts/workers.sh start
```

1. от рута 
```
service apache2 start
```