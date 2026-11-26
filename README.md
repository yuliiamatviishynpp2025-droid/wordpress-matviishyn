# Розгортання WordPress веб-аплікації із використанням Docker Compose (`wordpress-matviishyn`)

## Мета проєкту

Практична реалізація багатоконтейнерної інсталяції CMS WordPress на базі Docker та Docker Compose із використанням:
- **MySQL** як реляційної бази даних;
- **WordPress (PHP-FPM)** як бекенд-застосунку;
- **Nginx** як зворотного проксі та вебсервера з примусовим перенаправленням HTTP → HTTPS;
- **OpenSSL** для генерації самопідписного SSL-сертифіката локального домену `matviishyn.local`.

---

## Використані технології та зафіксовані версії

| Компонент | Образ / Версія | Призначення |
|---|---|---|
| Docker Engine (Ubuntu 18.04) | `20.10.21` | Середовище виконання контейнерів |
| Docker Compose | `v2.24.7` | Оркестрація багатоконтейнерного стеку |
| База даних | `mysql:8.0.46` | Збереження таблиць та контенту WordPress |
| CMS / PHP-FPM | `wordpress:7.1.5-php8.3-fpm-alpine` | Ядро WordPress та обробник PHP-FPM (порт `9000`) |
| Вебсервер | `nginx:1.30.8-alpine` | Термінація SSL/TLS (порт `443`), редирект HTTP (`80`) → HTTPS (`443`), роздача статики та проксіювання PHP до `wordpress-matviishyn:9000` |
| SSL/TLS | OpenSSL (X.509, RSA 2048) | Локальний самопідписний сертифікат на 365 днів |

---

## Архітектура контейнерів

Усі три сервіси об'єднані в ізольовану bridge-мережу `app-network` та використовують два іменовані Docker-томи (`dbdata` і `wordpress`):

1. **`db-matviishyn` (`mysql:8.0.46`)**
   - Створює базу даних та обліковий запис користувача зі змінних `.env`.
   - Зберігає файли БД у томі `dbdata:/var/lib/mysql`.
   - Має налаштований `healthcheck` (`mysqladmin ping`), щоб контейнер WordPress стартував лише після повної готовності MySQL.

2. **`wordpress-matviishyn` (`wordpress:7.1.5-php8.3-fpm-alpine`)**
   - Очікує статусу `healthy` від `db-matviishyn` (`depends_on: condition: service_healthy`).
   - Підключається до БД за внутрішнім DNS-іменем `db-matviishyn:3306`.
   - Зберігає файли сайту, теми та завантажені медіа у томі `wordpress:/var/www/html`.

3. **`webserver-matviishyn` (`nginx:1.30.8-alpine`)**
   - Відкриває порти `80` та `443` на хості.
   - Монтує спільний том `wordpress:/var/www/html` та локальний каталог `./nginx-conf:/etc/nginx/conf.d`.
   - Перенаправляє весь HTTP-трафік на HTTPS (`301 Moved Permanently`) і передає `.php`-запити до `wordpress-matviishyn:9000` через FastCGI.

---

## Структура проєкту

```text
wordpress-matviishyn/
├── nginx-conf/
│   ├── nginx.conf          # Конфігурація віртуальних хостів HTTP/HTTPS та PHP-FPM
│   ├── matviishyn.crt      # Локальний самопідписний SSL-сертифікат (генерується локально)
│   └── matviishyn.key      # Приватний ключ RSA 2048 (не публікується в Git)
├── docker-compose.yml      # Опис сервісів, мережі, томів та healthcheck
├── .env                    # Реальні секрети БД (не публікується в Git)
├── .env.example            # Шаблон змінних середовища без секретів
├── .gitignore              # Виключення .env та приватних ключів з Git
├── .dockerignore           # Виключення службових та конфіденційних файлів для Docker
└── README.md               # Документація проєкту
```

---

## Інструкція запуску (Ubuntu 18.04 LTS)

### 1. Підготовка змінних середовища
```bash
cp .env.example .env
# Заповніть .env надійними паролями
chmod 600 .env
```

### 2. Генерація самопідписного SSL-сертифіката (на 365 днів)
```bash
openssl genrsa -out nginx-conf/matviishyn.key 2048
openssl req -new -x509 -key nginx-conf/matviishyn.key -out nginx-conf/matviishyn.crt -days 365
chmod 600 nginx-conf/matviishyn.key
```
> **Примітка щодо SSL:** Сертифікат є **самопідписним** (для локальної розробки на домені `.local`) і **не оновлюється автоматично**. Браузер покаже попередження про недовірений центр сертифікації — це очікувана поведінка. Для публічного продакшн-домену автоматичне оновлення реалізується через Let's Encrypt / Certbot (ACME).

### 3. Налаштування локального домену
- **На Ubuntu:** додайте у `/etc/hosts`:
  ```text
  127.0.0.1 matviishyn.local www.matviishyn.local
  ```
- **На сусідній ВМ Windows Server 2012 (у мережі VirtualBox `lab7net`):** додайте у `C:\Windows\System32\drivers\etc\hosts`:
  ```text
  192.168.1.10 matviishyn.local www.matviishyn.local
  ```

### 4. Запуск та перевірка контейнерів
```bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs
```

---

## Перевірка працездатності

1. **Перевірка синтаксису Nginx:**
   ```bash
   docker exec webserver-matviishyn nginx -t
   ```
2. **Перевірка перенаправлення HTTP → HTTPS:**
   ```bash
   curl -I http://matviishyn.local
   curl -kI https://matviishyn.local
   ```
3. **Відкриття сайту в браузері:** перейдіть на `https://matviishyn.local`.

---

## Особливості стенду (Ubuntu 18.04 vs Windows Server 2012)

- **Ubuntu 18.04 LTS:** підтримує Docker Engine (`20.10.21`) та Docker Compose v2 (`v2.24.7`), на ній розгорнуто весь контейнерний стек.
- **Windows Server 2012 (у VirtualBox):** технічно не підтримує Docker Desktop (потрібна Windows 10/11 64-bit), WSL2 та нативні контейнери Windows (з'явилися у Windows Server 2016), а вкладена віртуалізація на хості вимкнена. Тому Windows Server 2012 використовується як клієнтський вузол у спільній мережі VirtualBox `lab7net` (`192.168.1.1`) для перевірки мережевої взаємодії та доступу до розгорнутого WordPress.
