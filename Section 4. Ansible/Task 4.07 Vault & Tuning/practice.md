# Практикум: Task 7 — Управление секретами и Оптимизация (Vault & Tuning)

## Оглавление
- [Задание 7.1: Работа с Vault (No Interactive Mode)](#задание-71-работа-с-vault-no-interactive-mode)
- [Задание 7.2: SSL Challenge (Multiline Secrets)](#задание-72-ssl-challenge-multiline-secrets)
- [Задание 7.3: SSH Tuning & Pipelining (Оптимизация)](#задание-73-ssh-tuning--pipelining-оптимизация)
- [Задание 7.4: Callback Plugins (Профилирование)](#задание-74-callback-plugins-профилирование)
- [Проверка критериев приемки (Definition of Done)](#проверка-критериев-приемки-definition-of-done)

---

## Задание 7.1: Работа с Vault (No Interactive Mode)

Создаём файл мастер-пароля `.vault_pass` (исключив его из Git через `.gitignore`), подключаем его в `ansible.cfg` и шифруем пароль базы данных `secure_pass` в отдельную YAML-переменную `db_password` с помощью `ansible-vault encrypt_string`.

```bash
cd ~/ansible-project
echo "PhoenixMasterPass2026" > .vault_pass
chmod 600 .vault_pass
printf ".vault_pass\n*.log\n*.retry\n.vscode/\n" > .gitignore
```

**Настройка `ansible.cfg` (секция `[defaults]`):**
```ini
[defaults]
inventory = ./hosts
host_key_checking = False
log_path = ./ansible.log
roles_path = ./roles
vault_password_file = ./.vault_pass
```

**Шифрование строки пароля:**
```bash
ansible-vault encrypt_string 'secure_pass' --name 'db_password'
```

**Файл `group_vars/dbservers.yml`:**
```yaml
db_name: phoenix_db
db_user: phoenix_user
db_version: 14
db_password: !vault |
          \$ANSIBLE_VAULT;1.1;AES256
          63646665636330316366616234383865616631346562623336323335613365636161666232353...
```

**Использование переменной в `roles/phoenix_db/tasks/main.yml`:**
```yaml
- name: Create database user
  community.postgresql.postgresql_user:
    name: "{{ db_user }}"
    password: "{{ db_password }}"
    state: present
  become: true
  become_user: postgres
```

* `vault_password_file = ./.vault_pass` — указывает Ansible автоматически брать мастер-пароль для расшифровки `!vault` переменных без интерактивного запроса в консоли.
* `chmod 600 .vault_pass` — ограничивает доступ на чтение и запись файла пароля только его владельцу.
* `ansible-vault encrypt_string 'secure_pass' --name 'db_password'` — шифрует отдельную строку алгоритмом AES-256 и сразу формирует готовый YAML-блок с ключом `db_password: !vault |`.

**Подводные камни и нюансы:**
* При передаче пароля в `encrypt_string` через аргумент в одинарных кавычках (`'secure_pass'`) в конец строки не добавляется лишний символ переноса строки `\n` (в отличие от конструкции `echo "secure_pass" | ansible-vault encrypt_string`, где без флага `-n` в пароль зашивается `\n`).
* Для проверки подключения к PostgreSQL через Ad-Hoc с передачей переменной окружения `PGPASSWORD=secure_pass` используется модуль **`shell`** (`-m shell`), так как модуль `command` не запускает оболочку и воспринимает `PGPASSWORD=...` как имя бинарного файла.

**Пример использования:**
```bash
ansible dbservers -m shell -a "PGPASSWORD=secure_pass psql -h 192.168.56.104 -U phoenix_user -d phoenix_db -c 'SELECT 1;'"
```

---

## Задание 7.2: SSL Challenge (Multiline Secrets)

Генерируем самоподписанный SSL-сертификат и приватный ключ во временном каталоге `/tmp`, шифруем многострочный `.key` в переменную `nginx_ssl_key`, передаём сертификат в `nginx_ssl_cert`, разворачиваем их на балансировщике через `copy` + `content` и переводим Nginx на порт `443` (HTTPS).

**Генерация сертификата и ключа в `/tmp`:**
```bash
openssl req -x509 -nodes -newkey rsa:2048 \
  -keyout /tmp/server.key \
  -out /tmp/server.crt \
  -days 365 \
  -subj "/CN=phoenix.local"
```

**Шифрование многострочного ключа и подготовка сертификата:**
```bash
ansible-vault encrypt_string --stdin-name 'nginx_ssl_key' < /tmp/server.key
sed 's/^/  /' /tmp/server.crt
rm -f /tmp/server.key /tmp/server.crt
```

**Переменные в `group_vars/balancers.yml`:**
```yaml
nginx_version: "1.28.3*"
limit_no_file: 65536
nginx_ssl_key: !vault |
          \$ANSIBLE_VAULT;1.1;AES256
          61306331393832303132303065353043350300204838313273038063313530393335502020232...
nginx_ssl_cert: |
  -----BEGIN CERTIFICATE-----
  MIIDETCCAfmgAwIBAgIUbXHcj4gvVw9YMkeoBzeg23WKh7kwDQYJKoZIhvcNAQEL
  ...
  -----END CERTIFICATE-----
```

**Задачи выкладки SSL-файлов в `roles/phoenix_nginx/tasks/main.yml` (размещаются ДО таска `template`):**
```yaml
- name: Create SSL directory for Nginx
  ansible.builtin.file:
    path: /etc/nginx/ssl
    state: directory
    mode: '0755'

- name: Deploy SSL private key from Vault variable
  ansible.builtin.copy:
    dest: /etc/nginx/ssl/server.key
    content: "{{ nginx_ssl_key }}"
    mode: '0600'
  notify: Reload Nginx

- name: Deploy SSL certificate from variable
  ansible.builtin.copy:
    dest: /etc/nginx/ssl/server.crt
    content: "{{ nginx_ssl_cert }}"
    mode: '0644'
  notify: Reload Nginx
```

**Обновлённая секция `server` в `roles/phoenix_nginx/templates/nginx.conf.j2`:**
```nginx
    server {
        listen {{ nginx_listen_port }} ssl;

        ssl_certificate /etc/nginx/ssl/server.crt;
        ssl_certificate_key /etc/nginx/ssl/server.key;

        location / {
            proxy_pass http://backend;
        }
    }
```

**Обновление порта в `site.yml`:**
```yaml
- name: Load Balancers
  hosts: balancers
  become: true
  roles:
    - role: phoenix_nginx
      vars:
        nginx_listen_port: 443
```

* `--stdin-name 'nginx_ssl_key'` — читает многострочный приватный ключ из стандартного ввода с сохранением всех переносов строк `\n` и оборачивает его в переменную `nginx_ssl_key: !vault |`.
* `-nodes` — создаёт приватный ключ без парольной фразы, чтобы Nginx мог стартовать автоматически без ручного ввода пароля.
* `mode: '0600'` — строгие права доступа на приватный ключ `/etc/nginx/ssl/server.key` (чтение и запись только для `root`).

**Подводные камни и нюансы:**
* **Порядок задач в `phoenix_nginx`:** создание `/etc/nginx/ssl/server.crt` и `server.key` должно выполняться **строго до** таска `template`, иначе проверка `validate: nginx -t -c %s` упадёт с ошибкой `cannot load certificate: No such file or directory`.
* **Форматирование PEM в YAML:** в многострочном блоке `nginx_ssl_cert: |` все строки сертификата (включая `-----BEGIN CERTIFICATE-----` и `-----END CERTIFICATE-----` ровно с 5 дефисами с каждой стороны) должны иметь одинаковый отступ в 2 пробела; при потере дефиса или сдвиге пробелов OpenSSL выдаст `PEM routines::bad end line`.
* Сырой `.key` файл генерируется только в `/tmp` и удаляется сразу после шифрования, чтобы никогда не попасть в репозиторий.

**Пример использования:**
```bash
ansible balancers -m command -a "openssl x509 -in /etc/nginx/ssl/server.crt -text -noout"
```
---

## Задание 7.3: SSH Tuning & Pipelining (Оптимизация)

Замеряем базовое время выполнения плейбука через `time`, настраиваем мультиплексирование SSH-сокетов (`ControlPersist`), включаем `pipelining` и увеличиваем параллелизм (`forks`) в `ansible.cfg`, после чего сравниваем скорость прогона.

**Замер времени ДО и ПОСЛЕ оптимизации:**
```bash
time ansible-playbook site.yml
```

**Итоговый файл `ansible.cfg`:**
```ini
[defaults]
inventory = ./hosts
host_key_checking = False
log_path = ./ansible.log
roles_path = ./roles
vault_password_file = ./.vault_pass
forks = 10
callbacks_enabled = profile_tasks

[ssh_connection]
pipelining = True
ssh_args = -o ControlMaster=auto -o ControlPersist=15m
```

* `forks = 10` — увеличивает максимальное количество одновременно обслуживаемых хостов с 5 (по умолчанию) до 10.
* `pipelining = True` — передаёт код Python-модулей напрямую в `stdin` открытой SSH-сессии без записи временных файлов на диск удалённого сервера на каждый таск.
* `ssh_args = -o ControlMaster=auto -o ControlPersist=15m` — создаёт мастер-сокет SSH при первом подключении и удерживает его в памяти 15 минут (`15m`), исключая повторное криптографическое рукопожатие на последующих задачах.

**Подводные камни и нюансы:**
* В старых дистрибутивах (например, RHEL/CentOS 6) включение `pipelining = True` вызывает ошибку `sudo: sorry, you must have a tty to run sudo`, если в `/etc/sudoers` активна опция `Defaults requiretty`. В таких случаях `requiretty` отключается в `/etc/sudoers` (или `/etc/sudoers.d/deployer`) через `Defaults:deployer !requiretty`. В современной Ubuntu `requiretty` отключён по умолчанию.
* Результат замера на стенде из 3 ВМ: время `real` сократилось с **58.0с** до **49.4с** (на парке из 50 серверов эффект достигает кратного ускорения).

**Пример использования:**
```bash
ls -la ~/.ansible/cp/
```

---

## Задание 7.4: Callback Plugins (Профилирование)

Включаем встроенный плагин профилирования `profile_tasks` в `ansible.cfg`, чтобы получить сводную таблицу времени выполнения каждой задачи (`TASKS RECAP`) и выявить узкие места.

```ini
[defaults]
callbacks_enabled = profile_tasks
```

* `callbacks_enabled = profile_tasks` — активирует плагин вывода статистики длительности выполнения всех задач плейбука от самой медленной к самой быстрой.

**Подводные камни и нюансы:**
* В актуальных версиях `ansible-core` используется параметр `callbacks_enabled` (устаревшее имя `callback_whitelist` помечено как deprecated).
* На стенде «Top 3» самых долгих задач по итогам прогона составили:
  1. `geerlingguy.ntp : Populate service facts` — `4.74s`
  2. `Gathering Facts` — `3.87s`
  3. `geerlingguy.security : Update SSH configuration to be more secure` — `3.32s`
  (Среди пакетных операций самой долгой стала `phoenix_nginx : Set version of nginx` — `1.82s`).

**Пример использования:**
```bash
ansible-doc -t callback -l
```

---

## Проверка критериев приемки (Definition of Done)

1. **Проверка отсутствия открытых секретов в репозитории:**
```bash
grep -rn "secure_pass\|BEGIN PRIVATE KEY" . --exclude-dir=.git
```

2. **Проверка автоматической расшифровки секретов без интерактивного запроса пароля:**
```bash
ansible-playbook site.yml
```

3. **Проверка валидности SSL-сертификата и работы Nginx на порту 443:**
```bash
ansible balancers -m command -a "openssl x509 -in /etc/nginx/ssl/server.crt -text -noout"
ansible balancers -m command -a "ss -tulpn" | grep 443
```

4. **Проверка активных мастер-сокетов SSH (`ControlMaster`) на управляющем узле:**
```bash
ls -la ~/.ansible/cp/
```

**Пример использования:**
```bash
curl -k -I https://192.168.56.102
```
