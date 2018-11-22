# Установка Java

`sudo add-apt-repository ppa:webupd8team/java`

`sudo apt-get update`

`sudo apt-get install oracle-java8-installer`

# Создание пользователя Tomcat

В целях безопасности сервер Tomcat следует запускать с правами обычного пользователя (т.е. не-рутового). Для этого создайте нового пользователя и группу.

Чтобы создать группу tomcat, введите:

`sudo groupadd tomcat`

После этого нужно создать пользователя tomcat, который должен состоять в одноименной группе. Домашний каталог пользователя – /opt/tomcat (в него будет установлен Tomcat); оболочка – /bin/false (чтобы никто не мог открыть учётную запись):

`sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat`

После этого приступайте к установке Tomcat.

# Установка Tomcat

На [странице](https://tomcat.apache.org/) загрузки найдите последнюю версию Tomcat. На данный момент такой версией является 9.0.13. В разделе Binary Distributions найдите список Core и скопируйте ссылку на tar.gz.

Перейдите в каталог /tmp на сервере. Этот каталог предназначен для временных пакетов.

`cd /tmp`

Чтобы загрузить архив Tomcat, используйте следующую команду (приведенная ниже ссылка может отличаться):

`curl -O http://apache.ip-connect.vn.ua/tomcat/tomcat-9/v9.0.13/bin/apache-tomcat-9.0.13.tar.gz`

или командой

`wget http://apache.ip-connect.vn.ua/tomcat/tomcat-9/v9.0.13/bin/apache-tomcat-9.0.13.tar.gz`

Установите Tomcat в каталог /opt/tomcat. Создайте этот каталог и извлеките в него архив:

`sudo mkdir /opt/tomcat`

`sudo tar xzvf apache-tomcat-9*tar.gz -C /opt/tomcat --strip-components=1`

После этого нужно установить соответствующие права на каталог.

# Права

Пользователь tomcat должен иметь доступ к установке Tomcat

Откройте каталог Tomcat:

`cd /opt/tomcat`

Дайте пользователю tomcat право на изменение каталога conf и право на чтение файлов в нём:

`sudo chgrp -R tomcat conf`

`sudo chmod g+rwx conf`

`sudo chmod g+r conf/*`

Затем сделайте пользователя tomcat владельцем каталогов work, temp и logs.

`sudo chown -R tomcat webapps/ work/ temp/ logs/`

# Создание файла systemd

Чтобы запустить Tomcat как сервис, нужно создать service-файл systemd.

Серверу Tomcat нужно знать, где находится установка Java. Этот путь называется JAVA_HOME. Чтобы узнать местонахождение установки, используйте команду:

`sudo update-java-alternatives -l`

В нашем случае отобразится строка:

`java-8-oracle                  1081       **/usr/lib/jvm/java-8-oracle**`



