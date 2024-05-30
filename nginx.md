Установим NGINX
```Bash
sudo apt install nginx
```

Проверяем что запущен
```Bash
systemctl status nginx
```

Основные команды
```Bash
sudo systemctl stop nginx
sudo systemctl start nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
```


Создаем папку для сайта
```Bash
sudo mkdir -p /var/www/you-domain/html
```

Даем себе права на папку
```Bash
sudo chown -R $USER:$USER /var/www/you-domain/html
```

Создаем тестовый сайт
```Bash
nano /var/www/you-domain/html/index.html
```


Создаем файл настроек
```Bash
sudo nano /etc/nginx/sites-available/you-domain
```

Вставляем туда следующий блок:
```NGINX
server {
        listen 80;
        listen [::]:80;

        root /var/www/you-domain/html;
        index index.html index.htm index.nginx-debian.html;

        server_name you-domain www.you-domain;

        location / {
                try_files $uri $uri/ =404;
        }
}
```

Активируем наш файл настроек
```Bash
sudo ln -s /etc/nginx/sites-available/you-domain /etc/nginx/sites-enabled/
```

Корректируем файл
```Bash
sudo nano /etc/nginx/nginx.conf
```
раскоментируем строчку `server_names_hash_bucket_size 64;`

Проверяем корректность настроек
```Bash
sudo nginx -t
```

Перезапускаем NGINX
```Bash
sudo systemctl restart nginx
```
либо мягко перезагружаем, давая серверу завершить все процессы
```Bash
sudo systemctl reload nginx
```

Пример HTML страницы:
```html
<!DOCTYPE html>
<html>
<head>
    <title>Main Page</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Roboto&display=swap" rel="stylesheet">
    <style>
        body {
            background-color: white;
            font-family: 'Roboto', sans-serif;
            font-size: 70px;
            color: black;
        }

        #centered-text {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
        }
    </style>
</head>
<body>
    <div id="centered-text">Main Page</div>
</body>
</html>
```
