# Контрольные вопросы: Task 3 — Playbooks

## 1. Handlers (Обработчики): Почему перезагрузку сервисов нельзя делать обычным таском? В чем разница между restart и reload?

**Почему нельзя делать обычным таском:**
Обычный таск выполняется при каждом запуске плейбука. Перезапуск сервиса без реального изменения его конфигурации нарушает принцип идемпотентности и вызывает ненужный простой (downtime) или разрыв активных соединений пользователей. Хендлеры (Handlers) запускаются **только** по сигналу `notify` от таска, который действительно внёс изменения (`changed`), и выполняются один раз в самом конце сценария (даже если их уведомили сразу несколько тасков).

**Разница между `restart` и `reload`:**
* `restart` — полностью останавливает процесс (завершает PID, закрывает сокеты и активные соединения) и запускает его заново с новым PID. Применяется, когда меняются параметры запуска процесса, порты привязки или системные лимиты (например, `LimitNOFILE` в systemd).
* `reload` — отправляет работающему процессу сигнал перечитать конфигурационные файлы (обычно `SIGHUP`) без остановки самого процесса и без разрыва текущих клиентских сессий (graceful reload).

**Практический пример:**
```yaml
- name: Update Nginx configuration
  ansible.builtin.copy:
    src: nginx.conf
    dest: /etc/nginx/nginx.conf
  notify: Reload Nginx

handlers:
  - name: Reload Nginx
    ansible.builtin.systemd:
      name: nginx
      state: reloaded
```

---

## 2. Ansible Facts: Какие переменные собираются автоматически (`setup` module)? Как использовать переменную `ansible_distribution_major_version` для условной логики при подключении репозиториев?

**Какие переменные собираются автоматически:**
Перед выполнением задач плейбука Ansible автоматически запускает модуль `setup` (`gather_facts: yes`), который собирает информацию об аппаратной и программной части целевого хоста:
* Сетевые интерфейсы, IPv4/IPv6-адреса, MAC-адреса (`ansible_default_ipv4`, `ansible_all_ipv4_addresses`).
* Информация об ОС: семейство (`ansible_os_family` — `Debian`, `RedHat`), дистрибутив (`ansible_distribution` — `Ubuntu`, `Rocky`), версия (`ansible_distribution_version` — `22.04`, `ansible_distribution_major_version` — `22`), кодовое имя релиза (`ansible_distribution_release` — `jammy`).
* Имя хоста (`ansible_hostname`, `ansible_fqdn`), архитектура (`ansible_architecture`), ядра CPU (`ansible_processor_vcpus`) и объём оперативной памяти (`ansible_memtotal_mb`).

**Использование `ansible_distribution_major_version` в условной логике:**
Переменную можно подставлять напрямую в URL репозитория через шаблонизатор Jinja2 или использовать в директиве `when` для выбора нужного репозитория под конкретную мажорную версию ОС.

**Практический пример:**
```bash
# Просмотр фактов о дистрибутиве через Ad-Hoc
ansible all -m setup -a "filter=ansible_distribution*"
```

```yaml
# Использование в таске плейбука
- name: Add repository for Ubuntu 22
  ansible.builtin.apt_repository:
    repo: "deb http://example.com/ubuntu {{ ansible_distribution_release }} main"
    state: present
  when:
    - ansible_distribution == "Ubuntu"
    - ansible_distribution_major_version == "22"
```

---

## 3. Module Documentation: Детальное изучение параметров модуля `apt_repository` (или `yum_repository`) и `lineinfile` (параметры `backrefs` и `validate`)

**Модуль `apt_repository`:**
Управляет внешними источниками пакетов в Debian/Ubuntu:
* `repo` (обязательный) — строка репозитория в формате APT (например, `deb [signed-by=...] http://...`) или PPA (`ppa:user/repo`).
* `state` — `present` (добавить репозиторий) или `absent` (удалить).
* `filename` — имя файла в `/etc/apt/sources.list.d/` без расширения `.list` (удобно для чистого управления и удаления).
* `update_cache` — обновлять ли кэш APT после изменения списка репозиториев (по умолчанию `yes`).

**Модуль `lineinfile` и параметры `backrefs` и `validate`:**
* `backrefs` (boolean, по умолчанию `no`) — включает поддержку обратных ссылок (`\1`, `\2` или `\g<1>`) из регулярного выражения `regexp` в строку `line`. **Важный нюанс:** при `backrefs: yes`, если строка по шаблону `regexp` **не найдена** в файле, файл остаётся без изменений (новая строка в конец файла **не добавляется**). При `backrefs: no` ненайденная строка добавляется в конец файла.
* `validate` — команда проверки синтаксиса модифицированного файла перед его записью поверх оригинала. В команду передаётся плейсхолдер `%s` (путь ко временному файлу). Если команда проверки возвращает ненулевой код выхода, Ansible отменяет запись и не ломает рабочий конфиг.

**Практический пример:**
```yaml
- name: Uncomment and modify parameter using backrefs and validate config
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?(PermitRootLogin)\s+.*$'
    line: '\1 no'
    backrefs: yes
    validate: '/usr/sbin/sshd -t -f %s'
```
