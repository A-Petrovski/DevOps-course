# Практика — Task 1: Фундамент инфраструктуры (Setup & Inventory)

## Содержание
- [Подготовка инфраструктуры (Дано)](#подготовка-инфраструктуры-дано)
- [Задача 1.1: Подготовка доступа и пользователь deployer](#задача-11-подготовка-доступа-и-пользователь-deployer)
- [Задача 1.2: Конфигурация проекта (ansible.cfg)](#задача-12-конфигурация-проекта-ansiblecfg)
- [Задача 1.3: Структурированный инвентарь (hosts)](#задача-13-структурированный-инвентарь-hosts)
- [Критерий успеха (Definition of Done)](#критерий-успеха-definition-of-done)

---

## Подготовка инфраструктуры (Дано)

Подняты 4 виртуальные машины на Ubuntu Server в VirtualBox (1 управляющий узел `ansibleRoot` + 3 рабочих узла) с двумя сетевыми адаптерами: **NAT** (доступ в интернет) и **Host-Only** (`192.168.56.0/24` для локальной связи между хостом и ВМ).

```bash
sudo apt update && sudo apt install -y openssh-server python3
ip -c -br a
```
* `update` — обновляет индекс пакетов из репозиториев.
* `install -y` — устанавливает пакеты без интерактивного запроса подтверждения (`yes`).
* `openssh-server` — SSH-демон для удалённого подключения Ansible.
* `python3` — интерпретатор, необходимый на управляемых узлах для выполнения модулей Ansible.
* `ip -c -br a` — выводит список сетевых интерфейсов с IP-адресами в компактном (`-br`) и цветном (`-c`) виде.

**Нюансы и разбор ошибок:**
* При выделении слишком большого объёма ОЗУ (по 22 ГБ на ВМ при 32 ГБ на хосте) запуск 4-й ВМ падает с ошибкой `VERR_UNRESOLVED_ERROR (0x80004005)`. Оптимальный лимит для консольных ВМ — 1.5–2.5 ГБ ОЗУ на машину.
* При работе через VS Code Remote-SSH на локальных ВМ VirtualBox рекомендуется отключить настройку `remote.SSH.useFlock` и добавить `ServerAliveInterval 15` в `~/.ssh/config` на хосте, чтобы исключить зависания и обрывы сессии.

**Пример использования:**
```bash
sudo hostnamectl set-hostname vm-lb && exec bash
```

---

## Задача 1.1: Подготовка доступа и пользователь deployer

На управляющем узле (`ansibleRoot`) генерируется SSH-ключ и создаётся стартовый плейбук `bootstrap.yml`, который на всех 3 целевых машинах создаёт пользователя `deployer`, добавляет ему публичный ключ и настраивает `sudo` без пароля.

```bash
sudo apt update && sudo apt install -y ansible
ssh-keygen -t ed25519
```
* `ansible` — установка управляющего пакета Ansible на Control Node.
* `ssh-keygen` — утилита генерации пары SSH-ключей.
* `-t ed25519` — выбор современного и быстрого криптографического алгоритма Ed25519.

Файл `bootstrap.yml`:
```yaml
---
- name: Первичная настройка серверов и создание пользователя deployer
  hosts: all
  become: yes

  tasks:
    - name: 1. Создать пользователя deployer
      ansible.builtin.user:
        name: deployer
        shell: /bin/bash
        create_home: yes

    - name: 2. Добавить публичный SSH-ключ для deployer
      ansible.builtin.authorized_key:
        user: deployer
        state: present
        key: "{{ lookup('file', '/home/amp/.ssh/id_ed25519.pub') }}"

    - name: 3. Разрешить пользователю deployer выполнять sudo без пароля
      ansible.builtin.copy:
        dest: /etc/sudoers.d/deployer
        content: "deployer ALL=(ALL) NOPASSWD: ALL\n"
        owner: root
        group: root
        mode: '0440'
        validate: 'visudo -cf %s'
```
* `become: yes` — повышение привилегий на удалённой машине до `root` (через `sudo`).
* `ansible.builtin.user` — модуль управления учётными записями (`shell` задаёт оболочку Bash, `create_home: yes` создаёт `/home/deployer`).
* `ansible.builtin.authorized_key` — добавляет ключ в `~/.ssh/authorized_keys` (`state: present` гарантирует идемпотентность, `lookup('file', ...)` читает публичный ключ с Control Node).
* `ansible.builtin.copy` — записывает строку `content` в файл `/etc/sudoers.d/deployer` (отдельный файл в `sudoers.d` безопаснее правки основного `/etc/sudoers`).
* `mode: '0440'` — строгие права «только чтение для владельца и группы» (`r--r-----`), без которых служба `sudo` игнорирует файл из-за риска безопасности.
* `validate: 'visudo -cf %s'` — проверка синтаксиса временного файла (`%s`) утилитой `visudo` до его сохранения в систему.

Запуск плейбука:
```bash
ansible-playbook -i "192.168.56.102,192.168.56.103,192.168.56.104," -u amp -K bootstrap.yml
```
* `-i "IP1,IP2,IP3,"` — передача списка хостов напрямую без файла инвентаря (запятая на конце обязательна, иначе строка воспринимается как имя файла).
* `-u amp` — подключение от имени первичного администратора `amp`.
* `-K` (`--ask-become-pass`) — интерактивный запрос пароля `sudo` перед выполнением задач.

**Нюансы и разбор ошибок:**
* Если не сгенерировать ключ `id_ed25519.pub` непосредственно на Control Node до запуска плейбука, `lookup('file', ...)` завершится ошибкой, а последующее подключение под `deployer` выдаст `Permission denied (publickey,password)`.

**Пример использования:**
```bash
ansible all -i "192.168.56.102,192.168.56.103,192.168.56.104," -u deployer -b -m command -a "whoami"
```

---

## Задача 1.2: Конфигурация проекта (ansible.cfg)

Создаётся единая корневая папка проекта `~/ansible-project` и локальный конфиг `ansible.cfg`.

```bash
mkdir -p ~/ansible-project && cd ~/ansible-project
```
* `mkdir -p` — рекурсивное создание директории без ошибки, если она уже существует.

Файл `ansible.cfg`:
```ini
[defaults]
inventory = ./hosts
remote_user = deployer
host_key_checking = False
log_path = ./ansible.log
interpreter_python = auto_silent
```
* `[defaults]` — основная секция параметров конфигурации Ansible.
* `inventory = ./hosts` — указывает путь к инвентарю по умолчанию в текущей директории (позволяет не указывать флаг `-i`).
* `remote_user = deployer` — задаёт пользователя `deployer` по умолчанию для всех SSH-подключений.
* `host_key_checking = False` — отключает интерактивную проверку отпечатка ключа хоста (`yes/no`) при первом подключении к серверу.
* `log_path = ./ansible.log` — включает запись логов выполнения всех команд в файл `ansible.log` в корне проекта.
* `interpreter_python = auto_silent` — автоматически выбирает путь к Python на целевых серверах без вывода жёлтых предупреждений `[WARNING]`.

**Нюансы и разбор ошибок:**
* Ansible считывает локальный `ansible.cfg` только из текущей рабочей директории (`pwd`). Все команды проекта нужно запускать, находясь внутри `~/ansible-project`.

**Пример использования:**
```bash
ansible-config dump --only-changed
```

---

## Задача 1.3: Структурированный инвентарь (hosts)

В папке `~/ansible-project` создаётся файл `hosts` в формате INI, разделяющий машины по ролям и объединяющий их в общую группу `production`.

Файл `hosts`:
```ini
[balancers]
vm-lb ansible_host=192.168.56.102

[appservers]
vm-app ansible_host=192.168.56.103

[dbservers]
vm-db ansible_host=192.168.56.104

[production:children]
balancers
appservers
dbservers

[all:vars]
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```
* `[balancers]`, `[appservers]`, `[dbservers]` — функциональные группы хостов.
* `vm-lb ansible_host=...` — псевдоним хоста внутри Ansible с явным указанием его IP-адреса через переменную `ansible_host`.
* `[production:children]` — родительская группа (группа групп), объединяющая все три дочерние группы.
* `[all:vars]` — общие переменные, применяемые ко всем хостам инвентаря.
* `ansible_ssh_private_key_file` — явный путь к приватному SSH-ключу для аутентификации.

**Нюансы и разбор ошибок:**
* При использовании `:children` внутри секции указываются исключительно **имена групп**, а не IP-адреса или имена отдельных хостов.

**Пример использования:**
```bash
ansible-inventory --graph
```

---

## Критерий успеха (Definition of Done)

Финальная проверка работоспособности всей инфраструктуры одной командой из корня `~/ansible-project` без дополнительных флагов:

```bash
ansible production -m ping
ls -l ansible.log
```
* `production` — целевая родительская группа из файла `./hosts`.
* `-m ping` — вызов встроенного модуля `ping` (проверяет SSH-соединение, аутентификацию под `deployer` и работу Python на каждом узле).
* `ls -l ansible.log` — проверка наличия и непустого размера файла журнала выполнения.

**Пример использования:**
```bash
ansible production -m ping -o
```
