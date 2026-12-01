# Прототип системы мониторинга состояния пациента с анализом телеметрии и уведомлением врача

_version: 1.0, status: draft_


## 1. Наименование


Прототип системы мониторинга состояния пациента с анализом телеметрии и уведомлением врача.


## 2. Описание


Сбор показателей с датчиков, хранение в базе данных, анализ по заданным правилам и формирование уведомлений врачу/медсестре при отклонениях.


1. STM32 считывает данные с MAX30102 и DS18B20.
2. STM32 вычисляет пульс и SpO2, отправляет через Wi-Fi-модуль на backend.
3. Симулятор на Python генерирует ЭКГ-события (R-R, паузы, эпизоды).
4. Backend записывает показания в PostgreSQL.
5. Движок правил проверяет пороги, длительность, потерю сигнала.
6. При срабатывании создаётся алерт и уведомление врачу.
7. Врач/медсестра принимает и закрывает алерт; действия в аудите.


## 3. Предметная область


1. Сбор телеметрии.
2. Запись и хранение.
3. Анализ и обнаружение отклонений.
4. Оповещение.
5. Квитирование и закрытие алерта.
6. Просмотр истории и агрегатов.
7. Администрирование порогов, датчиков, пользователей.


## 4. Данные


### Таблица `patients`

| column | type | nullable | pk/unique | default | constraint |
|---|---|---|---|---|---|
| id | bigserial | false | PK |  |  |
| code | text | false | UQ |  | regex: ^P-[0-9]{3,}$ |
| age | int | true |  |  | 0 <= age <= 120 |
| bed | text | true |  |  | max_length: 32 |
| created_at | timestamptz | false |  | now() |  |


### Таблица `staff`

| column | type | nullable | pk/unique | default | constraint |
|---|---|---|---|---|---|
| id | bigserial | false | PK |  |  |
| login | text | false | UQ |  | length: 3..64; regex: ^[a-zA-Z0-9_.-]+$ |
| password_hash | text | false |  |  |  |
| role | text | false |  |  | enum: admin | doctor | nurse |
| full_name | text | false |  |  | length: 1..128 |
| is_active | boolean | false |  | true |  |
| created_at | timestamptz | false |  | now() |  |


### Таблица `devices`

| column | type | nullable | pk/unique | default | constraint |
|---|---|---|---|---|---|
| id | bigserial | false | PK |  |  |
| serial | text | false | UQ |  |  |
| patient_id | bigint | true |  |  | FK → patients.id (SET NULL) |
| firmware_version | text | true |  |  | max_length: 32 |
| status | text | false |  | offline | enum: online | offline | maintenance |
| last_seen | timestamptz | true |  |  | not_in_future: true |
| created_at | timestamptz | false |  | now() |  |


### Таблица `sensors`

| column | type | nullable | pk/unique | default | constraint |
|---|---|---|---|---|---|
| id | bigserial | false | PK |  |  |
| patient_id | bigint | false |  |  | FK → patients.id (CASCADE) |
| type | text | false |  |  | enum: heart_rate | spo2 | temperature | ecg_rr | call_button |
| unit | text | false |  |  | enum: bpm | % | °C | ms | 0/1 |
| status | text | false |  | active | enum: active | inactive |
| created_at | timestamptz | false |  | now() |  |

UNIQUE: (patient_id, type)


### Таблица `readings`

| column | type | nullable | pk/unique | default | constraint |
|---|---|---|---|---|---|
| id | bigserial | false | PK |  |  |
| sensor_id | bigint | false |  |  | FK → sensors.id (CASCADE) |
| ts | timestamptz | false |  | now() | not_more_than_now_plus: 1 minute |
| value | numeric(10,3) | false |  |  |  |
| quality | smallint | false |  | 100 | 0 <= quality <= 100 |
| raw_data | jsonb | true |  |  |  |

UNIQUE: (sensor_id, ts)


### Таблица `thresholds`

| column | type | nullable | pk/unique | default | constraint |
|---|---|---|---|---|---|
| id | bigserial | false | PK |  |  |
| sensor_id | bigint | false | UQ |  | FK → sensors.id (CASCADE) |
| min_value | numeric(10,3) | true |  |  |  |
| max_value | numeric(10,3) | true |  |  |  |
| level | text | false |  | warning | enum: warning | critical |
| duration_sec | int | false |  | 0 | duration_sec >= 0 |

