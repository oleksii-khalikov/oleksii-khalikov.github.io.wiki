# MySQL 5.7.22
## Установка

`$ sudo apt install mysql-server mysql-client mysql-common`

##Изменение пароля root

`$ sudo service mysql stop`

Добавляем опцию `skip-grant-tables` в файле `/etc/mysql/mysql.conf.d/mysqld.cnf` в секции `[mysqld]`

`$ sudo service mysql start`

`$ mysql -u root`

`mysql> use mysql`

`mysql> UPDATE mysql.user SET authentication_string=PASSWORD('<новый пароль>'), plugin='mysql_native_password' WHERE User='root' AND Host='localhost';  `

`mysql> flush privileges;`

`mysql> quit`

`$ sudo service mysql stop`

Убираем строку `skip-grant-tables` и перезапускаем сервер

`$ sudo service mysql start`

## Задаем установки по умолчанию

В файле `/etc/mysql/my.cnf` добавляем строки:

`[mysqld]`<br/>
`bind-address            = 0.0.0.0`<br/>
`skip-character-set-client-handshake`<br/>
`character-set-server = utf8`<br/>
`init-connect='SET NAMES utf8`'<br/>
`collation-server=utf8_general_ci`<br/>
`[client]`<br/>
`default-character-set=utf8`<br/>
`[mysqldump]`<br/>
`default-character-set=utf8`<br/>


## Dump

`$ mysqldump -u [username] –p[password] [database_name] > [dump_file.sql]`

## Восстановление базы данных

`$ mysql -u [username] –p[password] [database_name] < [dump_file.sql]`

## Импорт

`$ mysqlimport -u root -ptecmint rsyslog < rsyslog.sql`