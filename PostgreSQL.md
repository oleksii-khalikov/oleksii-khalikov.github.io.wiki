`sudo apt-get install postgresql`

Файлы настроек PostgreSQL хранятся в каталоге **/etc/postgresql/(version)/main**. Для настройки аутентификации **ident** добавьте записи в файл /etc/postgresql/(version)/main/pg_ident.conf. В файле содержатся подробные комментарии чтобы направлять вас.

Чтобы разрешить соединения по TCP/IP, отредактируйте файл /etc/postgresql/(version)/main/postgresql.conf. Найдите строку

`#listen_addresses = 'localhost'`

и замените ее на:

`listen_addresses = 'localhost'`

Чтобы разрешить другим компьютерам соединяться с вашим PostgreSQL сервером, замените 'localhost' на IP адрес вашего сервера или в качестве альтернативы на 0.0.0.0, чтобы подключить все интерфейсы.

Теперь, поскольку мы можем подключиться к нашему серверу PostgreSQL, следующим шагом будет установка пароля для пользователя postgres. Выполните следующую команду в терминале для соединения со стандартной базой шаблонов PostgreSQL:

`sudo -u postgres psql template1`

Эта команда подключится к PostgreSQL базе данных template1 как пользователь postgres. После подключения к серверу PostgreSQL вы окажетесь в SQL консоли. Вы можете выполнить следующую SQL команду в консоли psql для настройки пароля пользователя postgres:

`ALTER USER postgres with encrypted password 'your_password';`

После настройки пароля, измените файл /etc/postgresql/(version)/main/pg_hba.conf на использование MD5 аутентификации для пользователя postgres:

`local   all         postgres                          md5`

`host   all   all   0.0.0.0/0   md5`

`hostssl     all     all     0.0.0.0/0     md5`

Под конец вам потребуется перезапустить сервис PostgreSQL для применения новых настроек. Из терминала выполните следующее для перезапуска PostgreSQL:

`sudo /etc/init.d/postgresql restart`

Руководство также доступно из пакета postgresql-doc. Выполните следующую команду в терминале для установки пакета:

`sudo apt-get install postgresql-doc-(version)`

Чтобы увидеть руководство, введите **file:///usr/share/doc/postgresql-doc-(version)/html/index.html** в адресную строку вашего браузера.

Доп.материал [ubuntu.com](https://help.ubuntu.com/community/PostgreSQL)

Материал взят с
[© 2012 Ubuntu-ru](https://help.ubuntu.ru/wiki/%D1%80%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE_%D0%BF%D0%BE_ubuntu_server/%D0%B1%D0%B0%D0%B7%D1%8B_%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85/postgresql?do=backlink)

# PostGIS

`sudo apt install postgis`


