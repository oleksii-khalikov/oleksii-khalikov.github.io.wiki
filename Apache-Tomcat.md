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

`sudo chmod g+r -R conf/`

`sudo chgrp -R tomcat bin`

`sudo chmod g+rwx bin`

`sudo chmod g+r -R bin/`

`sudo chgrp -R tomcat lib`

`sudo chmod g+rwx lib`

`sudo chmod g+r -R lib/`

```sh
sudo chgrp -R tomcat conf
sudo chmod g+rwx conf
sudo chmod g+r -R conf/
sudo chgrp -R tomcat bin
sudo chmod g+rwx bin
sudo chmod g+r -R bin/
sudo chmod g+rwx lib
sudo chmod g+r -R lib/
```

Затем сделайте пользователя tomcat владельцем каталогов work, temp и logs.

`sudo chown -R tomcat webapps/ work/ temp/ logs/`

# Создание файла systemd

Чтобы запустить Tomcat как сервис, нужно создать service-файл systemd.

Серверу Tomcat нужно знать, где находится установка Java. Этот путь называется JAVA_HOME. Чтобы узнать местонахождение установки, используйте команду:

`sudo update-java-alternatives -l`

В нашем случае отобразится строка:

java-8-oracle                  1081       **/usr/lib/jvm/java-8-oracle**

Теперь добавьте к полученному значению секцию /jre и установите в качестве значения JAVA_HOME:

Теперь можно создать service-файл. Откройте tomcat.service в каталоге /etc/systemd/system:

`sudo nano /etc/systemd/system/tomcat.service`

Внесите в файл следующий скрипт, при необходимости изменив JAVA_HOME; также можно изменить настройки распределения памяти, которые указаны в CATALINA_OPTS:

> [Unit]<br>
> Description=Apache Tomcat 9 Web Application Container<br>
> After=network.target<br>
><br>
> [Service]<br>
> Type=forking<br>
><br>
> Environment=JAVA_HOME=/usr/lib/jvm/java-8-oracle/jre<br>
> Environment=CATALINA_PID=/opt/tomcat/temp/tomcat.pid<br>
> Environment=CATALINA_HOME=/opt/tomcat<br>
> Environment=CATALINA_BASE=/opt/tomcat<br>
> Environment="CATALINA_OPTS=-Xms512M -Xmx512M -server"<br>
> Environment="JAVA_OPTS=-Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom -Dfile.encoding=UTF-8 -Dnet.sf.ehcache.skipUpdateCheck=true -XX:+UseConcMarkSweepGC -XX:+CMSClassUnloadingEnabled -XX:+UseParNewGC"<br>
><br>
> ExecStart=/opt/tomcat/bin/startup.sh<br>
> ExecStop=/opt/tomcat/bin/shutdown.sh<br>
><br>
> User=tomcat<br>
> Group=tomcat<br>
><br>
> [Install]<br>
> WantedBy=multi-user.target<br>


Сохраните и закройте файл.

Сохраните файл, перезагрузите Systemd демон, запустите сервер Tomcat и включить его запуск при загрузке:

`sudo systemctl daemon-reload`

`sudo systemctl start tomcat`

`sudo systemctl enable tomcat`

# Настройка брандмауэра и тестирование сервера Tomcat

После запуска сервиса Tomcat нужно убедиться, что стандартная страница доступна.

Но сначала нужно откорректировать настройки брандмауэра и разблокировать порт Tomcat.

Для обработки запросов Tomcat использует порт 8080. Чтобы разблокировать трафик этого порта, введите:

`sudo ufw allow 8080`

Теперь брандмауэр пропускает трафик Tomcat. Чтобы получить доступ к стандартной странице сервиса, откройте ссылку:

# Команды управления сервисом

`sudo service tomcat start`

`sudo service tomcat status`

`sudo service tomcat restart`

`sudo service tomcat stop`

# Links

[vscale](https://community.vscale.io/hc/ru/community/posts/211836285-%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-Tomcat-9-%D0%BD%D0%B0-Ubuntu-16-04)

[www.8host.com](https://www.8host.com/blog/ustanovka-apache-tomcat-8-v-ubuntu-16-04/)