CHECK: min_value < max_value, если оба заданы


### Таблица `alerts`

| column | type | nullable | pk/unique | default | constraint |
|---|---|---|---|---|---|
| id | bigserial | false | PK |  |  |
| patient_id | bigint | false |  |  | FK → patients.id (CASCADE) |
| sensor_id | bigint | false |  |  | FK → sensors.id (CASCADE) |
| reading_id | bigint | true |  |  | FK → readings.id (SET NULL) |
| rule_code | text | false |  |  | enum: HR_LOW | HR_HIGH | SPO2_LOW | TEMP_HIGH | RR_PAUSE | SENSOR_OFFLINE |
| level | text | false |  |  | enum: warning | critical |
| message | text | false |  |  | length: 1..512 |
| status | text | false |  | new | enum: new | acknowledged | resolved |
| created_at | timestamptz | false |  | now() |  |
| acknowledged_at | timestamptz | true |  |  | acknowledged_at >= created_at |
| resolved_at | timestamptz | true |  |  | resolved_at >= created_at |
| acknowledged_by | bigint | true |  |  | FK → staff.id (SET NULL) |


### Таблица `audit_log`

| column | type | nullable | pk/unique | default | constraint |
|---|---|---|---|---|---|
| id | bigserial | false | PK |  |  |
| staff_id | bigint | true |  |  | FK → staff.id (SET NULL) |
| action | text | false |  |  |  |
| entity | text | false |  |  |  |
| entity_id | bigint | true |  |  |  |
| ts | timestamptz | false |  | now() |  |
| details | jsonb | true |  |  |  |

CHECK: append_only: no UPDATE, no DELETE


## 5. Общие ограничения целостности


- **[1]** Все внешние ключи обязательны; «висячих» измерений и алертов быть не должно.
- **[2]** readings не может существовать без sensor_id.
- **[3]** alerts не может существовать без patient_id и sensor_id.
- **[4]** Для одного датчика и одного правила допускается только один открытый алерт со статусом new или acknowledged.
- **[5]** Статус алерта меняется только по цепочке new → acknowledged → resolved. Обратные переходы запрещены.
- **[6]** Если алерт в статусе new, поля acknowledged_at, resolved_at, acknowledged_by должны быть NULL.
- **[7]** Если алерт в статусе acknowledged, acknowledged_at и acknowledged_by обязательны, resolved_at — NULL.
- **[8]** Если алерт в статусе resolved, resolved_at обязателен.
- **[9]** thresholds.min_value < thresholds.max_value, если заданы оба.
- **[10]** readings.ts не может быть в будущем более чем на 1 минуту.
- **[11]** audit_log — append-only: обновление и удаление записей запрещены.
- **[12]** Персональные данные в прототипе не хранятся: только код пациента P-001, без ФИО.
- **[13]** readings хранятся 30 дней, alerts — 1 год, audit_log — 1 год.
- **[14]** Доступ к API только по токену: device-token для устройств, JWT для сотрудников.
- **[15]** Пароли хранятся только в виде хеша.


## 6. Пользовательские роли


| role | title | max | responsibility | restriction |
|---|---|---|---|---|
| admin | Администратор | 1 | Управление сотрудниками, датчиками, порогами, устройствами; просмотр аудита. | Не может удалять записи audit_log. |
| doctor | Врач | 5 | Просмотр состояния пациентов, истории, алертов; квитирование и закрытие алертов; настройка порогов в рамках прототипа. | Не может управлять пользователями. |
| nurse | Медсестра | 10 | Просмотр текущего состояния и алертов; квитирование и закрытие алертов. | Не может управлять пользователями и порогами. |
| device | Сервисный аккаунт устройства | unlimited | Только отправка измерений и heartbeat от STM32/симулятора. | Не имеет доступа к UI; не может читать данные. |


## 7. UI / API


Base path: `/api/v1`

