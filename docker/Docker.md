# Сеть и Docker

По умолчанию — Docker запускает контейнеры в аналоге NAT — контейтеры «видят» интернет, но к ним самим подключиться нельзя.

Однако при запуске контейнера — ему можно указать переадресацию портов.

Например:

    # docker run -p 127.0.0.1:2222:22 -ti debian:wheezy

Тут мы запустили новый контейнер, и задали переадресацию с локального порта хост-машины 127.0.0.1:2222 на порт 22 контейнера:

    # docker ps
    # netstat -anp | grep 2222
    # telnet localhost 2222

В контейнере — устанавливаем необъодимые пакеты и добавляем ключ:

```bash
# apt-get update
# apt-get install vim
# apt-get install openssh-server
# service ssh start
[ ok ] Starting OpenBSD Secure Shell server: sshd.
# cd /root/
# mkdir .ssh && chmod 700 .ssh
# vim .ssh/authorized_keys
# cat .ssh/authorized_keys
ssh-rsa AAAAB3NzaC1yc2EAAAA***kS304IZ root@debian
```
И пробуем подключиться с хоста:

```bash
# ssh -i /root/.ssh/root_docker_1 root@localhost -p 2222
The authenticity of host '[localhost]:2222 ([127.0.0.1]:2222)' can't be established.
ECDSA key fingerprint is 7e:e9:d5:f0:a3:38:91:45:18:6a:ec:29:a3:b1:46:62.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '[localhost]:2222' (ECDSA) to the list of known hosts.
Linux nameless 4.0.9-gentoo #2 SMP Mon Jul 27 14:48:24 PDT 2015 x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
root@b252450a4d4e:~#
```
Готово.
***
# Запуск контейнеров

Docker использует LXC для запуска и управления контейнерами.

Это значит, что в рамках одной хост-системы вы можете запустить любую ОС, которая будет совместима с ядром хоста.

Например, имеется Docker, работающий на Debian 7:

Попробуем запустить CentOS 7.

Находим образ:

    # docker search centos

Вместо того, что бы сразу запустить контейнер с новым образом, как было показано в первой части — образ сначала можно загрузить в локальное хранилище с помощью опции pull:

    # docker pull centos

Теперь — его можно запускать локально:

    # docker run -ti --rm centos

Обратите внимание на ID в строке приглашения комндой строки контейнера: root@cd8cc357e1c3.

Если на хост-машине выполнить:

    # docker ps | grep centos

То вы увидите, что ID контейнера == ID в консоли.

***
# Сохранение изменений в контейнерах

Установим в этом CentOS-контейнере vim:

    # yum install vim
    # vim --version

Если мы выйдем и выключим контейнер — то при следующем запуске из этого образа VIM в нём уже не будет.

Что бы сохранить состояние контейнера — выполняем:

```bash
# docker commit cd8cc357e1c3 centos_with_vim
656188e54ccedc2fa26e353ced56a8ccb5be41fbc59e7f959c1407f99458023f
```

Где cd8cc357e1c3 — ID контейнера, а centos_with_vim — имя, под которым мы хотим его потом использовать:

```bash
# docker images | grep centos
centos_with_vim     latest              656188e54cce        52 seconds ago      298.2 MB
centos              latest              0f73ae75014f        3 weeks ago         172.3 MB
```
Запускаем его:

```bash
# docker run -ti --rm centos_with_vim
...
[root@cbe40ad5ccdd /]# vim --version
VIM - Vi IMproved 7.4 (2013 Aug 10, compiled Jun 10 2014 06:55:55)
```

Другой вариант запустить контейнер и выполнить в нём команду — указать её после имени образа, который будет запущен:

    # docker run -ti --rm centos_with_vim vim --version

***

# Docker save и export — сохранение контейнера или образа

Кратко о разнице между save и export:

* save — создаёт копию гостевой операционной системы, аналог ISO-образа;
* export — создаёт копию контейнера.

## Пример Docker save

Находим необходимый нам образ:

```bash
# docker images | grep vim
centos_with_vim     latest              656188e54cce        37 minutes ago      298.2 MB
```

Создаём его копию:

    # docker save centos_with_vim > /home/setevoy/centos_with_vim.tar

Копируем архив на другой хост с Docker:

    # scp /home/setevoy/centos_with_vim.tar setevoy@172.29.79.27:/home/setevoy

Проверяем имеющиеся образы:

    # docker images

А теперь добавляем образ из созданной копии с помощью load:

    # docker load < /home/setevoy/centos_with_vim.tar

Проверяем:

    # docker images

Запускаем:

    # docker run -ti --rm centos_with_vim vim --version

## Пример Docker export

На первом Docker-хосте находим ID нужного контейнера:

```bash
# docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS                    NAMES
cd8cc357e1c3        centos              "/bin/bash"         About an hour ago   Up About an hour                             ecstatic_jones
```

Експортируем его:

    # docker export cd8cc357e1c3 > /home/setevoy/centos_with_vim_export.tar

Проверяем:

    # tar tf /home/setevoy/centos_with_vim_export.tar  | head

    # ls -lh /home/setevoy/ | grep cent

Копируем его на тот же удалённый хост со вторым Docker, и пробуем там запустить:

    # cat /home/setevoy/centos_with_vim_export.tar | docker import - centos_with_vim_export:exported
    # docker images

Пробуем его запустить:

    # docker run --rm centos_with_vim_export:exported vim --version

