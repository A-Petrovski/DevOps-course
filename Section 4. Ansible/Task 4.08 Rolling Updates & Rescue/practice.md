# Практикум: Task 8 — Стратегии Деплоя и Обработка Ошибок (Rolling Updates & Rescue)

## Оглавление
- [Задание 8.1: Масштабирование (Scale Out)](#задание-81-масштабирование-scale-out)
- [Задание 8.2: Подготовка «Ломающегося» Артефакта](#задание-82-подготовка-ломающегося-артефакта)
- [Задание 8.3: Плейбук Rolling Update (deploy.yml)](#задание-83-плейбук-rolling-update-deployyml)
- [Задание 8.4: Испытание огнем (Zero-Downtime и Rollback Test)](#задание-84-испытание-огнем-zero-downtime-и-rollback-test)
- [Проверка критериев приемки (Definition of Done)](#проверка-критериев-приемки-definition-of-done)

---

## Задание 8.1: Масштабирование (Scale Out)

Клонируем виртуальную машину `AppServer` в `AppServer-2` (с генерацией новых MAC-адресов в VirtualBox), добавляем её IP-адрес в инвентарь `./hosts`, разворачиваем веб-сервер Nginx через роль `phoenix_app` и проверяем балансировку трафика на оба узла.

**Настройка hostname на новой ВМ (`vm-app-2`):**
```bash
sudo hostnamectl set-hostname AppServer-2
```

**Обновлённый файл инвентаря `./hosts`:**
```ini
[balancers]
LoadBalancer ansible_host=192.168.56.102

[appservers]
AppServer ansible_host=192.168.56.103
AppServer2 ansible_host=192.168.56.105

[dbservers]
Database ansible_host=192.168.56.104

[production:children]
balancers
appservers
dbservers

[all:vars]
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

**Дополнение в `roles/phoenix_app/tasks/main.yml` (веб-сервер приложения на порту 80):**
```yaml
- name: Install Nginx on application servers
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Ensure Nginx is started and enabled on application servers
  ansible.builtin.systemd:
    name: nginx
    state: started
    enabled: true

- name: Deploy default application index page
  ansible.builtin.copy:
    dest: /var/www/html/index.html
    content: "App Node: {{ ansible_hostname }}\n"
    mode: '0644'
```

**Накат конфигурации на кластер и проверка балансировки:**
```bash
ansible-playbook site.yml
ansible balancers -m command -a "grep -A 6 'upstream backend' /etc/nginx/nginx.conf"
curl -k https://192.168.56.102 && curl -k https://192.168.56.102
```

* `hostnamectl set-hostname AppServer-2` — меняет имя хоста на клонированной ВМ, чтобы избежать дублирования `ansible_hostname`.
* `/var/www/html/index.html` — стандартный корень сайта для пакета `nginx` из репозитория Ubuntu (в отличие от пакета с `nginx.org` на балансировщике, который использует `/usr/share/nginx/html/`).

**Подводные камни и нюансы:**
* При клонировании ВМ в VirtualBox обязательно выбирается политика **«Сгенерировать новые MAC-адреса для всех сетевых адаптеров»**, чтобы DHCP-сервер VirtualBox выдал второй машине уникальный IP (`192.168.56.105`).
* Установка Nginx в роль `phoenix_app` необходима для того, чтобы на узлах `appservers` был запущен сервис на порту 80, иначе балансировщик вернёт `502 Bad Gateway` при обращении к апстримам.

**Пример использования:**
```bash
ansible all -m ping
```

---

## Задание 8.2: Подготовка «Ломающегося» Артефакта

Создаём в корне проекта каталог `artifacts/` с тремя файлами версий приложения: базовой `v1.0`, новой `v2.0` и заведомо сломанной `v_broken`.

```bash
cd ~/ansible-project
mkdir -p artifacts
echo "Hello from Version 1" > artifacts/index_v1.html
echo "Hello from Version 2" > artifacts/index_v2.html
echo "ERROR" > artifacts/index_broken.html
```

* `artifacts/index_v1.html` — эталонный файл версии 1.0, используемый для автоматического отката в секции `rescue`.
* `artifacts/index_v2.html` — целевой релиз версии 2.0.
* `artifacts/index_broken.html` — дефектный артефакт со строкой `"ERROR"`, провоцирующий провал Smoke Test.

**Пример использования:**
```bash
head -n 1 artifacts/*.html
```
---

## Задание 8.3: Плейбук Rolling Update (`deploy.yml`)

Создаём сценарий бесшовного обновления `deploy.yml` с последовательной обработкой серверов (`serial: 1`), делегированием перезагрузки балансировщика (`delegate_to: LoadBalancer`) и защитным откатом (`block` / `rescue`).

**Переменная порта в `group_vars/appservers.yml` (или `group_vars/all.yml`):**
```yaml
nginx_listen_port: 443
```

**Полный код `deploy.yml`:**
```yaml
---
- name: Rolling update procedure for Phoenix application
  hosts: appservers
  become: true
  serial: 1
  any_errors_fatal: true

  tasks:
    # Фаза 1: Вывод текущего сервера из балансировки (Pre-task)
    - name: Set server status to drain in custom facts
      ansible.builtin.copy:
        dest: /etc/ansible/facts.d/phoenix.fact
        content: '{"status": "drain"}'
        mode: '0644'

    - name: Reload local facts after setting drain
      ansible.builtin.setup:
        filter: ansible_local

    - name: Regenerate Nginx upstream config on LoadBalancer
      ansible.builtin.template:
        src: roles/phoenix_nginx/templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        mode: '0644'
        validate: nginx -t -c %s
      delegate_to: LoadBalancer

    - name: Reload Nginx on LoadBalancer to drain traffic
      ansible.builtin.systemd:
        name: nginx
        state: reloaded
      delegate_to: LoadBalancer

    - name: Wait 5 seconds for active connections to drain
      ansible.builtin.wait_for:
        timeout: 5

    # Фаза 2: Безопасное обновление с автоматическим откатом (Block / Rescue)
    - name: Deploy new version with Smoke Test and rollback protection
      block:
        - name: Copy new application artifact
          ansible.builtin.copy:
            src: "artifacts/{{ app_file | default('index_v2.html') }}"
            dest: /var/www/html/index.html
            mode: '0644'

        - name: Restart application web server
          ansible.builtin.systemd:
            name: nginx
            state: restarted

        - name: Run local Smoke Test
          ansible.builtin.uri:
            url: http://localhost
            return_content: true
          register: smoke_result
          failed_when: "'Hello from Version' not in smoke_result.content"

      rescue:
        - name: Rollback application to previous working version v1.0
          ansible.builtin.copy:
            src: artifacts/index_v1.html
            dest: /var/www/html/index.html
            mode: '0644'

        - name: Abort deployment after rollback
          ansible.builtin.fail:
            msg: "Smoke test failed! Rolled back to v1.0 and halted rolling update."

    # Фаза 3: Возврат сервера в балансировку (Post-task)
    - name: Set server status back to active
      ansible.builtin.copy:
        dest: /etc/ansible/facts.d/phoenix.fact
        content: '{"status": "active"}'
        mode: '0644'

    - name: Reload local facts after setting active
      ansible.builtin.setup:
        filter: ansible_local

    - name: Regenerate Nginx upstream config on LoadBalancer
      ansible.builtin.template:
        src: roles/phoenix_nginx/templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        mode: '0644'
        validate: nginx -t -c %s
      delegate_to: LoadBalancer

    - name: Reload Nginx on LoadBalancer to restore traffic
      ansible.builtin.systemd:
        name: nginx
        state: reloaded
      delegate_to: LoadBalancer
```

* `serial: 1` — заставляет Ansible выполнять весь сценарий (вывод из балансировки -> обновление -> проверка -> возврат в балансировку) строго на одном сервере за раз, не затрагивая остальные узлы группы.
* `any_errors_fatal: true` — немедленно прерывает выполнение плейбука для всех последующих серверов при возникновении ошибки на текущем узле.
* `delegate_to: LoadBalancer` — выполняет конкретную задачу на узле `LoadBalancer`, сохраняя при этом контекст переменных текущего хоста из `appservers`.
* `block:` / `rescue:` — аналог конструкции `try` / `catch`: при провале любой задачи внутри `block:` управление передаётся в `rescue:`.
* `failed_when: "'Hello from Version' not in smoke_result.content"` — пользовательский критерий сбоя для модуля `uri` (HTTP 200 со строкой `"ERROR"` расценивается как ошибка).
* `ansible.builtin.fail` — принудительно переводит статус выполнения в `FAILED` после успешного отката в `rescue:`, чтобы активировать `any_errors_fatal: true` и остановить деплой до перехода ко второму серверу.

**Подводные камни и нюансы:**
* **Контекст переменных при `delegate_to`:** когда задача с `hosts: appservers` делегируется на `LoadBalancer`, рендеринг шаблона `nginx.conf.j2` использует переменные текущего хоста (`AppServer`), поэтому переменная `nginx_listen_port: 443` должна быть определена в `group_vars/appservers.yml` или `group_vars/all.yml` (иначе возникнет `nginx_listen_port is undefined`).
* Директива `delegate_to` является параметром **самой задачи** (пишется на одном уровне отступа с `ansible.builtin.template:` / `systemd:`), а не параметром внутри модуля.

**Пример использования:**
```bash
ansible-playbook deploy.yml --syntax-check
```

---

## Задание 8.4: Испытание огнем (Zero-Downtime и Rollback Test)

Проверяем штатный деплой версии `v2.0` и аварийный откат при попытке выкатить сломанный файл `index_broken.html`.

```bash
# 1. Штатный деплой версии v2.0 по одному серверу за раз
ansible-playbook deploy.yml
curl -k https://192.168.56.102 && curl -k https://192.168.56.102

# 2. Тест отката на дефектной версии v_broken
ansible-playbook deploy.yml -e "app_file=index_broken.html"

# 3. Проверка состояния серверов и доступности сервиса после сбоя
curl -k https://192.168.56.102
ansible appservers -m command -a "cat /var/www/html/index.html"

# 4. Возврат всего кластера в рабочее состояние v2.0
ansible-playbook deploy.yml
```

* `-e "app_file=index_broken.html"` — подменяет деплоимый артефакт через переменную с наивысшим приоритетом.
* При деплое `index_broken.html` первый узел (`AppServer`) переводится в `drain`, проваливает Smoke Test, откатывается на `Hello from Version 1` и остаётся изолированным из балансировки, а второй узел (`AppServer-2`) не затрагивается и продолжает обслуживать пользователей с `Hello from Version 2`.

**Пример использования:**
```bash
watch -n 1 curl -k -s https://192.168.56.102
```

---

## Проверка критериев приемки (Definition of Done)

1. **Наличие минимум двух серверов приложений и поочерёдное обновление (`serial: 1`):**
```bash
ansible-inventory --graph appservers
```

2. **Проверка межузлового взаимодействия (`delegate_to`):**
Изменение статуса в `/etc/ansible/facts.d/phoenix.fact` на узле `appservers` автоматически перегенерирует `/etc/nginx/nginx.conf` и вызывает `reloaded` службы `nginx` на `LoadBalancer`.

3. **Проверка сохранения доступности сервиса при деплое сломанной версии:**
После запуска `ansible-playbook deploy.yml -e "app_file=index_broken.html"` запрос `curl -k https://192.168.56.102` продолжает возвращать успешный ответ `Hello from Version 2` без ошибок `502`/`504`.

4. **Проверка отката `AppServer` на `v1.0` и изоляции `AppServer-2`:**
```bash
ansible appservers -m command -a "cat /var/www/html/index.html"
```

**Пример использования:**
```bash
ansible-playbook deploy.yml
```
