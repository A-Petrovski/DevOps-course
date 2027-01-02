# Контрольные вопросы: Task 8 — Стратегии Деплоя и Обработка Ошибок

## 1. В чем разница между `failed_when` (критерий сбоя) и `ignore_errors` (игнорирование сбоя)? Почему в Smoke Test используется `failed_when` + `rescue`?

**Ответ:**
* **`ignore_errors: true`** просто подавляет любую ошибку выполнения таска (даже падение сети или ошибку доступа) и заставляет плейбук идти дальше так, будто сбоя не было. Блок `rescue:` при этом **не вызывается**, так как ошибка считается проигнорированной.
* **`failed_when`** переопределяет само условие, при котором результат работы модуля считается ошибкой (например, HTTP-запрос вернул код `200`, но в теле ответа содержится текст `"ERROR"`). Такой сбой корректно перехватывается блоком `rescue:` для выполнения сценария отката.

**Практический пример:**
```yaml
- name: Run Smoke Test against local app
  ansible.builtin.uri:
    url: http://localhost
    return_content: true
  register: smoke_result
  failed_when: "'Hello from Version' not in smoke_result.content"
```

---

## 2. `max_fail_percentage`: Как обновлять кластер из 100 серверов пачками по 10% и останавливать деплой, если упали 5% узлов?

**Ответ:**
При большом парке машин `serial: 1` занимает слишком много времени, поэтому в `serial` передают процентное значение (`serial: "10%"` — по 10 машин за батч). Директива **`max_fail_percentage`** задаёт допустимый порог сбоев в процентах от общего числа хостов (или текущего батча): как только доля упавших серверов превысит заданный порог (например, `max_fail_percentage: 5`), Ansible прервёт деплой перед переходом к следующей пачке серверов.

**Практический пример:**
```yaml
- name: Canary and rolling update for 100 servers
  hosts: appservers
  serial: "10%"
  max_fail_percentage: 5
```

---

## 3. `run_once`: Как выполнить миграцию базы данных (`alembic`/`flyway`) только один раз перед стартом деплоя на все сервера, а не на каждом сервере?

**Ответ:**
Директива **`run_once: true`** (часто в паре с `delegate_to`) заставляет Ansible выполнить задачу **строго один раз** — только на первом доступном хосте из текущего батча, а не дублировать её на всех серверах группы. При использовании `serial:` в основном Play миграцию обычно выносят в отдельный предварительный `Play` или `pre_tasks` с `run_once: true`, чтобы она не запускалась повторно на каждом батче.

**Практический пример:**
```yaml
- name: Run DB migrations once before rolling deploy
  hosts: appservers
  tasks:
    - name: Apply database migrations
      ansible.builtin.command: /opt/phoenix/venv/bin/alembic upgrade head
      run_once: true
      delegate_to: "{{ groups['dbservers'][0] }}"
```

---

## 4. `wait_for_connection`: Как правильно ждать, пока сервер поднимется после полной перезагрузки (`reboot`), прежде чем продолжать выполнение плейбука?

**Ответ:**
Модуль **`ansible.builtin.wait_for_connection`** не просто проверяет открытый TCP-порт 22 (как `wait_for`), а дожидается полноценного поднятия SSH-демона, успешной аутентификации и готовности удалённого интерпретатора Python выполнять модули Ansible (при этом для плановой перезагрузки есть и специализированный модуль `ansible.builtin.reboot`, который делает перезагрузку и ожидание атомарно).

**Практический пример:**
```yaml
- name: Wait for server to become reachable and ready after reboot
  ansible.builtin.wait_for_connection:
    connect_timeout: 5
    sleep: 5
    delay: 10
    timeout: 300
```
