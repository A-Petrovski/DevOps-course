# Практика: Task 3.29 Compose. Хранение логов в EFK

## Оглавление
- [1. Создание новой ветки `dkr-31-voting-efk`](#1-создание-новой-ветки-dkr-31-voting-efk)
- [2. Настройка EFK-стека и драйвера логирования в `docker-compose.yml`](#2-настройка-efk-стека-и-драйвера-логирования-в-docker-composeyml)
- [3. Запуск проекта с именем `rbm31`](#3-запуск-проекта-с-именем-rbm31)
- [4. Миграция и сидинг базы данных](#4-миграция-и-сидинг-базы-данных)
- [5. Проверка работы API по `localhost:20000/polls`](#5-проверка-работы-api-по-localhost20000polls)
- [6. Проверка логов запроса в веб-интерфейсе Kibana](#6-проверка-логов-запроса-в-веб-интерфейсе-kibana)
- [7. Отправка новой ветки с изменениями в удаленный репозиторий](#7-отправка-новой-ветки-с-изменениями-в-удаленный-репозиторий)

---

## 1. Создание новой ветки `dkr-31-voting-efk`

```bash
git switch -c dkr-31-voting-efk
```

**Разбор флагов и параметров:**
* `switch` — современная команда Git для переключения между ветками (введена в Git 2.23).
* `-c` (`--create`) — создает новую ветку от текущего коммита и сразу делает её активной (аналог классической команды `git checkout -b`).
* `dkr-31-voting-efk` — имя создаваемой ветки.

**Пример использования:**
```bash
git branch --show-current && git status
```

---

## 2. Настройка EFK-стека и драйвера логирования в `docker-compose.yml`

### Шаг 2.1. Подготовка образа и конфигурации Fluentd
Если в репозитории отсутствует директория `./fluentd`, необходимо создать её, установить плагин `fluent-plugin-elasticsearch` и описать маршрутизацию логов от Docker в Elasticsearch.

```bash
mkdir -p fluentd

cat << 'EOF' > fluentd/Dockerfile
FROM fluent/fluentd:v1.16-1
USER root
RUN gem install fluent-plugin-elasticsearch --no-document
USER fluent
EOF

cat << 'EOF' > fluentd/fluent.conf
<source>
  @type forward
  port 24224
  bind 0.0.0.0
</source>

<match **>
  @type elasticsearch
  host elasticsearch
  port 9200
  logstash_format true
  logstash_prefix fluentd
  include_tag_key true
  tag_key @log_name
</match>
EOF
```

**Разбор параметров конфигурации:**
* `mkdir -p` — создает директорию, не выдавая ошибку, если она уже существует.
* `gem install fluent-plugin-elasticsearch --no-document` — устанавливает Ruby-плагин для отправки событий в Elasticsearch без генерации локальной документации (уменьшает размер слоя).
* `@type forward` — входной плагин Fluentd для приема событий по протоколу Forward (используется драйвером Docker).
* `port 24224` / `bind 0.0.0.0` — прослушивание стандартного порта Fluentd на всех сетевых интерфейсах контейнера.
* `<match **>` — правило обработки всех входящих тегов логов.
* `logstash_format true` — формирует ежедневные индексы в формате `<prefix>-YYYY.MM.DD` (например, `fluentd-2026.11.30`).
* `logstash_prefix fluentd` — задает префикс имени индекса в Elasticsearch.
* `include_tag_key true` / `tag_key @log_name` — добавляет Docker-тег контейнера в отдельное поле `@log_name` для фильтрации в Kibana.

### Шаг 2.2. Итоговый файл `docker-compose.yml`

```yaml
x-logging: &default-logging
  driver: "fluentd"
  options:
    fluentd-address: "localhost:24224"
    tag: "rbm31.{{.Name}}"

services:
  mysql:
    image: mysql:5.7
    environment:
      - MYSQL_DATABASE=forge
      - MYSQL_USER=forge
      - MYSQL_PASSWORD=forge
      - MYSQL_ROOT_PASSWORD=root_secret
    volumes:
      - mysql_data:/var/lib/mysql
    depends_on:
      - fluentd
    logging: *default-logging

  voting:
    build: .
    env_file:
      - .env
    depends_on:
      - mysql
      - redis
      - fluentd
    logging: *default-logging

  nginx:
    image: nginx:alpine
    ports:
      - "20000:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - voting
      - fluentd
    logging: *default-logging

  redis:
    image: redis:alpine
    depends_on:
      - fluentd
    logging: *default-logging

  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.17.9
    environment:
      - discovery.type=single-node
      - ES_JAVA_OPTS=-Xms512m -Xmx512m

  fluentd:
    build: ./fluentd
    volumes:
      - ./fluentd/fluent.conf:/fluentd/etc/fluent.conf
    ports:
      - "24224:24224"
      - "24224:24224/udp"
    depends_on:
      - elasticsearch

  kibana:
    image: docker.elastic.co/kibana/kibana:7.17.9
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    depends_on:
      - elasticsearch

volumes:
  mysql_data:
```

**Разбор параметров конфигурации:**
* `x-logging: &default-logging` и `logging: *default-logging` — YAML-якорь (anchor) и ссылка (alias) для переиспользования блока логирования во всех сервисах приложения без дублирования.
* `driver: "fluentd"` — переключает стандартный драйвер логирования контейнера на отправку потоков `stdout`/`stderr` во Fluentd.
* `fluentd-address: "localhost:24224"` — адрес приемника логов. Указывается `localhost`, так как логи отправляет хостовый демон `dockerd`, а не сам контейнер.
* `tag: "rbm31.{{.Name}}"` — Go-шаблон Docker для маркировки логов именем конкретного контейнера.
* `discovery.type=single-node` — запускает Elasticsearch в режиме одиночного узла без поиска других нод кластера.
* `ES_JAVA_OPTS=-Xms512m -Xmx512m` — ограничивает размер кучи JVM (512 МБ), предотвращая падение контейнера по нехватке памяти (OOM).
* `ports: ["24224:24224", "24224:24224/udp"]` — публикация TCP и UDP портов Fluentd на хост для приема логов от `dockerd`.
* `ports: ["5601:5601"]` — публикация веб-интерфейса Kibana на хост.
* `ELASTICSEARCH_HOSTS=http://elasticsearch:9200` — адрес контейнера Elasticsearch во внутренней сети Docker для подключения Kibana.

**Разбор типовых ошибок и нюансов:**
* **Несуществующий тег `:alpine` у Elastic:** Официальный реестр `docker.elastic.co` не публикует образы Elasticsearch и Kibana на базе Alpine Linux — нужно указывать конкретную версию (`7.17.9`), причем версии ES и Kibana должны совпадать.
* **Конфликт портов на хосте:** Нельзя назначать один и тот же внешний порт (например, `20000`) одновременно и для `nginx`, и для `fluentd`.
* **Порядок запуска (`depends_on`):** Все сервисы с `driver: "fluentd"` обязаны иметь зависимость от `fluentd`, иначе при старте контейнера `dockerd` не сможет подключиться к сокету логирования и прервет запуск.

**Пример использования:**
```bash
sudo docker compose -p rbm31 config
```

---

## 3. Запуск проекта с именем `rbm31`

```bash
sudo docker compose -p rbm31 up -d --build
```

**Разбор флагов и параметров:**
* `-p rbm31` (`--project-name`) — принудительно задает имя Compose-проекта (вместо имени текущей папки). Все контейнеры, сети и тома получают префикс `rbm31` (например, `rbm31-voting-1`, `rbm31_default`).
* `up` — создает и запускает все сервисы, сети и тома, описанные в `docker-compose.yml`.
* `-d` (`--detach`) — запускает контейнеры в фоновом режиме и возвращает управление в терминал.
* `--build` — принудительно собирает образы (для `voting` и `fluentd`) перед запуском контейнеров.

**Пример использования:**
```bash
sudo docker compose -p rbm31 ps
```

---

## 4. Миграция и сидинг базы данных

```bash
sudo docker compose -p rbm31 exec voting php artisan migrate --force
sudo docker compose -p rbm31 exec voting php artisan db:seed --force
```

**Разбор флагов и параметров:**
* `-p rbm31` — указывает Compose искать запущенные сервисы именно в проекте `rbm31` (при использовании старого имени проекта вроде `inno30` команда вернет ошибку `service "voting" is not running`).
* `exec` — выполняет команду внутри уже работающего контейнера.
* `voting` — имя сервиса из `docker-compose.yml` (указывается имя сервиса, а не полное имя контейнера `rbm31-voting-1`).
* `php artisan migrate` / `php artisan db:seed` — консольные команды фреймворка Laravel для создания таблиц БД и заполнения их начальными тестовыми данными (`PollsSeeder`).
* `--force` — отключает интерактивное подтверждение выполнения операций в окружении `production`.

**Разбор нюансов:**
* Если при вызове `docker compose exec` возникает ошибка `service "voting" is not running` (например, если файл `docker-compose.yml` был отредактирован после запуска контейнеров и Compose потерял привязку к меткам), команду можно выполнить напрямую через имя контейнера из `docker ps`:
  ```bash
  sudo docker exec rbm31-voting-1 php artisan migrate --force
  ```

**Пример использования:**
```bash
sudo docker compose -p rbm31 exec voting php artisan migrate:status
```

---

## 5. Проверка работы API по `localhost:20000/polls`

```bash
curl -i http://localhost:20000/polls
```

**Разбор флагов и параметров:**
* `-i` (`--include`) — выводит в терминал HTTP-заголовки ответа сервера (позволяет убедиться в статусе `HTTP/1.1 200 OK`) вместе с телом ответа (JSON-объектом).
* `http://localhost:20000/polls` — адрес эндпоинта приложения, проброшенного через контейнер `nginx` с внешнего порта `20000` на внутренний порт `80`.

**Разбор типовой ошибки:**
* **`curl: (56) Recv failure: Connection reset by peer`:** Возникает, если в `docker-compose.yml` внешний порт `20000` проброшен на неверный внутренний порт контейнера (например, `20000:82` вместо `20000:80`). Стандартный `nginx:alpine` слушает 80-й порт, поэтому соединение на порт 82 обрывается.

**Пример использования:**
```bash
curl -s http://localhost:20000/polls | head -c 300
```

---

## 6. Проверка логов запроса в веб-интерфейсе Kibana

```bash
# Проверка доступности веб-интерфейса Kibana и индекса в Elasticsearch с хоста
curl -s http://localhost:9200/_cat/indices?v
```

**Пошаговая проверка в браузере:**
1. Откройте `http://<IP_сервера>:5601` (например, `http://192.168.1.24:5601` или `http://localhost:5601`).
2. Перейдите в меню **Management -> Stack Management -> Kibana -> Index Patterns** и нажмите **Create index pattern**.
3. Введите маску **`fluentd-*`**, выберите поле времени **`@timestamp`** и завершите создание.
4. Перейдите в раздел **Analytics -> Discover**, выберите шаблон `fluentd-*` и введите в поисковую строку KQL фильтр `"/polls"`.
5. Убедитесь, что в списке событий присутствует запись от `rbm31-nginx-1` с HTTP-запросом `GET /polls` и кодом ответа `200`.

**Разбор параметров проверки:**
* `_cat/indices?v` — служебный REST-эндпоинт Elasticsearch, выводящий таблицу всех созданных индексов с заголовками столбцов (`?v`), количеством документов и занимаемым местом.

**Пример использования:**
```bash
curl -s "http://localhost:9200/fluentd-*/_search?q=polls&size=1"
```

---

## 7. Отправка новой ветки с изменениями в удаленный репозиторий

```bash
git status
git add docker-compose.yml fluentd/
git commit -m "Add EFK stack and configure fluentd log driver"
git push -u origin dkr-31-voting-efk
```

**Разбор флагов и параметров:**
* `git add docker-compose.yml fluentd/` — добавляет измененный Compose-файл и новую директорию со сборкой Fluentd в индекс (staging area).
* `-m "<сообщение>"` — задает текст коммита прямо в командной строке без открытия текстового редактора.
* `push` — отправляет локальные коммиты в удаленный репозиторий.
* `-u` (`--set-upstream`) — связывает локальную ветку `dkr-31-voting-efk` с одноименной веткой на сервере `origin` для последующего использования `git push` и `git pull` без аргументов.
* `origin` — имя удаленного репозитория по умолчанию.

**Пример использования:**
```bash
git log -n 2 --oneline --graph --decorate
```
