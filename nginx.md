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

## nginx + webmin (webmin.yourdomain.com)
```Bash
sudo nano /etc/webmin/config
```
```text
**ADD TO BOTTOM***
referers=webmin.yourdomain.com
```
```Bash
sudo nano /etc/webmin/miniserv.conf
```
```text
**ADD TO BOTTOM***
redirect_ssl=1
redirect_host=webmin.yourdomain.com
```
```Bash
sudo nano /etc/webmin/xterm/config
```
```text
**ADD TO BOTTOM***
host=webmin.yourdomain.com
```
```Bash
sudo nano /etc/nginx/sites-available/webmin.yourdomain.com.conf
```
```text
server {
    listen 80;
    listen [::]:80;

    server_name webmin.yourdomain.com;
    return 301 https://webmin.yourdomain.com$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;

    server_name webmin.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    ssl_trusted_certificate /etc/letsencrypt/live/yourdomain.com/chain.pem;
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;
    ssl_dhparam /etc/ssl/certs/dhparam.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    add_header Strict-Transport-Security "max-age=63072000" always;

   # Proxying both HTTP and websockets
   location / {
       proxy_pass https://localhost:10000/;
       proxy_http_version 1.1;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection Upgrade;
       proxy_set_header Host $host;

       # Disable buffering to make progressive
       # output work as expected
       proxy_buffering off;
       proxy_request_buffering off;

       # Enable large file uploads
       client_max_body_size 10g;
   }
}
```

```Bash
sudo nginx -t
sudo service webmin restart
sudo service nginx restart
```