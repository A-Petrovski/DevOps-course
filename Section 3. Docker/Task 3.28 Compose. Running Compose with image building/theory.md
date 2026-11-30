# Task 3.28. Compose. Запуск compose со сборкой образа

## Оглавление
- [Введение](#введение)
- [Простейшая форма директивы build](#простейшая-форма-директивы-build)
- [Полная форма директивы build](#полная-форма-директивы-build)
- [Совместное использование build и image](#совместное-использование-build-и-image)
- [Объединение нескольких docker-compose файлов](#объединение-нескольких-docker-compose-файлов)

---

## Введение

Еще один приятный кейс использования Docker Compose — это быстрый запуск приложения, которое находится в разработке, но еще не выложено в образ. Для этого есть возможность собирать наше приложение при помощи директивы `build`.

---

## Простейшая форма директивы build

Пример использования:

```yaml
version: "3"
services:
  redis:
    image: redis:4-alpine

  app:
    build: .
    environment:
      REDIS_HOST: redis
      REDIS_PORT: 6379
```

Для запуска же приложений нужно выполнить 2 команды:

```bash
docker-compose build
docker-compose up -d
```

---

## Полная форма директивы build

Директива `build: .` — это простейшая форма, как у тех же `volumes` и `networks` из директив, рассмотренных ранее. Полная форма имеет более гибкие возможности:

```yaml
version: "3"
services:
  app:
    build:
      context: ./app/
      dockerfile: Dockerfile-alternate
      args:
        buildno: 1
      cache_from:
        - app:latest
```

---

## Совместное использование build и image

В случае, если мы укажем вместе с `build` еще и `image`, то в ходе выполнения `docker-compose build` собранный образ будет сохранен именно с тем именем и тегом, который мы указали в `image`.

---

## Объединение нескольких docker-compose файлов

Если у нас есть несколько окружений для приложений, можно использовать несколько `docker-compose` файлов, которые будут соединены в один при выполнении.

К примеру, если у вас есть 3 файла:

**`docker-compose.base.yml`:**
```yaml
version: "3"
services:
  redis:
    image: redis:4-alpine

  app:
    environment:
      REDIS_HOST: redis
      REDIS_PORT: 6379
```

**`docker-compose.build.yml`:**
```yaml
services:
  app:
    build: .
    image: app:local
```

**`docker-compose.deploy.yml`:**
```yaml
services:
  app:
    image: app:prod
```

То можно запускать сервис во время разработки при помощи команд:

```bash
docker-compose -f docker-compose.base.yml -f docker-compose.build.yml build
docker-compose -f docker-compose.base.yml -f docker-compose.build.yml up -d
```

А для выкладки стабильного образа в registry:

```bash
docker-compose -f docker-compose.base.yml -f docker-compose.deploy.yml push
```
