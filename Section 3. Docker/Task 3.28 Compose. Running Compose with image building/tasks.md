# Практика: Task 3.28. Запуск Docker Compose со сборкой образа (`dkr-30-voting`)

## Оглавление
- [1. Клонирование и перенос репозитория в свой GitLab](#1-клонирование-и-перенос-репозитория-в-свой-gitlab)
- [2. Подготовка переменных окружения (`.env`) и `docker-compose.yml`](#2-подготовка-переменных-окружения-env-и-docker-composeyml)
- [3. Запуск стека с именем проекта `inno30`](#3-запуск-стека-с-именем-проекта-inno30)
- [4. Конфигурация приложения (Migration и Seeding)](#4-конфигурация-приложения-migration-и-seeding)
- [5. Проверка доступности API (`localhost:20000/polls`)](#5-проверка-доступности-api-localhost20000polls)
- [6. Загрузка новых файлов в репозиторий](#6-загрузка-новых-файлов-в-репозиторий)

---

## 1. Клонирование и перенос репозитория в свой GitLab

Сначала создай новый пустой репозиторий `dkr-30-voting` (без инициализации `README`) в своем аккаунте GitLab, затем выполни перенос локально:

```bash
git clone https://gitlab.com/andrew1test-group/dkr30.git dkr-30-voting
cd dkr-30-voting
git remote set-url origin https://gitlab.com/<твой_username>/dkr-30-voting.git
git push -u origin main
```

### Разбор параметров и флагов:
* `git clone <url> <dir>` — клонирует удаленный репозиторий в локальную директорию `dkr-30-voting`.
* `git remote set-url origin <new_url>` — перезаписывает URL удаленного репозитория `origin` в файле `.git/config`, сохраняя всю историю коммитов и веток.
* `git push -u origin main` (`--set-upstream`) — отправляет локальную ветку `main` в новый репозиторий и связывает их для будущих `git push` / `git pull`.

**Пример использования:**
```bash
git clone --bare https://gitlab.com/andrew1test-group/dkr30.git && cd dkr30.git && git push --mirror https://gitlab.com/<user>/dkr-30-voting.git
```

---

## 2. Подготовка переменных окружения (`.env`) и `docker-compose.yml`

### Шаг 2.1. Настройка `.env` на основе `.env.dist`
Скопируй шаблон `.env.dist` в `.env` и приведи хосты к именам сервисов из `docker-compose.yml`:

```bash
cp .env.dist .env
```

Содержимое `.env`:
```env
APP_NAME=VoteApp
APP_ENV=production
APP_KEY=base64:WcIFQQUYOUUH4owC/SDBHQ6XGyYoTOryXNkFUNbZJPM=
APP_DEBUG=false
APP_URL=http://localhost:20000

LOG_CHANNEL=stderr

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=forge
DB_USERNAME=forge
DB_PASSWORD=forge

REDIS_HOST=redis
REDIS_PASSWORD=null
SESSION_DRIVER=redis
SESSION_CONNECTION=session
CACHE_DRIVER=redis
```

### Разбор сложных моментов и ошибок:
* **Ошибка `php_network_getaddresses: getaddrinfo failed` (хост `database` не найден):** В исходном `.env.dist` указано `DB_HOST=database`. Если в `docker-compose.yml` сервис БД назван `mysql`, приложение не сможет резолвить имя `database` через внутренний DNS Docker. Значение `DB_HOST` обязано совпадать с именем сервиса БД в `docker-compose.yml` (`DB_HOST=mysql`).
* **Совместимость PHP 7.3 и MySQL:** В `Dockerfile` используется базовый образ `php:7.3.3-fpm-alpine`. Старый драйвер `pdo_mysql` в PHP 7.3 не поддерживает новый метод аутентификации MySQL 8.0+ (`caching_sha2_password`) без дополнительных флагов, поэтому для стабильной работы из коробки выбран образ `mysql:5.7`.
* **Как распределять переменные:** Все переменные из `.env.dist` предназначены для контейнера приложения (`voting`), а контейнер `mysql` при первом старте читает только свои зарезервированные переменные (`MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`).

### Шаг 2.2. Создание `docker-compose.yml`

```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "20000:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - voting

  voting:
    build: .
    env_file:
      - .env
    depends_on:
      - mysql
      - redis

  mysql:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: root_secret
      MYSQL_DATABASE: forge
      MYSQL_USER: forge
      MYSQL_PASSWORD: forge
    volumes:
      - mysql_data:/var/lib/mysql

  redis:
    image: redis:alpine

volumes:
  mysql_data:
```

### Разбор параметров и директив:
* `image: nginx:alpine` / `redis:alpine` — использование облегченных образов на базе Alpine Linux.
* `ports: - "20000:80"` — проброс порта `20000` хост-машины на `80` порт контейнера Nginx.
* `volumes: - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro` — монтирование конфигурационного файла Nginx в режиме только для чтения (`ro`).
* `build: .` — сборка образа для сервиса `voting` из `Dockerfile` в текущей директории.
* `env_file: - .env` — передача всех переменных окружения из файла `.env` внутрь контейнера `voting`.
* `depends_on` — задает порядок запуска контейнеров (но не ждет готовности СУБД внутри контейнера).
* `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` — переменные первичной инициализации MySQL; значения БД, пользователя и пароля должны зеркально совпадать с `DB_*` в `.env`.

**Пример использования:**
```bash
docker compose config
```

---

## 3. Запуск стека с именем проекта `inno30`

```bash
docker compose -p inno30 up -d --build
```

### Разбор параметров и флагов:
* `-p inno30` (`--project-name`) — задает явное имя проекта вместо имени текущей папки; все контейнеры (`inno30-voting-1`), сети (`inno30_default`) и тома (`inno30_mysql_data`) получают префикс `inno30`.
* `up` — создает и запускает все сервисы, описанные в `docker-compose.yml`.
* `-d` (`--detach`) — запуск контейнеров в фоновом режиме.
* `--build` — принудительная пересборка образов перед запуском контейнеров.

**Пример использования:**
```bash
docker compose -p inno30 up -d --force-recreate voting
```

---

## 4. Конфигурация приложения (Migration и Seeding)

После запуска контейнеров подожди 10–15 секунд для первичной инициализации MySQL и выполни команды из `README.md` внутри работающего контейнера `voting`:

```bash
docker compose -p inno30 exec voting php artisan migrate --force
docker compose -p inno30 exec voting php artisan db:seed --force
```

### Разбор параметров и флагов:
* `-p inno30` — указывает, к какому именно Compose-проекту обращаться.
* `exec` — выполняет команду внутри уже запущенного контейнера.
* `voting` — имя сервиса из `docker-compose.yml`, в котором запускается команда.
* `php artisan migrate --force` — применяет миграции базы данных без интерактивного подтверждения в `production`-окружении.
* `php artisan db:seed --force` — наполняет таблицы начальными данными (сидинг).

**Пример использования:**
```bash
docker compose -p inno30 exec voting php artisan migrate:status
```

---

## 5. Проверка доступности API (`localhost:20000/polls`)

```bash
curl -i http://localhost:20000/polls
```

### Разбор параметров и флагов:
* `curl` — консольный HTTP-клиент для проверки ответа веб-сервера.
* `-i` (`--include`) — выводит HTTP-заголовки ответа (код `200 OK`, `Content-Type: application/json`) вместе с телом (JSON-объектом).

**Пример использования:**
```bash
curl -s http://localhost:20000/polls | jq .
```

---

## 6. Загрузка новых файлов в репозиторий

Проверь статус файлов (убедись, что `.env` с секретами не индексируется, если он указан в `.gitignore`) и отправь `docker-compose.yml` в GitLab:

```bash
git status
git add docker-compose.yml
git commit -m "Add docker-compose.yml for voting stack"
git push
```
