# Практикум: Task 3 — Декларативное управление конфигурацией (Playbooks)

## Оглавление
- [Подготовка (Ручные проверки)](#подготовка-ручные-проверки)
- [Сценарий 1: Настройка Load Balancer (balancers)](#сценарий-1-настройка-load-balancer-balancers)
  - [1. Подключение внешнего репозитория](#1-подключение-внешнего-репозитория)
  - [2. Установка и фиксация версии Nginx](#2-установка-и-фиксация-версии-nginx)
  - [3. Конфигурация Systemd (Hardening)](#3-конфигурация-systemd-hardening)
  - [4. Кастомизация index.html](#4-кастомизация-indexhtml)
- [Сценарий 2: Настройка Database Server (dbservers)](#сценарий-2-настройка-database-server-dbservers)
  - [1. Установка PostgreSQL](#1-установка-postgresql)
  - [2. Установка Python-библиотек](#2-установка-python-библиотек)
  - [3. Конфигурация сети (Listen Addresses)](#3-конфигурация-сети-listen-addresses)
  - [4. Управление состоянием базы](#4-управление-состоянием-базы)
- [Итоговый плейбук site.yml](#итоговый-плейбук-siteyml)
- [Проверка критериев приемки (Definition of Done)](#проверка-критериев-приемки-definition-of-done)

---

## Подготовка (Ручные проверки)

Перед запуском плейбука убеждаемся, что узлы `balancers` и `dbservers` запущены и отвечают по SSH с управляющего узла (`ansibleRoot`).

```bash
cd ~/ansible-project
ansible balancers:dbservers -m ping
```

* `balancers:dbservers` — паттерн инвентаря, объединяющий две группы хостов через двоеточие.
* `-m ping` — вызов тестового модуля `ping` для проверки SSH-соединения и наличия Python на целевых узлах.

**Подводные камни:** Все дальнейшие изменения на серверах выполняются строго через плейбук `site.yml` — ручные правки на серверах нарушат чистоту эксперимента и идемпотентность.

**Пример использования:**
```bash
ansible production -m setup -a "filter=ansible_distribution*"
```

---

## Сценарий 1: Настройка Load Balancer (balancers)

### 1. Подключение внешнего репозитория

Скачиваем официальный GPG-ключ репозитория Nginx в каталог `/etc/apt/keyrings/` и добавляем репозиторий в `/etc/apt/sources.list.d/`.

```yaml
    - name: Ensure keyrings directory exists
      ansible.builtin.file:
        path: /etc/apt/keyrings
        state: directory
        mode: '0755'

    - name: Download Nginx GPG key
      ansible.builtin.get_url:
        # Домен: https://nginx.org | Путь: /keys/nginx_signing.key
        url: "{{ nginx_gpg_key_url }}"
        dest: /etc/apt/keyrings/nginx_signing.asc
        mode: '0644'

    - name: Add official Nginx repository
      ansible.builtin.apt_repository:
        # Домен: http://nginx.org | Путь: /packages/ubuntu
        repo: "deb [signed-by=/etc/apt/keyrings/nginx_signing.asc] {{ nginx_repo_url }} {{ ansible_distribution_release }} nginx"
        filename: nginx
        state: present
```

* `ansible.builtin.file` — управляет файлами и директориями (`state: directory` создаёт папку, `mode: '0755'` задаёт права).
* `ansible.builtin.get_url` — скачивает файл по HTTP/HTTPS (`url` — источник, `dest` — путь сохранения на удалённом сервере, `mode: '0644'` — права на чтение для `apt`).
* `ansible.builtin.apt_repository` — управляет внешними репозиториями APT:
  * `repo` — строка описания репозитория с привязкой к ключу `signed-by=...` и подстановкой кодового имени релиза ОС через факт `{{ ansible_distribution_release }}` (например, `noble` или `jammy`).
  * `filename: nginx` — создаёт отдельный файл `/etc/apt/sources.list.d/nginx.list`.
  * `state: present` — гарантирует наличие репозитория и автоматически обновляет кэш APT при добавлении.

**Подводные камни:**
* Устаревший модуль `apt_key` помечен как deprecated; в современных версиях Ubuntu/Debian используется связка `get_url` + параметр `signed-by=` в строке репозитория.
* Если сохранить ASCII-ключ с расширением `.gpg` без бинарной деарморизации (`gpg --dearmor`), `apt` выдаст ошибку чтения ключа. Использование расширения `.asc` для текстового PGP-ключа поддерживается APT нативно.

**Пример использования:**
```bash
ansible balancers -m shell -a "apt-cache policy nginx"
```

---

### 2. Установка и фиксация версии Nginx

Устанавливаем конкретную версию пакета `nginx` из подключённого репозитория.

```yaml
    - name: Install pinned version of Nginx
      ansible.builtin.apt:
        name: "nginx=1.26.*"
        state: present
        update_cache: yes
        cache_valid_time: 3600
```

* `ansible.builtin.apt` — модуль управления пакетами в Debian/Ubuntu.
* `name: "nginx=1.26.*"` — фиксация мажорно-минорной ветки версии пакета (символ `*` позволяет подхватить актуальный патч-релиз ветки в репозитории `nginx.org`, например `1.26.3-1~noble`).
* `state: present` — устанавливает пакет, если он ещё не установлен (в отличие от `latest`, не обновляет его при каждом прогоне).
* `update_cache: yes` — обновляет индекс пакетов перед установкой.
* `cache_valid_time: 3600` — не обновляет кэш повторно, если с последнего обновления прошло меньше 3600 секунд (1 часа), что обеспечивает строгую идемпотентность (`changed=0`) при повторном запуске плейбука.

**Подводные камни:**
* Указанная в примере ТЗ версия `1.24.0` может отсутствовать в официальном репозитории `nginx.org` для свежих релизов Ubuntu (например, Ubuntu 24.04 `noble`, где ветка начинается с `1.26.x` или `1.28.x`). Перед фиксацией версии в плейбуке проверяем доступные сборки командой `apt-cache madison nginx`.

**Пример использования:**
```bash
ansible balancers -m command -a "apt-cache madison nginx"
```

---

### 3. Конфигурация Systemd (Hardening)

Создаём drop-in директорию для юнита `nginx.service`, задаём лимит файловых дескрипторов `LimitNOFILE=65536` и настраиваем обработчик (`handler`) для перечитывания конфигурации systemd и перезапуска Nginx.

```yaml
    - name: Create systemd drop-in directory for Nginx
      ansible.builtin.file:
        path: /etc/systemd/system/nginx.service.d
        state: directory
        mode: '0755'

    - name: Configure LimitNOFILE for Nginx
      ansible.builtin.copy:
        dest: /etc/systemd/system/nginx.service.d/override.conf
        content: |
          [Service]
          LimitNOFILE=65536
        mode: '0644'
      notify: Reload systemd and restart Nginx
```

Секция обработчика в том же Play:

```yaml
  handlers:
    - name: Reload systemd and restart Nginx
      ansible.builtin.systemd:
        name: nginx
        daemon_reload: yes
        state: restarted
```

* `ansible.builtin.copy` с параметром `content` — записывает многострочный текст напрямую в файл `override.conf` без создания отдельного локального файла-исходника.
* `notify: Reload systemd and restart Nginx` — триггер, который ставит хендлер в очередь выполнения в конце Play **только** если задача изменила файл (`changed`).
* `ansible.builtin.systemd` — модуль управления сервисами systemd:
  * `name: nginx` — имя системного юнита.
  * `daemon_reload: yes` — выполняет `systemctl daemon-reload`, чтобы systemd увидел новый файл `override.conf`.
  * `state: restarted` — перезапускает процесс Nginx, чтобы новый лимит `LimitNOFILE` применился к master- и worker-процессам.

**Подводные камни:**
* Обычный `reload` (перечитывание `nginx.conf`) **не обновляет** системные лимиты процесса (`ulimit` / `LimitNOFILE`), заданные через systemd. Для применения параметров из `override.conf` требуется именно `daemon_reload: yes` + `state: restarted`.
* Имя в директиве `notify` должно посимвольно совпадать с `name` в секции `handlers`.

**Пример использования:**
```bash
ansible balancers -m shell -a 'cat /proc/$(pgrep -f "nginx: master")/limits | grep "Max open files"'
```

---

### 4. Кастомизация index.html

Заменяем стандартную страницу приветствия Nginx строкой с подстановкой реального имени хоста из фактов Ansible.

```yaml
    - name: Customize Nginx index.html
      ansible.builtin.copy:
        dest: /usr/share/nginx/html/index.html
        content: "Phoenix Load Balancer: {{ ansible_hostname }}\n"
        mode: '0644'
```

* `{{ ansible_hostname }}` — встроенный факт Ansible, содержащий короткое имя хоста целевой машины (без доменной части; для FQDN используется `{{ ansible_fqdn }}`).
* `\n` в конце строки обеспечивает корректный перевод строки при проверке через `curl`.

**Подводные камни:**
* В пакетах Nginx из официального репозитория `nginx.org` корневая директория по умолчанию — `/usr/share/nginx/html`, тогда как в пакетах из стандартного репозитория Ubuntu/Debian это `/var/www/html`.

**Пример использования:**
```bash
ansible balancers -m command -a "curl -s http://localhost"
```

---

## Сценарий 2: Настройка Database Server (dbservers)

### 1. Установка PostgreSQL

Устанавливаем сервер баз данных PostgreSQL версии 14 (или 15) и его клиентскую часть. Для Ubuntu 24.04 (где в базе идёт PostgreSQL 16) подключаем официальный репозиторий PGDG.

```yaml
    - name: Install PostgreSQL prerequisites
      ansible.builtin.apt:
        name:
          - curl
          - ca-certificates
          - gnupg
          - acl
        state: present
        update_cache: yes
        cache_valid_time: 3600

    - name: Download PGDG GPG key
      ansible.builtin.get_url:
        # Домен: https://postgresql.org | Путь: /media/keys/ACCC4CF8.asc
        url: "{{ pgdg_gpg_key_url }}"
        dest: /etc/apt/keyrings/postgresql.asc
        mode: '0644'

    - name: Add PGDG repository
      ansible.builtin.apt_repository:
        # Домен: http://postgresql.org | Путь: /pub/repos/apt
        repo: "deb [signed-by=/etc/apt/keyrings/postgresql.asc] {{ pgdg_repo_url }} {{ ansible_distribution_release }}-pgdg main"
        filename: pgdg
        state: present

    - name: Install PostgreSQL 14
      ansible.builtin.apt:
        name:
          - postgresql-14
          - postgresql-client-14
        state: present
```

* `name` со списком пакетов — устанавливает несколько пакетов за один вызов менеджера пакетов (быстрее и чище, чем отдельные таски).
* `ACCC4CF8.asc` — официальный ключ подписи пакетов PostgreSQL Global Development Group (PGDG).
* `{{ ansible_distribution_release }}-pgdg` — формирует имя дистрибутива для репозитория PGDG (например, `jammy-pgdg` или `noble-pgdg`).

**Подводные камни:**
* Если на сервере уже был установлен мета-пакет `postgresql`, он мог подтянуть другую версию (например, 16). Явное указание `postgresql-14` гарантирует установку нужной версии и создание кластера в `/etc/postgresql/14/main/`.

**Пример использования:**
```bash
ansible dbservers -m command -a "pg_lsclusters"
```

---

### 2. Установка Python-библиотек

Устанавливаем системный пакет `python3-psycopg2`, необходимый модулям `community.postgresql` для подключения к БД и выполнения SQL-запросов.

```yaml
    - name: Install python3-psycopg2 adapter
      ansible.builtin.apt:
        name: python3-psycopg2
        state: present
```

* `python3-psycopg2` — драйвер PostgreSQL для Python 3. Без него модули `postgresql_db` и `postgresql_user` завершатся с ошибкой `Failed to import the required Python library (psycopg2)`.

**Подводные камни:**
* Установка через системный пакет `python3-psycopg2` предпочтительнее установки через `pip`, так как не требует компилятора `gcc` и заголовочных файлов `libpq-dev`.

**Пример использования:**
```bash
ansible dbservers -m command -a "python3 -c 'import psycopg2; print(psycopg2.__version__)'"
```

---

### 3. Конфигурация сети (Listen Addresses)

Разрешаем PostgreSQL принимать подключения на всех сетевых интерфейсах (`listen_addresses = '*'`), идемпотентно редактируя `postgresql.conf`, и перезапускаем службу через хендлер.

```yaml
    - name: Configure PostgreSQL to listen on all interfaces
      ansible.builtin.lineinfile:
        path: /etc/postgresql/14/main/postgresql.conf
        regexp: '^#?listen_addresses\s*='
        line: "listen_addresses = '*'"
        state: present
      notify: Restart PostgreSQL
```

Секция обработчика:

```yaml
  handlers:
    - name: Restart PostgreSQL
      ansible.builtin.systemd:
        name: postgresql
        state: restarted
```

* `ansible.builtin.lineinfile` — модуль для точечного изменения одной строки в текстовом файле:
  * `path` — путь к конфигурационному файлу кластера PostgreSQL 14.
  * `regexp: '^#?listen_addresses\s*='` — регулярное выражение, которое находит как закомментированную строку по умолчанию (`#listen_addresses = 'localhost'`), так и уже активную строку с любым значением (`listen_addresses = '...'`). Это гарантирует, что при повторном запуске строка будет найдена и не продублируется.
  * `line: "listen_addresses = '*'"` — целевой вид строки.

**Подводные камни:**
* Если написать `regexp: "^#listen_addresses = 'localhost'"`, то при первом запуске строка раскомментируется и изменится на `'*'`, а при втором запуске Ansible не найдёт исходный шаблон и добавит вторую строку `listen_addresses = '*'` в конец файла (нарушение идемпотентности).
* Для подключения к БД с другого хоста (кроме настройки `listen_addresses = '*'`) в файле `/etc/postgresql/14/main/pg_hba.conf` также должно быть правило, разрешающее подключение по сети (например, `host phoenix_db phoenix_user 0.0.0.0/0 scram-sha-256`).

**Пример использования:**
```bash
ansible dbservers -m shell -a "grep '^listen_addresses' /etc/postgresql/14/main/postgresql.conf"
```

---

### 4. Управление состоянием базы

Убеждаемся, что сервис `postgresql` запущен и добавлен в автозагрузку, после чего создаём базу данных `phoenix_db` и пользователя `phoenix_user` с полными правами на неё.

```yaml
    - name: Ensure PostgreSQL service is started and enabled
      ansible.builtin.systemd:
        name: postgresql
        state: started
        enabled: yes

    - name: Create database phoenix_db
      community.postgresql.postgresql_db:
        name: phoenix_db
        state: present
      become: yes
      become_user: postgres

    - name: Create user phoenix_user with privileges on phoenix_db
      community.postgresql.postgresql_user:
        name: phoenix_user
        password: secure_pass
        db: phoenix_db
        priv: ALL
        state: present
      become: yes
      become_user: postgres
```

* `enabled: yes` — добавляет сервис `postgresql` в автозагрузку при старте ОС.
* `community.postgresql.postgresql_db` — создаёт базу данных (`name: phoenix_db`, `state: present`).
* `community.postgresql.postgresql_user` — управляет ролями/пользователями PostgreSQL:
  * `name: phoenix_user` — имя пользователя БД.
  * `password: secure_pass` — пароль пользователя.
  * `db: phoenix_db` — база данных, к которой применяются привилегии.
  * `priv: ALL` — выдача полных прав (`ALL PRIVILEGES`) на указанную базу.
* `become: yes` и `become_user: postgres` — переключение на системного пользователя `postgres`, который имеет локальную peer-аутентификацию суперпользователя в PostgreSQL без пароля.

**Подводные камни:**
* При использовании `become_user: postgres` (переключении с одного непривилегированного пользователя `deployer` на другого непривилегированного пользователя `postgres`) Ansible создаёт временные файлы в `/tmp`. Если на сервере не установлен пакет `acl`, Ansible может выдать ошибку прав доступа к временному файлу модулей.
* Модули `postgresql_db` и `postgresql_user` входят в коллекцию `community.postgresql` (в полном пакете `ansible` она предустановлена; в минимальном `ansible-core` ставится через `ansible-galaxy collection install community.postgresql`).

**Пример использования:**
```bash
ansible dbservers -m shell -a "sudo -u postgres psql -c '\du' -c '\l'"
```

---

## Итоговый плейбук site.yml

```yaml
---
- name: Configure Load Balancer
  hosts: balancers
  become: yes
  vars:
    # Домен: https://nginx.org | Путь: /keys/nginx_signing.key
    nginx_gpg_key_url: "https://nginx.org/keys/nginx_signing.key"
    # Домен: http://nginx.org | Путь: /packages/ubuntu
    nginx_repo_url: "http://nginx.org/packages/ubuntu"

  tasks:
    - name: Ensure keyrings directory exists
      ansible.builtin.file:
        path: /etc/apt/keyrings
        state: directory
        mode: '0755'

    - name: Download Nginx GPG key
      ansible.builtin.get_url:
        url: "{{ nginx_gpg_key_url }}"
        dest: /etc/apt/keyrings/nginx_signing.asc
        mode: '0644'

    - name: Add official Nginx repository
      ansible.builtin.apt_repository:
        repo: "deb [signed-by=/etc/apt/keyrings/nginx_signing.asc] {{ nginx_repo_url }} {{ ansible_distribution_release }} nginx"
        filename: nginx
        state: present

    - name: Install pinned version of Nginx
      ansible.builtin.apt:
        name: "nginx=1.26.*"
        state: present
        update_cache: yes
        cache_valid_time: 3600

    - name: Create systemd drop-in directory for Nginx
      ansible.builtin.file:
        path: /etc/systemd/system/nginx.service.d
        state: directory
        mode: '0755'

    - name: Configure LimitNOFILE for Nginx
      ansible.builtin.copy:
        dest: /etc/systemd/system/nginx.service.d/override.conf
        content: |
          [Service]
          LimitNOFILE=65536
        mode: '0644'
      notify: Reload systemd and restart Nginx

    - name: Customize Nginx index.html
      ansible.builtin.copy:
        dest: /usr/share/nginx/html/index.html
        content: "Phoenix Load Balancer: {{ ansible_hostname }}\n"
        mode: '0644'

  handlers:
    - name: Reload systemd and restart Nginx
      ansible.builtin.systemd:
        name: nginx
        daemon_reload: yes
        state: restarted

- name: Configure Database Server
  hosts: dbservers
  become: yes
  vars:
    # Домен: https://postgresql.org | Путь: /media/keys/ACCC4CF8.asc
    pgdg_gpg_key_url: "https://postgresql.org/media/keys/ACCC4CF8.asc"
    # Домен: http://postgresql.org | Путь: /pub/repos/apt
    pgdg_repo_url: "http://postgresql.org/pub/repos/apt"

  tasks:
    - name: Install PostgreSQL prerequisites
      ansible.builtin.apt:
        name:
          - curl
          - ca-certificates
          - gnupg
          - acl
        state: present
        update_cache: yes
        cache_valid_time: 3600

    - name: Download PGDG GPG key
      ansible.builtin.get_url:
        url: "{{ pgdg_gpg_key_url }}"
        dest: /etc/apt/keyrings/postgresql.asc
        mode: '0644'

    - name: Add PGDG repository
      ansible.builtin.apt_repository:
        repo: "deb [signed-by=/etc/apt/keyrings/postgresql.asc] {{ pgdg_repo_url }} {{ ansible_distribution_release }}-pgdg main"
        filename: pgdg
        state: present

    - name: Install PostgreSQL 14
      ansible.builtin.apt:
        name:
          - postgresql-14
          - postgresql-client-14
        state: present

    - name: Install python3-psycopg2 adapter
      ansible.builtin.apt:
        name: python3-psycopg2
        state: present

    - name: Configure PostgreSQL to listen on all interfaces
      ansible.builtin.lineinfile:
        path: /etc/postgresql/14/main/postgresql.conf
        regexp: '^#?listen_addresses\s*='
        line: "listen_addresses = '*'"
        state: present
      notify: Restart PostgreSQL

    - name: Allow remote connections in pg_hba.conf
      ansible.builtin.lineinfile:
        path: /etc/postgresql/14/main/pg_hba.conf
        regexp: '^host\s+phoenix_db\s+phoenix_user\s+0\.0\.0\.0/0'
        line: "host    phoenix_db      phoenix_user    0.0.0.0/0               scram-sha-256"
        state: present
      notify: Restart PostgreSQL

    - name: Ensure PostgreSQL service is started and enabled
      ansible.builtin.systemd:
        name: postgresql
        state: started
        enabled: yes

    - name: Create database phoenix_db
      community.postgresql.postgresql_db:
        name: phoenix_db
        state: present
      become: yes
      become_user: postgres

    - name: Create user phoenix_user with privileges on phoenix_db
      community.postgresql.postgresql_user:
        name: phoenix_user
        password: secure_pass
        db: phoenix_db
        priv: ALL
        state: present
      become: yes
      become_user: postgres

  handlers:
    - name: Restart PostgreSQL
      ansible.builtin.systemd:
        name: postgresql
        state: restarted
```

---

## Проверка критериев приемки (Definition of Done)

1. **Запуск и проверка идемпотентности (повторный запуск должен дать `changed=0`):**
```bash
ansible-playbook site.yml
ansible-playbook site.yml
```

2. **Проверка на `vm-lb` (версия Nginx, лимит дескрипторов `65536` и ответ HTTP):**
```bash
ansible balancers -m shell -a 'nginx -v && cat /proc/$(pgrep -f "nginx: master")/limits | grep "Max open files" && curl -s http://localhost'
```

3. **Проверка на `vm-db` (прослушивание порта `5432` на `0.0.0.0`):**
```bash
ansible dbservers -m shell -a "ss -tulpn | grep 5432"
```

4. **Проверка удалённого подключения к БД с другой машины (например, с `vm-lb` или `ansibleRoot`):**
```bash
psql -h <IP_VM_DB> -U phoenix_user -d phoenix_db -W
```

**Пример использования:**
```bash
ansible-playbook site.yml --syntax-check
```