| method | path | roles | purpose |
|---|---|---|---|
| POST | `/auth/login` | all | Вход, выдача JWT. |
| POST | `/readings` | device | Приём измерения. |
| POST | `/devices/heartbeat` | device | Отметка last_seen. |
| GET | `/patients` | doctor,nurse,admin | Список пациентов. |
| GET | `/patients/{id}/latest` | doctor,nurse,admin | Последние значения по пациенту. |
| GET | `/patients/{id}/history` | doctor,nurse,admin | История с фильтрами from, to, sensor_type, agg. |
| GET | `/patients/{id}/stats` | doctor,nurse,admin | Агрегаты по часам/суткам. |
| GET | `/alerts` | doctor,nurse,admin | Список алертов. |
| POST | `/alerts/{id}/ack` | doctor,nurse,admin | Принять алерт. |
| POST | `/alerts/{id}/resolve` | doctor,nurse,admin | Закрыть алерт. |
| GET,POST,PUT | `/admin/thresholds` | admin | Управление порогами. |
| GET,POST,PUT | `/admin/staff` | admin | Управление сотрудниками. |
| GET,POST,PUT | `/admin/devices` | admin | Управление устройствами. |


| code | condition | level |
|---|---|---|
| `HR_LOW` | HR < 50 более 10 с | critical |
| `HR_HIGH` | HR > 120 более 10 с | warning |
| `SPO2_LOW` | SpO2 < 90% | warning |
| `SPO2_LOW` | SpO2 < 85% | critical |
| `TEMP_HIGH` | температура > 38.0 °C более 5 мин | warning |
| `RR_PAUSE` | интервал R-R > 2000 мс | critical |
| `SENSOR_OFFLINE` | нет данных с датчика > 10 с | warning |


## 8. Технологии разработки


## 9. Язык программирования

- **C** — прошивка STM32
- **Python** — backend, движок правил, симулятор ЭКГ
- **JavaScript** — дашборд
- **SQL** — схема, запросы, индексы, ограничения

## 10. СУБД


## 11. Тестирование

- *unit*: Движок правил: HR_LOW, HR_HIGH, SPO2_LOW, TEMP_HIGH, RR_PAUSE, SENSOR_OFFLINE.
- *unit*: Дедупликация алертов.
- *integration*: STM32/симулятор → API → PostgreSQL.
- *api*: Коды ответов, авторизация, роли.
- *db*: FK, CHECK, UNIQUE, частичный уникальный индекс.
- *state_machine*: new → acknowledged → resolved, запрет обратных переходов.
- *stand*: MAX30102 и DS18B20 на STM32: корректность чтения, потеря связи.
- *load*: 10 устройств с частотой 1 Гц в течение 1 часа.
- *acceptance*: Сценарии из acceptance_criteria.

- **1. Норма** — Пульс 75, SpO2 98, температура 36.6 → алертов нет.
- **2. Брадикардия** — Пульс 45 более 10 с → алерт HR_LOW, critical, уведомление врачу.
- **3. Тахикардия** — Пульс 130 более 10 с → алерт HR_HIGH, warning.
- **4. Гипоксия** — SpO2 88% → алерт SPO2_LOW warning; SpO2 84% → critical.
- **5. Пауза R-R** — Интервал 2500 мс → алерт RR_PAUSE, critical.
- **6. Потеря сигнала** — Нет данных 15 с → алерт SENSOR_OFFLINE.
- **7. Дедупликация** — При повторных плохих значениях не создаётся второй открытый алерт по тому же правилу.
- **8. Жизненный цикл** — Медсестра принимает алерт → acknowledged; закрывает → resolved; действие в аудите.
- **9. Роли** — Медсестра не может управлять сотрудниками; устройство не может читать алерты.
- **10. Отказ датчика** — Отключение MAX30102 → STM32 фиксирует ошибку, backend создаёт SENSOR_OFFLINE.

## 12. Ограничения проекта


- Учебный прототип, а не медицинское изделие.
- Система не выполняет электрическую стимуляцию сердца.
- Система не ставит диагнозы; формулировки алертов — «отклонение показателя», «требуется проверка».
- Реальные персональные данные не используются.
- Применение на реальных пациентах без сертификации, клинических испытаний и защиты ПДн недопустимо.
- ЭКГ генерируется симулятором; проект демонстрирует логику анализа R-R и ЧСС, но не качество реального ЭКГ-сигнала.
