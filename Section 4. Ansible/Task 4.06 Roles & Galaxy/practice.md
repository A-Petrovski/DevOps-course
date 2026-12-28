# Практикум: Task 6 — Структурирование и Переиспользование (Roles & Galaxy)

## Оглавление
- [Подготовка и Задание 6.1: Использование Community Roles (Galaxy)](#подготовка-и-задание-61-использование-community-roles-galaxy)
- [Задание 6.2: Рефакторинг Nginx (Создание своей роли)](#задание-62-рефакторинг-nginx-создание-своей-роли)
- [Задание 6.3: Роль Базы Данных и Зависимости (Dependencies)](#задание-63-роль-базы-данных-и-зависимости-dependencies)
- [Задание 6.4: Финальная сборка (site.yml — Clean Code)](#задание-64-финальная-сборка-siteyml--clean-code)
- [Проверка критериев приемки (Definition of Done)](#проверка-критериев-приемки-definition-of-done)

---

## Подготовка и Задание 6.1: Использование Community Roles (Galaxy)

Создаём каталог `roles/`, описываем внешнюю зависимость `geerlingguy.security` в `requirements.yml`, устанавливаем её локально в `./roles` и переопределяем параметры SSH в `group_vars/all.yml`, чтобы сохранить доступ к ВМ.

**Подготовка директории и `ansible.cfg`:**
```bash
mkdir -p roles
```

В секции `[defaults]` файла `ansible.cfg`:
```ini
roles_path = ./roles
```

**Файл `requirements.yml`:**
```yaml
---
roles:
  - name: geerlingguy.security
    src: https://github.com
    scm: git
```

**Установка роли и просмотр настроек по умолчанию:**
```bash
ansible-galaxy install -r requirements.yml -p ./roles
cat roles/geerlingguy.security/defaults/main.yml
```

**Переопределение в `group_vars/all.yml`:**
```yaml
project_name: "Phoenix"
security_ssh_password_authentication: "yes"
security_autoupdate_enabled: false
```

* `ansible-galaxy install` — встроенный менеджер ролей и коллекций Ansible.
* `-r requirements.yml` — путь к файлу со списком зависимостей.
* `-p ./roles` — установка ролей в локальный каталог `./roles` проекта вместо системного `~/.ansible/roles`.
* `src:` и `scm: git` — прямое скачивание роли из GitHub-репозитория (позволяет обойти временную недоступность `https://ansible.com`).
* `security_ssh_password_authentication: "yes"` — перекрывает значение `"no"` из `defaults/main.yml` роли, сохраняя возможность входа по паролю.

**Подводные камни и нюансы:**
* При недоступности портала `https://ansible.com` (ошибка 503) любая роль из экосистемы Galaxy устанавливается напрямую с GitHub через указание `src:` и `scm: git` в `requirements.yml`.
* Копировать весь файл `defaults/main.yml` в `group_vars/all.yml` не нужно — переносятся только те переменные, значения которых требуется изменить.

**Пример использования:**
```bash
ansible-galaxy role list
```

---

## Задание 6.2: Рефакторинг Nginx (Создание своей роли)

Генерируем скелет роли `phoenix_nginx`, переносим в неё задачи, оба хендлера и шаблон `nginx.conf.j2`, а порт прослушивания и путь к конфигу выносим в `defaults/main.yml`.

```bash
ansible-galaxy role init --init-path roles/ phoenix_nginx
```

**Файл `roles/phoenix_nginx/defaults/main.yml`:**
```yaml
---
nginx_listen_port: 80
nginx_conf_path: /etc/nginx/nginx.conf
```

**Фрагмент шаблона `roles/phoenix_nginx/templates/nginx.conf.j2`:**
```nginx
    server {
        listen {{ nginx_listen_port }};

        location / {
            proxy_pass http://backend;
        }
    }
```

**Файл `roles/phoenix_nginx/tasks/main.yml`:**
```yaml
---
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
    dest: "{{ nginx_conf_path }}"
    mode: '0644'
    validate: nginx -t -c %s
  notify: Reload Nginx
```

**Файл `roles/phoenix_nginx/handlers/main.yml`:**
```yaml
---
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

* `--init-path roles/` — указывает каталог, внутри которого `ansible-galaxy role init` создаёт каркас новой роли.
* `defaults/main.yml` — переменные роли по умолчанию с наименьшим приоритетом, доступные во всех задачах и шаблонах роли.
* `templates/nginx.conf.j2` — локальное хранилище шаблонов роли; в модуле `template` вызывается коротким именем `src: nginx.conf.j2`.

**Подводные камни и нюансы:**
* Внутри `tasks/main.yml` и `handlers/main.yml` заголовок Play (`hosts:`, `become:`) и ключевые слова `tasks:` / `handlers:` **не пишутся** — файлы начинаются сразу с `---` и списка элементов `- name:` с нулевым отступом.
* Для быстрой навигации между одноимёнными `main.yml` разных ролей в VS Code используйте хлебные крошки под вкладками или быстрый переход по части пути (`Ctrl + P` -> `nginx def`).

**Пример использования:**
```bash
ansible-playbook site.yml --syntax-check
```
---

## Задание 6.3: Роль Базы Данных и Зависимости (Dependencies)

Выносим настройку PostgreSQL в роль `phoenix_db` и подключаем к ней зависимость от роли синхронизации времени `geerlingguy.ntp` через `meta/main.yml`.

```bash
ansible-galaxy role init --init-path roles/ phoenix_db
```

**Обновлённый `requirements.yml`:**
```yaml
---
roles:
  - name: geerlingguy.security
    src: https://github.com
    scm: git

  - name: geerlingguy.ntp
    src: https://github.com
    scm: git
```

```bash
ansible-galaxy install -r requirements.yml -p ./roles
```

**Файл `roles/phoenix_db/meta/main.yml` (секция зависимостей):**
```yaml
dependencies:
  - role: geerlingguy.ntp
```

**Файл `roles/phoenix_db/tasks/main.yml`:**
```yaml
---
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

- name: Download PostgreSQL GPG key
  ansible.builtin.get_url:
    url: https://postgresql.org
    dest: /etc/apt/keyrings/postgresql.asc
    mode: '0644'

- name: Add PostgreSQL repository
  ansible.builtin.apt_repository:
    repo: "deb [signed-by=/etc/apt/keyrings/postgresql.asc] http://postgresql.org noble-pgdg main"
    filename: pgdg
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
    enabled: true

- name: Create database
  community.postgresql.postgresql_db:
    name: "{{ db_name }}"
    state: present
  become: true
  become_user: postgres

- name: Create database user
  community.postgresql.postgresql_user:
    name: "{{ db_user }}"
    password: secure_pass
    state: present
  become: true
  become_user: postgres

- name: Grant all privileges on database to user
  community.postgresql.postgresql_privs:
    login_db: "{{ db_name }}"
    roles: "{{ db_user }}"
    type: database
    privs: ALL
    state: present
  become: true
  become_user: postgres
```

**Файл `roles/phoenix_db/handlers/main.yml`:**
```yaml
---
- name: Restart PostgreSQL
  ansible.builtin.systemd:
    name: postgresql
    state: restarted
```

* `dependencies:` в `meta/main.yml` — список ролей, которые Ansible гарантированно выполнит **перед** запуском задач текущей роли, даже если они не указаны в `site.yml`.
* `- role: geerlingguy.ntp` — синтаксис указания зависимой роли в `meta/main.yml` (в отличие от `requirements.yml`, здесь используется ключ `role:`, а не `name:`).

**Подводные камни и нюансы:**
* При редактировании сгенерированного `meta/main.yml` необходимо удалить пустые скобки `[]` в строке `dependencies: []` перед добавлением списка `- role: ...`.

**Пример использования:**
```bash
ansible-playbook site.yml --limit dbservers
```

---

## Задание 6.4: Финальная сборка (site.yml — Clean Code)

Выносим оставшиеся общие задачи и конфигурацию серверов приложений в роли `phoenix_common` и `phoenix_app`, превращая `site.yml` в компактный оркестратор.

```bash
ansible-galaxy role init --init-path roles/ phoenix_common
ansible-galaxy role init --init-path roles/ phoenix_app
```

**Файл `roles/phoenix_common/tasks/main.yml`:**
```yaml
---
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
```

**Файл `roles/phoenix_app/tasks/main.yml`:**
```yaml
---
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
```

**Итоговый компактный `site.yml`:**
```yaml
---
- name: Base Setup
  hosts: all
  become: true
  roles:
    - geerlingguy.security
    - phoenix_common

- name: Database Servers
  hosts: dbservers
  become: true
  roles:
    - phoenix_db

- name: Application Servers
  hosts: appservers
  become: true
  roles:
    - phoenix_app

- name: Load Balancers
  hosts: balancers
  become: true
  roles:
    - role: phoenix_nginx
      vars:
        nginx_listen_port: 8080
```

* `roles:` — секция вызова ролей на уровне Play; имена ролей без параметров передаются строкой (`- phoenix_db`), а при переопределении переменных роли используется словарь с ключами `role:` и `vars:`.
* `vars: nginx_listen_port: 8080` — перекрывает значение по умолчанию (`80`) из `roles/phoenix_nginx/defaults/main.yml`.

**Подводные камни и нюансы:**
* Сценарий `Application Servers` (`phoenix_app`) должен оставаться в `site.yml` **выше** сценария `Load Balancers` (`phoenix_nginx`), чтобы локальные факты `ansible_local.phoenix.status` обновлялись до генерации конфига Nginx.

**Пример использования:**
```bash
ansible-playbook site.yml --list-tasks
```

---

## Проверка критериев приемки (Definition of Done)

1. **Проверка компактности `site.yml` (не более 25–30 строк) и скачивания внешних ролей:**
```bash
wc -l site.yml
ansible-galaxy install -r requirements.yml -p ./roles --force
```

2. **Проверка прослушивания порта 8080 на балансировщике (`LoadBalancer`):**
```bash
ansible-playbook site.yml
ansible balancers -m command -a "ss -tulpn" | grep 8080
```

3. **Проверка отработки зависимости NTP перед PostgreSQL на `Database`:**
В выводе `ansible-playbook site.yml` задачи роли `geerlingguy.ntp` выполняются на узле `Database` автоматически перед задачами `phoenix_db`.

4. **Проверка разделения `defaults/main.yml` и `vars/main.yml`:**
Настраиваемые параметры ролей (`nginx_listen_port`, `nginx_conf_path`) размещены в `defaults/main.yml`, что позволяет свободно переопределять их через `group_vars` и `vars:` в `site.yml`.

**Пример использования:**
```bash
ansible balancers -m command -a "curl -I http://localhost:8080"
```
