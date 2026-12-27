# Практикум: Task 5 — Динамическая конфигурация и Оркестрация (Templates & Advanced Logic)

## Оглавление
- [Задание 5.1: Подготовка механизма статусов (Custom Facts)](#задание-51-подготовка-механизма-статусов-custom-facts)
- [Задание 5.2: Шаблон-монстр (Jinja2 Logic)](#задание-52-шаблон-монстр-jinja2-logic)
- [Задание 5.3: Защита от дурака (Validate & Handlers)](#задание-53-защита-от-дурака-validate--handlers)
- [Задание 5.4: Проверка боем (Оркестрация)](#задание-54-проверка-боем-оркестрация)
- [Итоговые файлы (templates/nginx.conf.j2 и site.yml)](#итоговые-файлы-templatesnginxconfj2-и-siteyml)
- [Проверка критериев приемки (Definition of Done)](#проверка-критериев-приемки-definition-of-done)

---

## Задание 5.1: Подготовка механизма статусов (Custom Facts)

Создаём на серверах приложений (`appservers`) каталог локальных фактов `/etc/ansible/facts.d`, записываем файл-флаг `phoenix.fact` с поддержкой переопределения статуса через `-e "target_state=..."` и перечитываем факты модулем `setup`.

```yaml
    - name: Create custom facts directory
      ansible.builtin.file:
        path: /etc/ansible/facts.d
        state: directory
        mode: '0755'

    - name: Write phoenix.fact status file
      ansible.builtin.copy:
        dest: "/etc/ansible/facts.d/{{ project_name | lower }}.fact"
        mode: '0644'
        content: |
          {"status": "{{ target_state | default(ansible_local.phoenix.status | default('active')) }}"}

    - name: Reload local facts
      ansible.builtin.setup:
        filter:
          - ansible_local
```

* `path: /etc/ansible/facts.d` — системный каталог на управляемом узле, из которого модуль `setup` автоматически парсит все файлы с расширением `.fact` (в формате JSON или INI) в словарь `ansible_local`.
* `{{ target_state | default(ansible_local.phoenix.status | default('active')) }}` — трёхступенчатая цепочка приоритетов:
  1. Если при запуске передан флаг `-e "target_state=drain"`, берётся значение `target_state`.
  2. Если `-e` не передан, но файл `phoenix.fact` уже существует на диске, сохраняется его текущее значение `ansible_local.phoenix.status`.
  3. При первом запуске на чистом сервере подставляется `'active'`.
* `ansible.builtin.setup` с параметром `filter: ansible_local` — принудительно перечитывает только ветку кастомных фактов в оперативную память Ansible в рамках текущего прогона плейбука.

**Подводные камни и нюансы:**
* Без явного вызова `setup` после модуля `copy` в памяти Ansible остаётся старое значение факта, собранное в начале Play (на этапе `Gathering Facts`), из-за чего следующий Play (`balancers`) не увидит изменение статуса за один прогон.
* Чтобы в следующем сценарии балансировщик мог прочитать факты `appservers`, Play для `appservers` обязан располагаться в `site.yml` **выше** Play для `balancers`.

**Пример использования:**
```bash
ansible appservers -m setup -a "filter=ansible_local"
```

---

## Задание 5.2: Шаблон-монстр (Jinja2 Logic)

Создаём в корне проекта папку `templates/` и шаблон `templates/nginx.conf.j2`, который динамически формирует секцию `upstream backend` только из серверов со статусом `"active"`.

```nginx
    upstream backend {
        {% for host in groups['appservers'] %}
        {% if hostvars[host]['ansible_local'] is defined
              and hostvars[host]['ansible_local']['phoenix'] is defined
              and hostvars[host]['ansible_local']['phoenix']['status'] == 'active' %}
        server {{ hostvars[host]['ansible_host'] }}:80;
        {% endif %}
        {% endfor %}
        server 127.0.0.1:8080 down;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
        }
    }
```

* `{% for host in groups['appservers'] %}` ... `{% endfor %}` — управляющий цикл Jinja2, перебирающий все хосты из группы `appservers`.
* `hostvars[host]['ansible_local'] is defined and hostvars[host]['ansible_local']['phoenix'] is defined` — защитная проверка (Defensive Coding): ленивое вычисление условия слева направо предотвращает ошибку `undefined variable`, если на одном из серверов ещё не создан файл `phoenix.fact`.
* `hostvars[host]['ansible_local']['phoenix']['status'] == 'active'` — фильтрация узлов: в ротацию попадают только серверы в рабочем статусе `'active'`.
* `{{ hostvars[host]['ansible_host'] }}` — извлечение внутреннего IP-адреса сервера приложений, заданного в файле инвентаря `./hosts`.
* `server 127.0.0.1:8080 down;` — резервная заглушка с флагом `down` (трафик на неё не отправляется, но при выводе всех `appservers` в `drain` блок `upstream` не остаётся пустым и проверка `nginx -t` не падает).

**Подводные камни и нюансы:**
* В базовом `/etc/nginx/nginx.conf` внутри блока `http { ... }` стандартные директивы `include /etc/nginx/conf.d/*.conf;` и `include /etc/nginx/sites-enabled/*;` нужно убрать из шаблона, чтобы дефолтный виртуальный хост не занимал 80-й порт.
* Шаблоны в Ansible по умолчанию размещаются в каталоге `./templates` рядом с плейбуком, поэтому в параметре `src:` модуля `template` указывается короткое имя `nginx.conf.j2`.

**Пример использования:**
```bash
ansible balancers -m command -a "grep -A 6 'upstream backend' /etc/nginx/nginx.conf"
```

---

## Задание 5.3: Защита от дурака (Validate & Handlers)

Настраиваем деплой шаблона `nginx.conf.j2` в `/etc/nginx/nginx.conf` с предварительной проверкой синтаксиса через временный файл (`validate: nginx -t -c %s`) и мягкой перезагрузкой конфигурации через хендлер `Reload Nginx`.

```yaml
    - name: Deploy dynamic Nginx configuration from template
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        mode: '0644'
        validate: nginx -t -c %s
      notify: Reload Nginx
```

Секция обработчика в Play для `balancers`:

```yaml
  handlers:
    - name: Reload Nginx
      ansible.builtin.systemd:
        name: nginx
        state: reloaded
```

* `ansible.builtin.template` — модуль рендеринга Jinja2-шаблонов (`src` — файл в папке `templates/`, `dest` — целевой путь на сервере).
* `validate: nginx -t -c %s` — перед заменой рабочего `/etc/nginx/nginx.conf` Ansible сохраняет сгенерированный конфиг во временный файл `%s` и запускает проверку `nginx -t -c <путь_к_временному_файлу>`. При любой синтаксической ошибке задача падает, а рабочий конфиг на диске остаётся нетронутым.
* `notify: Reload Nginx` — вызывает хендлер только при реальном изменении файла.
* `state: reloaded` — отправляет сигнал перечитывания конфигурации (`SIGHUP`) без остановки процесса и разрыва текущих клиентских соединений.

**Подводные камни и нюансы:**
* Не путайте заголовок хендлера (`- name: Reload Nginx`, который должен посимвольно совпадать со строкой в `notify:`) и параметр `name: nginx` внутри модуля `systemd` (имя системного юнита в Linux).
* При проверке командой `nginx -t -c %s` тестируемый файл выступает в роли главного конфига Nginx, поэтому он должен содержать корневые секции `events { ... }` и `http { ... }`.

**Пример использования:**
```bash
ansible balancers -m command -a "nginx -t"
```

---

## Задание 5.4: Проверка боем (Оркестрация)

Проверяем полный цикл управления трафиком без ручной правки инвентаря: перевод узла в режим обслуживания (`drain`), автоматическое исключение его IP из `nginx.conf` и возврат в строй (`active`).

```bash
# 1. Прогон в рабочем режиме (IP 192.168.56.103 появляется в upstream backend)
ansible-playbook site.yml
ansible balancers -m command -a "grep -A 6 'upstream backend' /etc/nginx/nginx.conf"

# 2. Перевод AppServer в режим обслуживания (drain) через Ad-Hoc или флаг -e
ansible appservers -m copy -a "content='{\"status\":\"drain\"}' dest=/etc/ansible/facts.d/phoenix.fact"

# 3. Повторный прогон site.yml (Ansible считывает новый факт, убирает IP из конфига и делает Reload Nginx)
ansible-playbook site.yml
ansible balancers -m command -a "grep -A 6 'upstream backend' /etc/nginx/nginx.conf"

# 4. Возврат сервера в рабочий режим (active)
ansible-playbook site.yml -e "target_state=active"
```

* `-e "target_state=active"` (`--extra-vars`) — передача переменной через командную строку (имеет наивысший приоритет в Ansible и переопределяет текущее состояние в `phoenix.fact`).
* `ansible appservers -m copy -a "..."` — прямая перезапись файла факта на целевом сервере для имитации внешнего перевода узла в обслуживание.

**Подводные камни и нюансы:**
* Перед запуском `ansible-playbook` всегда проверяйте, что и `site.yml`, и `templates/nginx.conf.j2` сохранены на диск (`Ctrl + K, S` в VS Code), иначе Ansible применит старую версию файла без ошибок и без изменений (`changed=0`).

**Пример использования:**
```bash
ansible-playbook site.yml -e "target_state=drain" --diff
```
---

## Итоговые файлы (templates/nginx.conf.j2 и site.yml)

**Файл `templates/nginx.conf.j2`:**
```nginx
user www-data;
worker_processes auto;
worker_cpu_affinity auto;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log;
include /etc/nginx/modules-enabled/*.conf;

events {
    worker_connections 768;
}

http {
    sendfile on;
    tcp_nopush on;
    types_hash_max_size 2048;
    server_tokens build;

    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;

    access_log /var/log/nginx/access.log;
    gzip on;

    upstream backend {
        {% for host in groups['appservers'] %}
        {% if hostvars[host]['ansible_local'] is defined
              and hostvars[host]['ansible_local']['phoenix'] is defined
              and hostvars[host]['ansible_local']['phoenix']['status'] == 'active' %}
        server {{ hostvars[host]['ansible_host'] }}:80;
        {% endif %}
        {% endfor %}
        server 127.0.0.1:8080 down;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
        }
    }
}
```

**Итоговый плейбук `site.yml`:**
```yaml
---
- name: Common configuration for all nodes
  hosts: all
  become: true

  tasks:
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

    - name: Copy MOTD
      ansible.builtin.copy:
        dest: /etc/motd
        content: "Welcome to {{ project_name }} Infrastructure\n"
        mode: '0644'

- name: Database configuration
  hosts: dbservers
  become: true

  tasks:
    - name: Install prerequisite packages
      ansible.builtin.apt:
        name:
          - curl
          - ca-certificates
          - gnupg
          - acl
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Create keyrings directory
      ansible.builtin.file:
        path: /etc/apt/keyrings
        state: directory
        mode: '0755'

    - name: Download GPG key
      ansible.builtin.get_url:
        url: https://postgresql.org
        dest: /etc/apt/keyrings/postgresql.asc
        mode: '0644'

    - name: Add repository
      ansible.builtin.apt_repository:
        repo: "deb http://ubuntu.com noble main"
        filename: pgdg
        state: present

    - name: Install database
      ansible.builtin.apt:
        name:
          - "postgresql-{{ db_version }}"
          - "postgresql-client-{{ db_version }}"
        state: present

    - name: Install python3-psycopg2
      ansible.builtin.apt:
        name: python3-psycopg2
        state: present

    - name: Configure network
      ansible.builtin.lineinfile:
        path: "/etc/postgresql/{{ db_version }}/main/postgresql.conf"
        regexp: '^#?listen_addresses\s*='
        line: "listen_addresses = '*'"
        state: present
      notify: Restart PostgreSQL

    - name: Allow remote connection
      ansible.builtin.lineinfile:
        path: "/etc/postgresql/{{ db_version }}/main/pg_hba.conf"
        regexp: '^host\s+phoenix_db\s+phoenix_user\s+0\.0\.0\.0/0'
        line: "host    {{ db_name }}      {{ db_user }}    0.0.0.0/0               scram-sha-256"
        state: present
      notify: Restart PostgreSQL

    - name: Ensure PostgreSQL is started and enabled
      ansible.builtin.systemd:
        name: postgresql
        state: started
        enabled: true

    - name: Create db
      community.postgresql.postgresql_db:
        name: "{{ db_name }}"
        state: present
      become: true
      become_user: postgres

    - name: Create user phoenix_user
      community.postgresql.postgresql_user:
        name: "{{ db_user }}"
        password: secure_pass
        state: present
      become: true
      become_user: postgres

    - name: Grant all privileges on phoenix_db to phoenix_user
      community.postgresql.postgresql_privs:
        database: "{{ db_name }}"
        roles: "{{ db_user }}"
        type: database
        privs: ALL
        state: present
      become: true
      become_user: postgres

  handlers:
    - name: Restart PostgreSQL
      ansible.builtin.systemd:
        name: postgresql
        state: restarted

- name: Application server configuration and custom facts
  hosts: appservers
  become: true

  tasks:
    - name: Create application configuration directory
      ansible.builtin.file:
        path: "/etc/{{ project_name | lower }}"
        state: directory
        mode: '0755'

    - name: Create database connection configuration file
      ansible.builtin.copy:
        dest: "/etc/{{ project_name | lower }}/db_connection.conf"
        content: |
          DB_HOST={{ hostvars[groups['dbservers'][0]]['ansible_all_ipv4_addresses'][0] }}
          DB_PORT=5432
          DB_NAME={{ hostvars[groups['dbservers'][0]]['db_name'] }}
        mode: '0644'

    - name: Create microservice system users
      ansible.builtin.user:
        name: "{{ item.name }}"
        uid: "{{ item.id }}"
        create_home: true
        shell: "{{ item.shell }}"
      loop: "{{ phoenix_services }}"

    - name: Create custom facts directory
      ansible.builtin.file:
        path: /etc/ansible/facts.d
        state: directory
        mode: '0755'

    - name: Write phoenix.fact status file
      ansible.builtin.copy:
        dest: "/etc/ansible/facts.d/{{ project_name | lower }}.fact"
        content: |
          {"status": "{{ target_state | default(ansible_local.phoenix.status | default('active')) }}"}
        mode: '0644'

    - name: Reload local facts
      ansible.builtin.setup:
        filter:
          - ansible_local

- name: Load balancer configuration
  hosts: balancers
  become: true

  tasks:
    - name: Make directory for GPG-key
      ansible.builtin.file:
        path: /etc/apt/keyrings
        state: directory
        mode: '0755'

    - name: Add GPG-key of repository
      ansible.builtin.get_url:
        url: https://nginx.org
        dest: /etc/apt/keyrings/nginx.asc
        mode: '0644'

    - name: Setup official Nginx repository
      ansible.builtin.apt_repository:
        repo: "deb [signed-by=/etc/apt/keyrings/nginx.asc] http://nginx.org {{ ansible_distribution_release }} nginx"
        state: present
        filename: nginx

    - name: Install pinned version of Nginx
      ansible.builtin.apt:
        name: "nginx={{ nginx_version }}"
        state: present
        update_cache: true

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
        enabled: true

    - name: Customize index.html
      ansible.builtin.copy:
        dest: /usr/share/nginx/html/index.html
        content: "{{ project_name }} Load Balancer: {{ ansible_hostname }}\n"
        mode: '0644'

    - name: Deploy dynamic Nginx configuration from template
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        mode: '0644'
        validate: nginx -t -c %s
      notify: Reload Nginx

  handlers:
    - name: Reload systemd and restart Nginx
      ansible.builtin.systemd:
        name: nginx
        state: restarted
        daemon_reload: true

    - name: Reload Nginx
      ansible.builtin.systemd:
        name: nginx
        state: reloaded
```

---

## Проверка критериев приемки (Definition of Done)

1. **Проверка цикла `{% for host in groups['appservers'] %}` и фильтрации по статусу `'active'`:**
```bash
ansible-playbook site.yml -e "target_state=active"
ansible balancers -m command -a "grep -A 6 'upstream backend' /etc/nginx/nginx.conf"
```

2. **Проверка перевода узла в `drain` (исключение IP из конфига и `Reload Nginx`):**
```bash
ansible-playbook site.yml -e "target_state=drain"
ansible balancers -m command -a "grep -A 6 'upstream backend' /etc/nginx/nginx.conf"
```

3. **Проверка защиты от `undefined variable` (Defensive Coding):**
Наличие цепочки `is defined` в `templates/nginx.conf.j2` гарантирует пропуск хостов без `/etc/ansible/facts.d/phoenix.fact` без падения рендеринга.

4. **Проверка защиты от невалидного синтаксиса Nginx (`validate: nginx -t -c %s`):**
При добавлении некорректной директивы в `templates/nginx.conf.j2` запуск `ansible-playbook site.yml` завершается ошибкой на задаче `template`, а действующий `/etc/nginx/nginx.conf` на `LoadBalancer` остаётся без изменений и проходит `nginx -t`.

**Пример использования:**
```bash
ansible-playbook site.yml --syntax-check && ansible-playbook site.yml -e "target_state=active"
```
