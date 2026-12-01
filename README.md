# WordPress + Nginx + MySQL + SSL (Docker Compose)

Розрахунково-графічна робота з дисципліни **«Операційні системи»**  
**Студент:** Кобрак Ярослав, група ПП-24, НУ «Львівська політехніка»

## Архітектура сервісів (`docker-compose.yml`)
- **`db-kobrak`** (`mysql:8.0`) — база даних MySQL у постійному томі `dbdata`.
- **`wordpress-kobrak`** (`wordpress:5.1.1-fpm-alpine`) — PHP-FPM бекенд WordPress (порт `9000`, том `wordpress`).
- **`webserver-kobrak`** (`nginx:1.15.12-alpine`) — реверс-проксі на портах `80` (301 → HTTPS) та `443` (SSL/TLS OpenSSL).

## Запуск
1. Додайте локальний домен у файл `hosts`:
   ```text
   127.0.0.1 yaroslav-kobrak.local www.yaroslav-kobrak.local
   ```
2. Згенеруйте самопідписний SSL-сертифікат у `nginx-conf/`:
   ```bash
   openssl genrsa -out nginx-conf/yaroslav-kobrak.key 2048
   openssl req -new -x509 -key nginx-conf/yaroslav-kobrak.key -out nginx-conf/yaroslav-kobrak.crt -days 365
   ```
3. Створіть файл `.env` у корені проєкту (виключений із Git через `.gitignore`):
   ```env
   MYSQL_DATABASE=wordpress_kobrak
   MYSQL_ROOT_PASSWORD=<root_password>
   MYSQL_USER=wp_kobrak
   MYSQL_PASSWORD=<wp_password>
   ```
4. Запустіть контейнери:
   ```bash
   docker compose up -d
   ```
5. Відкрийте `https://yaroslav-kobrak.local` у браузері.
