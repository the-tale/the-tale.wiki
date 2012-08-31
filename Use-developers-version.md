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
sudo aptitude update
sudo aptitude upgrade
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
перезапускаем демона:
```
sudo service postgresql restart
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
1. сообщаем питону где лежат исходники: добавить в конец файла /home/<имя пользователя>/.bashrc 
```
PYTHONPATH="${PYTHONPATH}:/home/<имя пользователя>/repos/the-tale/"
export PYTHONPATH
```
1. что бы пути питона наверняка подтянулись ребутнуть машину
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
1. запускаем игру (см. раздел "Работа с игрой")

1. регистрируем первого пользователя, в интерфейсе администратора http://<адрес>/admin/auth/user/ делаем его суперпользователем а созданного ранее удаляем (он не полноценен):
```
1. развернули игру и всё запустили
2. клик по ссылке создать героя
3. логаут
4. логин в админку под админом
5. в админке в разделе "пользователи" найти нового пользователя (их там два будет, админ и новый) и сделать его админом (поставить флажок в графе "суперпользователь"), установить ему почту (для логина на сайт) и имя
6 там же установить ему пароль
7. выйти из админки
8. войти на сайт под новым пользователем
9. зайти в админку
10. в разделе "пользователи" удалить старого админа (т.к. он не полноценен)
11. войти под новым пользователем в админку
12. в разедел "accounts" найти аккаунт текущего пользователя (он там один) и убрать флажок is_fast
```

1. выполнить
```
 ./manage.py portal_postupdate_operations
```

## Обновление
1. останавливаем работу игры (см. далее)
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

## работа с игрой

включаем виртуально окружение и переходим в каталог с проектом
```
. ./env/bin/activate
cd ./repos/the-tale/the_tale
```

запуск основного сервера:
```
./manage.py runserver 0.0.0.0:8000
```
при этом сайт будет доступен по адресу <ваш ip>:8000

запуск игровой логики (работает в фоновом режиме):
```
./manage.py game_workers -c start
```
остановка - stop или force_stop (если что-то сломалось)

запуск остальной логики (регистрация и прочее) (работает в фоновом режиме)
```
./manage.py portal_workers -c start
```

логи пишутся в каталог /home/<имя пользователя>/logs , просматривать их можно с помощью команды (показывает конец логов и обновляет информацию по мере поступления)
```
tail -f ~/logs/game_logic.log
```

по-умолчанию не запускается автоматическое произведенеи ходов, их надо делать вручную. Для этого достаточно зайти на страницу игры игроком имеющим права администратора - справа будет список команда. вида сделать 1 ход, сделать 1000 ходов.

Если сделали изменение (перед каждой фиксацией изменений) надо запускать тесты:
```
./manage.py portal_run_tests 
```
Если какой-нибудь тест не прошёл - исправляем. Изменения сломавшие проект фиксировать запрещается!