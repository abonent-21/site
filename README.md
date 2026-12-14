# Error-style landing page

Это статическая страница в стиле сообщения об ошибке браузера. Ссылка на архив намеренно остаётся обозначенной как скачивание.

## 1. Подготовьте домен

В DNS панели домена создайте A-запись:

- Имя: `@`
- Значение: публичный IPv4 вашего VPS

При необходимости добавьте `www` как CNAME на корневой домен. Запись AAAA добавляйте только если на VPS действительно настроен IPv6.

## 2. Установите Nginx и Certbot (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx
```

## 3. Загрузите файлы на сервер

Распакуйте архив сайта на компьютере, затем выполните:

```bash
scp index.html root@SERVER_IP:/tmp/index.html
scp package.zip root@SERVER_IP:/tmp/package.zip
```

На сервере:

```bash
sudo mkdir -p /var/www/error-landing/downloads
sudo install -m 644 /tmp/index.html /var/www/error-landing/index.html
sudo install -m 644 /tmp/package.zip /var/www/error-landing/downloads/package.zip
sudo chown -R www-data:www-data /var/www/error-landing
```

Замените `package.zip` на свой архив, если хотите использовать другое имя. В этом случае измените и путь в `index.html`, и расположение файла.

## 4. Настройте Nginx

Скопируйте `nginx-site.conf` в конфигурацию Nginx:

```bash
sudo cp nginx-site.conf /etc/nginx/sites-available/error-landing
```

Откройте файл и замените `example.com` и `www.example.com` на свой домен:

```bash
sudo nano /etc/nginx/sites-available/error-landing
```

Активируйте сайт и проверьте конфигурацию:

```bash
sudo ln -s /etc/nginx/sites-available/error-landing /etc/nginx/sites-enabled/error-landing
sudo nginx -t
sudo systemctl reload nginx
```

Если появляется сообщение о том, что ссылка уже существует, не создавайте её повторно.

## 5. Включите HTTPS

Когда DNS уже указывает на VPS и сайт открывается по HTTP:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Укажите реальные имена домена. Если используете только один домен, уберите `-d www.example.com`.

Для UFW при необходимости откройте веб-порты:

```bash
sudo ufw allow 'Nginx Full'
```

## 6. Проверьте скачивание

Откройте `https://ваш-домен/`. Ссылка должна вести на:

```text
https://ваш-домен/downloads/package.zip
```

Проверьте, что архив скачивается и открывается. Не размещайте на странице архивы, которые посетители не ожидают получить.

## Важно: если на VPS уже работает Xray на порту 443

Nginx не сможет одновременно занять тот же IP-адрес и TCP-порт 443. Перед настройкой проверьте:

```bash
sudo ss -lntp | grep -E ':(80|443)\\b'
```

Если `443` уже занят Xray, не останавливайте его вслепую. Для HTTPS-сайта используйте отдельный публичный IP, отдельный сервер или Cloudflare Tunnel с Nginx на локальном порту (например, `127.0.0.1:8080`).
