# Практикум: Task 4 — Абстракция данных (Variables, Loops, Facts & Magic Variables)

## Оглавление
- [Подготовка структуры каталогов](#подготовка-структуры-каталогов)
- [Задание 4.1: Рефакторинг (Dry Run)](#задание-41-рефакторинг-dry-run)
- [Задание 4.2: Динамическое обнаружение (Magic Variables)](#задание-42-динамическое-обнаружение-magic-variables)
- [Задание 4.3: Циклы и Сложные структуры данных](#задание-43-циклы-и-сложные-структуры-данных)
- [Задание 4.4: Условная логика (Conditionals)](#задание-44-условная-логика-conditionals)
- [Итоговый плейбук site.yml](#итоговый-плейбук-siteyml)
- [Проверка критериев приемки (Definition of Done)](#проверка-критериев-приемки-definition-of-done)

---

## Подготовка структуры каталогов

Создаём в корне проекта `~/ansible-project` директорию `group_vars/` и файлы переменных для групп инвентаря.

```bash
cd ~/ansible-project
mkdir -p group_vars
touch group_vars/all.yml group_vars/dbservers.yml group_vars/balancers.yml group_vars/appservers.yml
```

* `mkdir -p group_vars` — создаёт каталог `group_vars`, в котором Ansible автоматически ищет файлы переменных с именами, совпадающими с именами групп в `./hosts` (флаг `-p` подавляет ошибку, если каталог уже существует).
* `group_vars/all.yml` — специальный файл, переменные из которого доступны **всем** хостам и сценариям инвентаря.
* `group_vars/<group>.yml` — файлы переменных для конкретных групп (`balancers`, `dbservers`, `appservers`).

**Подводные камни и нюансы:**
* Имена файлов в `group_vars/` обязаны посимвольно совпадать с названиями групп в файле `./hosts` (например, `balancers.yml` для группы `[balancers]`).
* При работе через VS Code Remote-SSH открывайте строго директорию проекта (`/home/amp/ansible-project`), а не родительский `/home`, иначе индексатор файлов (`rg` / `fileWatcher`) перегрузит виртуальный дисковый контроллер VirtualBox (IOPS) и вызовет обрыв SSH-соединения.

**Пример использования:**
```bash
ansible-inventory --list --yaml
```

---

## Задание 4.1: Рефакторинг (Dry Run)

Выносим захардкоженные версии пакетов, лимиты, имена БД/пользователя и имя проекта из `site.yml` в соответствующие файлы `group_vars/`.

**Файл `group_vars/all.yml`:**
```yaml
project_name: "Phoenix"
```

**Файл `group_vars/balancers.yml`:**
```yaml
nginx_version: "1.28.3*"
limit_no_file: 65536
```

**Файл `group_vars/dbservers.yml`:**
```yaml
db_name: phoenix_db
db_user: phoenix_user
db_version: 14
```

* `project_name` — общая переменная проекта, используемая в `/etc/motd`, `index.html` и путях конфигураций (в нижнем регистре через фильтр Jinja2 `{{ project_name | lower }}`).
* `nginx_version` и `db_version` — хранят чистые значения версий без префиксов имён пакетов (`nginx=`, `postgresql-`), чтобы в `site.yml` не оставалось захардкоженных номеров версий.

**Подводные камни и нюансы:**
* **Правило кавычек в YAML:** если значение параметра в `site.yml` начинается сразу с фигурных скобок (например, `name: "{{ db_name }}"`), его обязательно нужно брать в двойные кавычки, иначе парсер YAML примет `{` за начало встроенного JSON-словаря и выдаст `Syntax Error`. Если строка начинается с обычного символа (например, `/etc/postgresql/{{ db_version }}/main/...`), кавычки не нужны.
* **Совпадение имён переменных и хендлеров:** имя в `notify:` должно посимвольно совпадать с именем в `handlers:` (не используйте в `notify` переменные, если в самом `handlers:` написано статическое имя вроде `Restart PostgreSQL`).
* **Сохранение файлов:** при работе в VS Code проверяйте отсутствие белой точки на вкладке файла (`Ctrl + K, S` — Save All) перед запуском плейбука.
* Для проверки без применения изменений используется режим симуляции `--check --diff`.

**Пример использования:**
```bash
ansible-playbook site.yml --syntax-check && ansible-playbook site.yml --check --diff
```

---

## Задание 4.2: Динамическое обнаружение (Magic Variables)

Настраиваем сценарий для `appservers`, который динамически получает внутренний IP-адрес сервера БД и имя базы данных через магические переменные `groups` и `hostvars`.

```yaml
- name: Configure Application Server
  hosts: appservers
  become: yes

  tasks:
    - name: Create application configuration directory
      ansible.builtin.file:
        path: "/etc/{{ project_name | lower }}"
        state: directory
        mode: '0755'

    - name: Create database connection configuration file
      ansible.builtin.copy:
        dest: "/etc/{{ project_name | lower }}/db_connection.conf"
        mode: '0644'
        content: |
          DB_HOST={{ hostvars[groups['dbservers'][0]]['ansible_all_ipv4_addresses'][0] }}
          DB_PORT=5432
          DB_NAME={{ hostvars[groups['dbservers'][0]]['db_name'] }}
```

* `groups['dbservers'][0]` — обращение к списку хостов в группе `dbservers` из встроенного словаря `groups`; индекс `[0]` возвращает имя первого хоста в этой группе.
* `hostvars[...]` — встроенный словарь всех переменных и фактов любого хоста инвентаря, позволяющий на узле `appservers` прочитать данные узла `dbservers`.
* `['ansible_all_ipv4_addresses'][0]` — извлечение внутреннего IPv4-адреса сети Host-Only (`192.168.x.x`) из списка всех IP-адресов машины БД.
* `['db_name']` — чтение переменной `db_name` (`phoenix_db`), определённой в `group_vars/dbservers.yml` для узла БД.
* `content: |` — многострочный блок YAML, сохраняющий переносы строк без необходимости писать `\n`.

**Подводные камни и нюансы:**
* **NAT vs Host-Only в VirtualBox:** факт `ansible_default_ipv4['address']` в VirtualBox часто возвращает NAT-адрес (`10.0.2.15`), по которому виртуальные машины не видят друг друга. Внутренний адрес сети Host-Only (`192.168.x.x`) нужно проверять через `ansible dbservers -m setup -a "filter=ansible_*ipv4*"` и брать из `ansible_all_ipv4_addresses`.
* **Порядок выполнения сценариев:** чтобы `hostvars` содержали факты о `dbservers`, сценарий для `dbservers` должен располагаться в `site.yml` **выше** сценария для `appservers` (либо в начале плейбука должен быть собран факт с `all`).
* **Лишние кавычки внутри `content: |`:** внутри многострочного блока с `|` не нужно оборачивать текст в двойные кавычки — иначе они буквально запишутся в итоговый `.conf`-файл.
* Директория `/etc/phoenix` должна быть создана модулем `file` (`state: directory`) до вызова модуля `copy`.

**Пример использования:**
```bash
ansible dbservers -m setup -a "filter=ansible_all_ipv4_addresses"
```

---

## Задание 4.3: Циклы и Сложные структуры данных

Описываем список словарей с параметрами микросервисных пользователей в `group_vars/appservers.yml` и создаём их одним таском через цикл `loop`.

**Файл `group_vars/appservers.yml`:**
```yaml
phoenix_services:
  - name: phoenix-auth
    id: 3001
    shell: /bin/false
  - name: phoenix-core
    id: 3002
    shell: /bin/bash
  - name: phoenix-worker
    id: 3003
    shell: /bin/sh
```

**Таск в Play для `appservers`:**
```yaml
    - name: Create microservice system users
      ansible.builtin.user:
        name: "{{ item.name }}"
        uid: "{{ item.id }}"
        shell: "{{ item.shell }}"
        create_home: yes
        state: present
      loop: "{{ phoenix_services }}"
```

* `loop: "{{ phoenix_services }}"` — запускает модуль `ansible.builtin.user` последовательно для каждого элемента списка `phoenix_services`.
* `item` — встроенная переменная итерации, содержащая текущий словарь из списка; доступ к полям выполняется через точку (`item.name`, `item.id`, `item.shell`).
* `ansible.builtin.user` — идемпотентный модуль управления учётными записями Linux (`uid` задаёт числовой ID пользователя, `shell` — командную оболочку, `create_home: yes` — создание домашнего каталога, `state: present` — гарантия наличия пользователя).

**Подводные камни и нюансы:**
* Для создания пользователей вместо `command: useradd ...` всегда используется модуль `user`, так как `useradd` при повторном прогоне плейбука упадёт с ошибкой о том, что пользователь уже существует.
* Следите за отсутствием лишних пробелов внутри кавычек при передаче числовых значений вроде `uid: "{{ item.id }}"`.
* Быстро посмотреть все параметры модуля и готовые примеры без прокрутки можно через `ansible-doc -s user` (или `Shift + G` внутри `ansible-doc user` для перехода к секции `EXAMPLES:`).

**Пример использования:**
```bash
ansible appservers -m command -a "getent passwd" | grep phoenix
```

---

## Задание 4.4: Условная логика (Conditionals)

Реализуем установку пакета `net-tools` с проверкой семейства операционной системы через факт `ansible_os_family` и директиву `when`.

```yaml
    - name: Install net-tools on Debian family
      ansible.builtin.apt:
        name: net-tools
        state: present
      when: ansible_os_family == "Debian"

    - name: Install net-tools on RedHat family
      ansible.builtin.dnf:
        name: net-tools
        state: present
      when: ansible_os_family == "RedHat"
```

* `when:` — директива условного выполнения задачи, которая указывается на одном уровне отступа с `name:` и модулем.
* `ansible_os_family` — автоматически собираемый факт Ansible, содержащий семейство ОС (`"Debian"` для Ubuntu/Debian, `"RedHat"` для CentOS/Rocky/RHEL).
* `ansible.builtin.apt` / `ansible.builtin.dnf` — модули управления пакетами для соответствующих семейств ОС.

**Подводные камни и нюансы:**
* Внутри выражения `when:` двойные фигурные скобки `{{ ... }}` **не ставятся** — Ansible автоматически вычисляет выражение как Jinja2. Строковые литералы справа от `==` берутся в кавычки (`"Debian"`, `"RedHat"`).
* На хостах Ubuntu таск с условием `ansible_os_family == "RedHat"` не падает, а завершается со статусом `skipped` (пропущено).

**Пример использования:**
```bash
ansible all -m setup -a "filter=ansible_os_family"
```

---

## Итоговый плейбук site.yml

```yaml
---
- name: Common configuration for all nodes
  hosts: all
  become: yes

  tasks:
    - name: Copy MOTD
      ansible.builtin.copy:
        dest: /etc/motd
        content: "Welcome to {{ project_name }} Infrastructure\n"
        mode: '0644'

    - name: Install net-tools on Debian family
      ansible.builtin.apt:
        name: net-tools
        state: present
      when: ansible_os_family == "Debian"

    - name: Install net-tools on RedHat family
      ansible.builtin.dnf:
        name: net-tools
        state: present
      when: ansible_os_family == "RedHat"

- name: Load balancer configuration
  hosts: balancers
  become: yes

  tasks:
    - name: Make directory for GPG-key
      ansible.builtin.file:
        path: /etc/apt/keyrings
        state: directory
        mode: '0755'

    - name: Add GPG-key of repository
      ansible.builtin.get_url:
        url: https://nginx.org/keys/nginx_signing.key
        dest: /etc/apt/keyrings/nginx.asc
        mode: '0644'

    - name: Setup official Nginx repository
      ansible.builtin.apt_repository:
        repo: "deb [signed-by=/etc/apt/keyrings/nginx.asc] http://nginx.org/packages/ubuntu {{ ansible_distribution_release }} nginx"
        state: present
        filename: nginx

    - name: Install pinned version of Nginx
      ansible.builtin.apt:
        name: "nginx={{ nginx_version }}"
        state: present
        update_cache: yes
        cache_valid_time: 3600

    - name: Create systemd drop-in directory for Nginx
      ansible.builtin.file:
        path: /etc/systemd/system/nginx.service.d
        state: directory
        mode: '0755'

    - name: Override limit of open files for Nginx
      ansible.builtin.copy:
        dest: /etc/systemd/system/nginx.service.d/override.conf
        content: |
          [Service]
          LimitNOFILE={{ limit_no_file }}
        mode: '0644'
      notify: Reload systemd and restart Nginx

    - name: Ensure Nginx is started and enabled
      ansible.builtin.systemd:
        name: nginx
        state: started
        enabled: yes

    - name: Customize index.html
      ansible.builtin.copy:
        dest: /usr/share/nginx/html/index.html
        content: "{{ project_name }} Load Balancer: {{ ansible_hostname }}\n"
        mode: '0644'

  handlers:
    - name: Reload systemd and restart Nginx
      ansible.builtin.systemd:
        name: nginx
        state: restarted
        daemon_reload: yes

- name: Database configuration
  hosts: dbservers
  become: yes

  tasks:
    - name: Install prerequisite packages
      ansible.builtin.apt:
        name:
          - curl
          - ca-certificates
          - gnupg
          - acl
        state: present
        update_cache: yes
        cache_valid_time: 3600

    - name: Create keyrings directory
      ansible.builtin.file:
        path: /etc/apt/keyrings
        state: directory
        mode: '0755'

    - name: Download PostgreSQL GPG key
      ansible.builtin.get_url:
        url: https://www.postgresql.org/media/keys/ACCC4CF8.asc
        dest: /etc/apt/keyrings/postgresql.asc
        mode: '0644'

    - name: Add PostgreSQL repository
      ansible.builtin.apt_repository:
        repo: "deb [signed-by=/etc/apt/keyrings/postgresql.asc] http://apt.postgresql.org/pub/repos/apt noble-pgdg main"
        filename: pgdg
        state: present

    - name: Add Ubuntu noble main repo for libicu74 compatibility
      ansible.builtin.apt_repository:
        repo: "deb http://archive.ubuntu.com/ubuntu noble main"
        filename: ubuntu-noble-compat
        state: present

    - name: Install PostgreSQL server and client
      ansible.builtin.apt:
        name:
          - "postgresql-{{ db_version }}"
          - "postgresql-client-{{ db_version }}"
        state: present

    - name: Install python3-psycopg2
      ansible.builtin.apt:
        name: python3-psycopg2
        state: present

    - name: Configure network listen_addresses
      ansible.builtin.lineinfile:
        path: "/etc/postgresql/{{ db_version }}/main/postgresql.conf"
        regexp: '^#?listen_addresses\s*='
        line: "listen_addresses = '*'"
        state: present
      notify: Restart PostgreSQL

    - name: Allow remote connection in pg_hba.conf
      ansible.builtin.lineinfile:
        path: "/etc/postgresql/{{ db_version }}/main/pg_hba.conf"
        regexp: '^host\s+{{ db_name }}\s+{{ db_user }}\s+0\.0\.0\.0/0'
        line: "host    {{ db_name }}      {{ db_user }}    0.0.0.0/0               scram-sha-256"
        state: present
      notify: Restart PostgreSQL

    - name: Ensure PostgreSQL service is started and enabled
      ansible.builtin.systemd:
        name: postgresql
        state: started
        enabled: yes

    - name: Create database
      community.postgresql.postgresql_db:
        name: "{{ db_name }}"
        state: present
      become: yes
      become_user: postgres

    - name: Create database user
      community.postgresql.postgresql_user:
        name: "{{ db_user }}"
        password: secure_pass
        state: present
      become: yes
      become_user: postgres

    - name: Grant all privileges on database to user
      community.postgresql.postgresql_privs:
        login_db: "{{ db_name }}"
        roles: "{{ db_user }}"
        type: database
        privs: ALL
        state: present
      become: yes
      become_user: postgres

  handlers:
    - name: Restart PostgreSQL
      ansible.builtin.systemd:
        name: postgresql
        state: restarted

- name: Application server configuration
  hosts: appservers
  become: yes

  tasks:
    - name: Create application configuration directory
      ansible.builtin.file:
        path: "/etc/{{ project_name | lower }}"
        state: directory
        mode: '0755'

    - name: Create database connection configuration file
      ansible.builtin.copy:
        dest: "/etc/{{ project_name | lower }}/db_connection.conf"
        mode: '0644'
        content: |
          DB_HOST={{ hostvars[groups['dbservers'][0]]['ansible_all_ipv4_addresses'][0] }}
          DB_PORT=5432
          DB_NAME={{ hostvars[groups['dbservers'][0]]['db_name'] }}

    - name: Create microservice system users
      ansible.builtin.user:
        name: "{{ item.name }}"
        uid: "{{ item.id }}"
        shell: "{{ item.shell }}"
        create_home: yes
        state: present
      loop: "{{ phoenix_services }}"
```

---

## Проверка критериев приемки (Definition of Done)

1. **Проверка отсутствия захардкоженных IP и версий в `site.yml` и прогон идемпотентности:**
```bash
ansible-playbook site.yml
ansible-playbook site.yml
```

2. **Проверка файла `/etc/phoenix/db_connection.conf` на сервере приложений (`appservers`):**
```bash
ansible appservers -m command -a "cat /etc/phoenix/db_connection.conf"
```

3. **Проверка динамического обновления IP при изменении адреса `vm-db`:**
При смене IP-адреса или интерфейса узла в группе `dbservers` и повторном запуске `ansible-playbook site.yml` значение `DB_HOST` в `/etc/phoenix/db_connection.conf` обновляется автоматически.

4. **Проверка созданных пользователей микросервисов на `appservers`:**
```bash
ansible appservers -m command -a "getent passwd" | grep phoenix
```

**Пример использования:**
```bash
ansible-playbook site.yml --list-tasks
```
