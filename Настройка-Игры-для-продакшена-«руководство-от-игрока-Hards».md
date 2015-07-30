> И так настройка WSGI на апаче (для продакшена)

> Установка (Apache+WSGI)

    sudo aptitude install apache2 libapache2-mod-wsgi

    После прописываем a2enmod headers


> Настройка Конфига (Апача)

    <VirtualHost *:80>    
        # Описание сервера    
        ServerAdmin ваща почта администратора #admin@domen.com    
        ServerName название вашего домена # domen.com    
        # Логи    
        ErrorLog    /home/apache/error_log - Не забываем создать папку где будут логи (Апача)    
        CustomLog   /home/apache/access_log common - Не забываем создать папку где будут логи (Апача)    

    Alias /robots.txt /home/hard/the-tale/the_tale/static/robots.txt - Алиасы (Пути заменить на свои)    
    Alias /favicon.ico /home/hard/the-tale/the_tale/static/favicon.ico - Алиасы (Пути заменить на свои)    

    Alias /static/205/ /home/hard/the-tale/the_tale/static/ - Алиасы (Пути заменить на свои)    
    Alias /dcont/ /home/hard/the-tale/the_tale/dcont/ - Алиасы (Пути заменить на свои)    

    Header set Access-Control-Allow-Origin "*"    

    <Directory /home/hard/the-tale/the_tale/static/>    
         Allow from All    
        Order allow,deny    
    </Directory>    

    <Directory /home/hard/the-tale/the_tale/dcont/>    
    Allow from All    
      Order allow,deny    
    </Directory>    


    WSGIDaemonProcess hard python-path=/home/hard/the-tale:/home/hard/the-tale/env/lib/python2.7/site-packages processes=8 threads=1 - Также Не забываем указать путь до библиотек    
    WSGIProcessGroup hard - Тут заменяем на свое значение (лучше всего имя пользователя)    
    WSGIScriptAlias / /home/hard/the-tale/the_tale/wsgi.py - Не забываем Указать пути до нашего WSGI обработчика    

    <Directory /home/hard/the-tale/the_tale/> - Опять указываем свои пути    
    <Files wsgi.py>    
    Order deny,allow    
    Require all granted    
    </Files>    
    </Directory>    

    </VirtualHost>    


**Так же надо учесть что стоить установить CHMOD На папки и файлы для теста пойдет CHMOD -R 777 * (Хорошо было бы узнать какие лучше ставить права для папок и файлов)**

> в корне нашей игры /the-tale/the_tale создаем файл wsgi.py

В нем мы пишем

    # coding: utf-8    

    import os    
    import sys    
    import site    

    site.addsitedir('/home/Юзер/the-tale/env/lib/python2.7/site-packages')    
    sys.path.append('/home/Юзер/the-tale/')    
    os.environ['DJANGO_SETTINGS_MODULE'] = 'the_tale.settings'    

    import django.core.handlers.wsgi    

    from django.core import wsgi    

    application = wsgi.get_wsgi_application()    

    **virtualenv я устанавливал в папку the-tale по этому путь /home/Юзер/the-tale/env/lib/python2.7/site-packages вы должны указать свой**    


**Как все сделали и прописали делаем рестарт sudo /etc/init.d/apache2 restart**



> Далее настройка settings_local

    SITE_URL = 'localhost:8000' - Тут меняем на название вашего домена без Порта!!!!!! **Это очень важно**    

> После чего заходим в settings.py и меняем все что связанно с Tendeillom + 

> Подробная настройка settings.py

	ALLOWED_HOSTS = ['domen.com',    
	'.domen.com',      
	'www.domen.com']  Тут мы прописываем свой домен    

> Будут вопросы пишите!
> Возможно что-то забыл

> Если по каким-то причинам вы не смогли что-то сделать сами могу помочь удаленно (skype: mshard1) или ЛС

> В планах настроить отправку почты через Exim или Postfix так как почти на всех VDS (ISPmanager) хостингах (PostFix) не доступен по этому я щас занимаюсь тем чтоб настроить отправку почты через Exim
