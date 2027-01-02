# Практикум: Task 9 — Культура кода и Отладка (Linting, Check Mode & Debug)

## Оглавление
- [Задание 9.1: Чистка кода (Ansible Lint)](#задание-91-чистка-кода-ansible-lint)
- [Задание 9.2: Безопасный прогон (Check & Diff)](#задание-92-безопасный-прогон-check--diff)
- [Задание 9.3: Интерактивный дебаг (Debugger)](#задание-93-интерактивный-дебаг-debugger)
- [Проверка критериев приемки (Definition of Done)](#проверка-критериев-приемки-definition-of-done)

---

## Задание 9.1: Чистка кода (Ansible Lint)

Устанавливаем статический анализатор `ansible-lint`, исключаем из проверки внешние роли сообщества (`geerlingguy.*`), приводим метаданные ролей, префиксы переменных, комментарии и права доступа к файлам в соответствие со стандартами Best Practices.

**Установка `ansible-lint` и настройка `.ansible-lint`:**
```bash
sudo apt update && sudo apt install -y ansible-lint
```

**Файл `.ansible-lint` в корне проекта:**
```yaml
---
exclude_paths:
  - roles/geerlingguy.security/
  - roles/geerlingguy.ntp/
  - .ansible/
  - .vscode/
```

**Удаление пустых неиспользуемых каталогов в собственных ролях:**
```bash
rm -rf roles/phoenix_nginx/{files,vars,tests} \
       roles/phoenix_db/{defaults,files,templates,vars,tests} \
       roles/phoenix_app/{handlers,defaults,files,templates,vars,tests} \
       roles/phoenix_common/{handlers,defaults,files,templates,vars,tests}
```

**Пример исправленного `roles/phoenix_nginx/meta/main.yml`:**
```yaml
galaxy_info:
  author: Phoenix DevOps
  description: Phoenix Nginx load balancer role
  license: MIT
  min_ansible_version: "2.14"

  platforms:
    - name: Ubuntu
      versions:
        - noble

dependencies: []
```

**Пример переменных с префиксом роли (`roles/phoenix_nginx/defaults/main.yml`):**
```yaml
---
phoenix_nginx_listen_port: 80
phoenix_nginx_conf_path: /etc/nginx/nginx.conf
```

**Запуск автоисправления и финальной проверки линтера:**
```bash
ansible-lint --fix site.yml deploy.yml roles/phoenix_*
ansible-lint -f pep8 site.yml deploy.yml roles/phoenix_*
```

* `ansible-lint -f pep8` — выводит замечания в компактном однострочном формате (`файл:строка: [правило] описание`).
* `--fix` — автоматически исправляет базовые ошибки форматирования YAML (`yes`/`no` -> `true`/`false`, отступы, пустые строки в конце файлов).
* `var-naming[no-role-prefix]` — требование именовать переменные внутри роли с префиксом имени самой роли (`phoenix_nginx_*`), чтобы избежать коллизий имён при подключении нескольких ролей.
* `schema[meta]` и `meta-incorrect` — требование указывать валидную лицензию SPDX (`MIT`) и строковое значение `min_ansible_version: "2.14"` (в кавычках, чтобы YAML не интерпретировал версию как число `float`).
* `risky-file-permissions` — обязательное явное указание прав доступа (`mode: "0644"`) для всех задач создания и копирования файлов.
* `yaml[comments]` — обязательный пробел после символа `#` в комментариях (`# SPDX-License-Identifier: MIT-0`).

**Подводные камни и нюансы:**
* При удалении неиспользуемых папок внутри `roles/phoenix_nginx/` не удаляйте `defaults/`, так как там хранятся базовые переменные роли.
* Внешние роли (`geerlingguy.*`) исключаются через `.ansible-lint`, чтобы линтер проверял только код вашего репозитория.

**Пример использования:**
```bash
ansible-lint -f pep8 site.yml deploy.yml roles/phoenix_*
```
---

## Задание 9.2: Безопасный прогон (Check & Diff)

Проверяем поведение плейбука в режиме сухого прогона (`--check --diff`) при изменении порта Nginx на `8443`: убеждаемся, что Ansible показывает построчную разницу будущего конфига, но не вносит реальных изменений на сервере.

```bash
# 1. Временное изменение phoenix_nginx_listen_port на 8443 в group_vars/all.yml
# 2. Запуск симуляции с выводом разницы (diff)
ansible-playbook site.yml --check --diff

# 3. Проверка, что на сервере остался рабочий порт 443
ansible balancers -m command -a "grep 'listen ' /etc/nginx/nginx.conf"

# 4. Возврат phoenix_nginx_listen_port: 443 в group_vars/all.yml
```

* `--check` (Dry Run / Check Mode) — прогоняет все сценарии и шаблоны в режиме симуляции, предсказывая статус (`ok` / `changed`), но не модифицируя файлы и службы на целевых узлах.
* `--diff` — печатает в консоли унифицированный diff (красным удаляемые строки, зелёным добавляемые) для всех текстовых файлов и шаблонов, которые изменились бы при реальном запуске.

**Подводные камни и нюансы:**
* Если внутри плейбука есть задачи чтения данных через `command` или `shell` с последующим `register:`, в режиме `--check` они пропускаются, что может вызвать ошибку обращения к незарегистрированной переменной. Для безопасных read-only команд добавляется `check_mode: false`.

**Пример использования:**
```bash
ansible-playbook site.yml --check --diff --limit balancers
```

---

## Задание 9.3: Интерактивный дебаг (Debugger)

Добавляем директиву `debugger: on_failed` в `deploy.yml`, провоцируем ошибку неверным путём к файлу артефакта, перехватываем управление в интерактивной консоли отладчика `(debug)>` и исправляем аргумент задачи на лету без перезапуска плейбука.

**Временное включение отладчика в `deploy.yml`:**
```yaml
- name: Rolling update procedure for Phoenix application
  hosts: appservers
  become: true
  serial: 1
  any_errors_fatal: true
  debugger: on_failed
```

**Запуск плейбука с заведомо несуществующим файлом:**
```bash
ansible-playbook deploy.yml -e "app_file=non_existent_file.html"
```

**Команды внутри интерактивной консоли `[AppServer-2] TASK: Copy new version of app (debug)>`:**
```python
p task.args
p task_vars['inventory_hostname']
task.args['src'] = 'artifacts/index_v2.html'
r
```

* `debugger: on_failed` — приостанавливает выполнение плейбука при падении любой задачи и открывает интерактивную консоль отладчика Python.
* `p task.args` — выводит текущий словарь аргументов, переданных в модуль упавшей задачи.
* `p task_vars['имя_переменной']` — позволяет инспектировать значение любой переменной в контексте текущего хоста на момент сбоя.
* `task.args['src'] = 'artifacts/index_v2.html'` — модифицирует аргумент задачи прямо в оперативной памяти.
* `r` (`redo`) — повторно запускает упавшую задачу с обновлёнными аргументами и продолжает выполнение плейбука.

**Подводные камни и нюансы:**
* После завершения локальной отладки директиву `debugger: on_failed` необходимо обязательно удалить из плейбука: при запуске в неинтерактивном CI/CD-пайплайне любой сбой приведёт к бесконечному зависанию джобы в ожидании ввода с клавиатуры.

**Пример использования:**
```bash
ansible-playbook deploy.yml
```

---

## Проверка критериев приемки (Definition of Done)

1. **Прохождение `ansible-lint` без единого предупреждения и ошибки:**
```bash
ansible-lint -f pep8 site.yml deploy.yml roles/phoenix_*
```

2. **Наличие `changed_when` / `failed_when` для модулей `command`/`shell` и корректная работа `--check --diff`:**
```bash
ansible-playbook site.yml --check --diff
```

3. **Умение восстановить падающий плейбук в интерактивном отладчике (`debugger: on_failed`):**
Подтверждено перехватом ошибки неверного пути `src`, подменой `task.args['src']` в консоли `(debug)>` и успешным продолжением раскатки через команду `r`.
