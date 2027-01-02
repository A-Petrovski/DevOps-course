# Контрольные вопросы: Task 9 — Культура кода и Отладка

## 1. Почему в коде, где используются модули `shell` или `command`, обязательно указывать `changed_when` (или `failed_when`)?

**Ответ:**
В отличие от декларативных модулей (`apt`, `copy`, `file`), которые сами проверяют текущее состояние системы перед действием, модули `command` и `shell` просто запускают произвольную консольную команду. Ansible не знает, внесла ли эта команда изменения на сервере или просто прочитала данные, поэтому по умолчанию **всегда** помечает такой шаг как `changed=true`. Это нарушает принцип идемпотентности и может ошибочно запускать связанные хендлеры (`notify`) при каждом прогоне. Директива `changed_when: false` (для команд чтения/проверки) или `changed_when: "'created' in cmd_out.stdout"` явно сообщает Ansible, когда именно считать состояние изменённым.

**Практический пример:**
```yaml
- name: Check current Nginx configuration syntax
  ansible.builtin.command: nginx -t
  register: nginx_test
  changed_when: false
```

---

## 2. Почему скрипты в модулях `shell`/`command` часто ломают Check Mode (`--check`) и как это исправить с помощью `check_mode: false`?

**Ответ:**
В режиме сухого прогона (`--check`) Ansible **не выполняет** задачи модулей `command` и `shell`, а пропускает их (`skipped`). Если следующий таск опирается на переменную из `register` этого пропущенного скрипта (например, `when: script_result.stdout == "ready"`), плейбук упадёт с ошибкой `dict object has no attribute 'stdout'`. Если задача `command`/`shell` только **читает** данные и не меняет систему, ей задают `check_mode: false` — тогда она выполнится по-настоящему даже в режиме `--check` и заполнит переменную `register`.

**Практический пример:**
```yaml
- name: Read current application version (safe in check mode)
  ansible.builtin.command: cat /var/www/html/index.html
  register: current_version
  changed_when: false
  check_mode: false
```

---

## 3. В чём разница между `debugger: on_failed` и `debugger: always`? Почему дебаггер нельзя оставлять включённым в продакшн-пайплайнах CI/CD?

**Ответ:**
* `debugger: on_failed` открывает интерактивную консоль `(debug)>` только в том случае, если задача завершилась с ошибкой.
* `debugger: always` ставит выполнение на паузу и открывает консоль на каждой задаче независимо от её результата (используется для пошаговой трассировки).
Оставлять директиву `debugger:` в основном коде репозитория нельзя, так как при запуске в автоматическом CI/CD (GitLab CI, Jenkins, GitHub Actions) без привязанного интерактивного терминала (TTY) при сбое плейбук зависнет в ожидании пользовательского ввода до исчерпания таймаута джобы.

**Практический пример:**
```yaml
# Включается только локально на время отладки и удаляется перед коммитом:
- name: Copy application artifact
  ansible.builtin.copy:
    src: "artifacts/{{ app_file }}"
    dest: /var/www/html/index.html
    mode: "0644"
  debugger: on_failed
```
