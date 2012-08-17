## Разворачивание девелоперской версии

1. ставим убунту
1. запускаем консоль
1. создать каталоги 
```
mkdir /home/<имя пользователя>/logs
mkdir /home/<имя пользователя>/repos
```
в каталоге repos будем хранить все репозитории
1. Установить необходимые пакеты
```
aptitude update
aptitude upgrade
sudo aptitude install postgresql rabbitmq-server python-pip git emacs postgresql-server-dev-all gcc python-dev psmisc npm
sudo pip install virtualenv
npm install less
```
1. делаем доступной прогу для генерации css
```
sudo ln -s ~/.npm/less/1.3.0/package/bin/lessc  /usr/bin/
```
1. создать виртуальное окружение
```
virtualenv /home/<имя пользователя>/env
```
1. Конфигурация postgres. Пароль для postgres любой, для базы "the-tale"
```
sudo -u postgres createuser -D -A -R -S "the-tale"
sudo -u postgres psql --command="ALTER USER \"the-tale\" WITH PASSWORD 'the-tale';"
sudo -u postgres createdb -O  the-tale the-tale
```
в файле /etc/postgresql/9.1/main/pg_hba.conf
делаем замену
```
local   all             all                                     peer
```
на
```
local   all             all                                     md5
```
1. Конфигурация RabbitMQ
```
sudo rabbitmqctl add_user the-tale "the-tale"
sudo rabbitmqctl add_vhost "/the-tale"
sudo rabbitmqctl  set_permissions -p "/the-tale" "the-tale" ".*" ".*" ".*" 
```
1. включаем виртуально окружение
```
. ./env/bin/activate
```
1. устанавливаем нужные приложения (позже придётся повторять эти шаги):
```
pip install --upgrade "git+git://github.com/Tiendil/dext.git#egg=Dext"
pip install -r https://raw.github.com/Tiendil/dext/master/requirements.txt

pip install --upgrade git+git://github.com/Tiendil/pynames.git#egg=Pynames
pip install --upgrade git+git://github.com/Tiendil/textgen.git#egg=Textgen

pip install kombu psycopg2 south postmarkup markdown pymorphy xlrd mock
```
1. переходим в каталог с репозиториями
```
cd repos
```
1. получаем исходники
```
git clone https://github.com/Tiendil/the-tale.git
```
1. сообщаем питону где лежат исходники (добавить в конец файла /home/<имя пользователя>/.bashrc а так же выполнить из консоли):
```
PYTHONPATH="${PYTHONPATH}:/home/<имя пользователя>/repos/the-tale/"
export PYTHONPATH
```
1. создать собственную копию локальных настроек (для индивидуальной конфигурации игры)
```
cp ./the-tale/the_tale/settings_local_example.py ./the-tale/the_tale/settings_local.py
```
1. переходим в каталог проекта
```
cd ./the-tale/the_tale
```
1. Синхронизировать базу (при этом просят создать админа - создаём)
```
./manage.py syncdb
./manage.py migrate
```
1. генерация карты
```
./manage.py map_create_test_map
./manage.py places_sync
```

## Обновление
1. включаем виртуально окружение и переходим в каталог с проектом
```
. ./env/bin/activate
cd ./repos/the-tale
```
1. обвноляем нужные приложения:
```
pip install --upgrade "git+git://github.com/Tiendil/dext.git#egg=Dext"
pip install -r https://raw.github.com/Tiendil/dext/master/requirements.txt

pip install --upgrade git+git://github.com/Tiendil/pynames.git#egg=Pynames
pip install --upgrade git+git://github.com/Tiendil/textgen.git#egg=Textgen
```
1. получаем исходники (получаем новые исходники, это можно делать с помощью любого клиента git, рекомендую http://www.syntevo.com/smartgit/index.html , доки по гиту: http://git-scm.com/book/)
```
git pull https://github.com/Tiendil/the-tale.git
```
1. актуализируем состояние базы данных
```
cd ./the_tale
./manage.py migrate
```