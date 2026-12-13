# Этап 5. Реализация — решение кейса «Стоматологическая клиника»

![Созданная база dental_clinic в дереве объектов pgAdmin](../../.github/assets/lesson_09/stage-5-database-created.png)

![Query Tool, подключённый к базе dental_clinic](../../.github/assets/lesson_09/stage-5-query-tool.png)

---

## 1. SQL-скрипт создания БД (DDL)

Скрипт создаёт 8 таблиц по [физической схеме](../../lesson_08/hw/stage-4.md), добавляет ограничения, индексы и два представления для отчётов. Выполняется в чистой базе PostgreSQL 17.

```sql
SET TIME ZONE 'Europe/Moscow';

BEGIN;

CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE patient (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name TEXT NOT NULL,
    phone TEXT NOT NULL,
    birth_date DATE
);

CREATE TABLE doctor (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name TEXT NOT NULL,
    specialization TEXT NOT NULL
);

CREATE TABLE work_schedule (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    doctor_id BIGINT NOT NULL REFERENCES doctor(id) ON UPDATE CASCADE ON DELETE RESTRICT,
    starts_at TIMESTAMPTZ NOT NULL,
    ends_at TIMESTAMPTZ NOT NULL,
    CONSTRAINT work_schedule_valid_interval CHECK (ends_at > starts_at),
    CONSTRAINT work_schedule_doctor_no_overlap EXCLUDE USING gist (
        doctor_id WITH =, tstzrange(starts_at, ends_at, '[)') WITH &&
    )
);

CREATE TABLE appointment (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    patient_id BIGINT NOT NULL REFERENCES patient(id) ON UPDATE CASCADE ON DELETE RESTRICT,
    doctor_id BIGINT NOT NULL REFERENCES doctor(id) ON UPDATE CASCADE ON DELETE RESTRICT,
    starts_at TIMESTAMPTZ NOT NULL,
    ends_at TIMESTAMPTZ NOT NULL,
    status TEXT NOT NULL DEFAULT 'запланирован',
    conclusion TEXT,
    CONSTRAINT appointment_valid_interval CHECK (ends_at > starts_at),
    CONSTRAINT appointment_valid_status
        CHECK (status IN ('запланирован', 'завершён', 'отменён')),
    CONSTRAINT appointment_doctor_no_overlap EXCLUDE USING gist (
        doctor_id WITH =, tstzrange(starts_at, ends_at, '[)') WITH &&
    ) WHERE (status <> 'отменён'),
    CONSTRAINT appointment_patient_no_overlap EXCLUDE USING gist (
        patient_id WITH =, tstzrange(starts_at, ends_at, '[)') WITH &&
    ) WHERE (status <> 'отменён')
);

CREATE TABLE invoice (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    appointment_id BIGINT NOT NULL UNIQUE
        REFERENCES appointment(id) ON UPDATE CASCADE ON DELETE RESTRICT,
    issued_on DATE NOT NULL,
    amount NUMERIC(12,2) NOT NULL,
    payment_status TEXT NOT NULL DEFAULT 'не оплачен',
    CONSTRAINT invoice_valid_amount CHECK (amount >= 0 AND amount <> 'NaN'::numeric),
    CONSTRAINT invoice_valid_payment_status CHECK (payment_status IN ('не оплачен', 'оплачен'))
);

CREATE TABLE procedure_record (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    appointment_id BIGINT NOT NULL REFERENCES appointment(id) ON UPDATE CASCADE ON DELETE RESTRICT,
    procedure_name TEXT NOT NULL,
    quantity INTEGER NOT NULL,
    unit_price NUMERIC(12,2) NOT NULL,
    performed_at TIMESTAMPTZ,
    note TEXT,
    CONSTRAINT procedure_record_positive_quantity CHECK (quantity > 0),
    CONSTRAINT procedure_record_valid_unit_price CHECK (unit_price >= 0 AND unit_price <> 'NaN'::numeric)
);

CREATE TABLE material_batch (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    unit TEXT NOT NULL,
    batch_number TEXT NOT NULL,
    supplier TEXT NOT NULL,
    delivered_on DATE NOT NULL,
    manufactured_on DATE,
    expires_on DATE NOT NULL,
    received_quantity NUMERIC(14,3) NOT NULL,
    stock NUMERIC(14,3) NOT NULL,
    purchase_unit_price NUMERIC(12,2) NOT NULL,
    CONSTRAINT material_batch_valid_manufacture CHECK (manufactured_on <= delivered_on),
    CONSTRAINT material_batch_valid_expiry CHECK (delivered_on <= expires_on),
    CONSTRAINT material_batch_positive_received
        CHECK (received_quantity > 0 AND received_quantity <> 'NaN'::numeric),
    CONSTRAINT material_batch_valid_stock
        CHECK (stock BETWEEN 0 AND received_quantity AND stock <> 'NaN'::numeric),
    CONSTRAINT material_batch_valid_purchase_price
        CHECK (purchase_unit_price >= 0 AND purchase_unit_price <> 'NaN'::numeric)
) WITH (fillfactor = 90);

CREATE TABLE material_usage (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    procedure_record_id BIGINT NOT NULL
        REFERENCES procedure_record(id) ON UPDATE CASCADE ON DELETE RESTRICT,
    material_batch_id BIGINT NOT NULL
        REFERENCES material_batch(id) ON UPDATE CASCADE ON DELETE RESTRICT,
    quantity NUMERIC(14,3) NOT NULL,
    used_at TIMESTAMPTZ NOT NULL,
    CONSTRAINT material_usage_positive_quantity CHECK (quantity > 0 AND quantity <> 'NaN'::numeric)
);

-- Индексы для типовых запросов
CREATE INDEX idx_appointment_patient_start ON appointment (patient_id, starts_at DESC);
CREATE INDEX idx_appointment_doctor_start ON appointment (doctor_id, starts_at);
CREATE INDEX idx_procedure_record_appointment ON procedure_record (appointment_id);
CREATE INDEX idx_material_usage_procedure ON material_usage (procedure_record_id);
CREATE INDEX idx_material_usage_batch ON material_usage (material_batch_id);

-- VIEW для типовых отчётов
CREATE VIEW v_procedure_cost AS
SELECT appointment_id, procedure_name, quantity, unit_price,
       quantity * unit_price AS total, performed_at
FROM procedure_record
WHERE performed_at IS NOT NULL;

CREATE VIEW v_material_stock AS
SELECT name, unit,
       COALESCE(SUM(stock) FILTER (WHERE CURRENT_DATE BETWEEN delivered_on AND expires_on), 0) AS stock
FROM material_batch
GROUP BY name, unit;

COMMIT;
```

![Успешное выполнение DDL в Query Tool](../../.github/assets/lesson_09/stage-5-ddl-success.png)

![Восемь таблиц после выполнения DDL](../../.github/assets/lesson_09/stage-5-tables.png)

---

## 2. SQL-скрипт начальных данных (INSERT)

Загружаются 10 пациентов, 5 врачей, 15 рабочих интервалов, 15 приёмов, 13 записей процедур, 10 счетов, 10 партий и 10 списаний. Примеры охватывают все статусы приёмов и счетов, `NULL` и списание в последний день годности. Даты считаются от дня загрузки.

```sql
BEGIN;
SET LOCAL TIME ZONE 'Europe/Moscow';

INSERT INTO patient (full_name, phone, birth_date)
SELECT 'Пациент ' || i, '+7 000 000-00-' || lpad(i::text, 2, '0'),
       CASE WHEN i < 10 THEN DATE '1985-01-01' + 365 * i END
FROM generate_series(1, 10) AS s(i)
ORDER BY i;

INSERT INTO doctor (full_name, specialization) VALUES
    ('Анна Иванова', 'Терапевт'),
    ('Борис Петров', 'Хирург'),
    ('Вера Смирнова', 'Ортодонт'),
    ('Денис Козлов', 'Терапевт'),
    ('Елена Орлова', 'Ортопед');

INSERT INTO work_schedule (doctor_id, starts_at, ends_at)
SELECT d.id, CURRENT_DATE + day_offset + TIME '09:00',
             CURRENT_DATE + day_offset + TIME '13:00'
FROM doctor d
CROSS JOIN (VALUES (-2), (-1), (1)) AS days(day_offset);

WITH visits AS (
    SELECT i, (i - 1) % 10 + 1 AS patient_id, (i - 1) % 5 + 1 AS doctor_id,
           CURRENT_DATE + CASE WHEN i <= 5 THEN -2 WHEN i <= 10 THEN -1 ELSE 1 END AS day
    FROM generate_series(1, 15) AS s(i)
)
INSERT INTO appointment (patient_id, doctor_id, starts_at, ends_at, status, conclusion)
SELECT patient_id, doctor_id, day + TIME '09:00', day + TIME '09:30',
       CASE WHEN i <= 10 THEN 'завершён' WHEN i = 15 THEN 'отменён' ELSE 'запланирован' END,
       CASE WHEN i <= 10 THEN 'Приём завершён' END
FROM visits
ORDER BY i;

INSERT INTO procedure_record (appointment_id, procedure_name, quantity, unit_price, performed_at)
SELECT id, CASE WHEN id % 2 = 1 THEN 'Осмотр' ELSE 'Профгигиена' END, 1,
       CASE WHEN id % 2 = 1 THEN 600 ELSE 1800 END, starts_at + INTERVAL '10 minutes'
FROM appointment
WHERE id BETWEEN 1 AND 10
ORDER BY id;

INSERT INTO procedure_record (appointment_id, procedure_name, quantity, unit_price, performed_at)
SELECT id, 'Рентген', CASE WHEN id = 1 THEN 2 ELSE 1 END, 400, starts_at + INTERVAL '15 minutes'
FROM appointment
WHERE id IN (1, 2)
ORDER BY id;

INSERT INTO procedure_record (appointment_id, procedure_name, quantity, unit_price)
VALUES (11, 'Осмотр', 1, 600);

INSERT INTO material_batch (name, unit, batch_number, supplier, delivered_on,
                            expires_on, received_quantity, stock, purchase_unit_price)
SELECT CASE WHEN i <= 5 THEN 'Композит' ELSE 'Анестетик' END,
       CASE WHEN i <= 5 THEN 'г' ELSE 'мл' END,
       'Д-' || i, 'Поставщик 1', CURRENT_DATE - 30,
       CASE WHEN i = 10 THEN CURRENT_DATE - 1 ELSE CURRENT_DATE + 365 END,
       20, 20, 100
FROM generate_series(1, 10) AS s(i)
ORDER BY i;

INSERT INTO material_usage (procedure_record_id, material_batch_id, quantity, used_at)
SELECT id, id, 1 + id % 3, performed_at + INTERVAL '5 minutes'
FROM procedure_record
WHERE id BETWEEN 1 AND 10
ORDER BY id;

UPDATE material_batch b
SET stock = b.received_quantity - u.total
FROM (
    SELECT material_batch_id, SUM(quantity) AS total
    FROM material_usage
    GROUP BY material_batch_id
) u
WHERE u.material_batch_id = b.id;

INSERT INTO invoice (appointment_id, issued_on, amount, payment_status)
SELECT a.id, a.starts_at::date, COALESCE(SUM(p.quantity * p.unit_price), 0),
       CASE WHEN a.id % 2 = 1 THEN 'оплачен' ELSE 'не оплачен' END
FROM appointment a
LEFT JOIN procedure_record p ON p.appointment_id = a.id AND p.performed_at IS NOT NULL
WHERE a.status = 'завершён'
GROUP BY a.id
ORDER BY a.id;

COMMIT;
```

![Десять записей в таблице patient](../../.github/assets/lesson_09/stage-5-patients.png)

![Количество строк в каждой из восьми таблиц](../../.github/assets/lesson_09/stage-5-row-counts.png)

---

## 3. Каталог запросов (решение задач из ТЗ)

### Задача 1: Приёмы по врачам

```sql
SELECT d.full_name AS doctor, a.id AS appointment_id,
       a.starts_at, p.full_name AS patient, a.status
FROM appointment a
JOIN doctor d ON d.id = a.doctor_id
JOIN patient p ON p.id = a.patient_id
WHERE a.doctor_id = 1
  AND a.starts_at >= CURRENT_DATE - 2
  AND a.starts_at < CURRENT_DATE + 2
ORDER BY a.starts_at, a.id;
```

**Что решает** — показывает историю и предстоящие приёмы выбранного врача за период.

![Приёмы врача № 1 без фильтра по датам](../../.github/assets/lesson_09/stage-5-doctor-appointments.png)

### Задача 2: Стоимость процедур

```sql
SELECT procedure_name, COUNT(*) AS records, SUM(quantity) AS units,
       ROUND(AVG(unit_price), 2) AS avg_unit_price,
       SUM(total) AS total_cost
FROM v_procedure_cost
GROUP BY procedure_name
ORDER BY total_cost DESC, procedure_name;
```

**Что решает** — показывает число записей, количество выполненных процедур, среднюю цену по записям и общую стоимость по видам.

![Стоимость выполненных процедур по видам](../../.github/assets/lesson_09/stage-5-procedure-cost.png)

### Задача 3: Остатки материалов

```sql
SELECT name, unit, stock
FROM v_material_stock
ORDER BY stock DESC, name, unit;
```

**Что решает** — показывает текущий доступный остаток каждого материала по годным партиям.

![Доступные остатки композита и анестетика](../../.github/assets/lesson_09/stage-5-material-stock.png)

### Дополнительный запрос: Ближайшие свободные интервалы

```sql
WITH params AS (
    SELECT 1 AS doctor_id, 1 AS patient_id,
           (CURRENT_DATE + 1)::timestamptz AS day_start,
           (CURRENT_DATE + 2)::timestamptz AS day_end,
           INTERVAL '30 minutes' AS duration
), slots AS (
    SELECT p.doctor_id, p.patient_id, g.starts_at, g.starts_at + p.duration AS ends_at
    FROM params p
    JOIN work_schedule w ON w.doctor_id = p.doctor_id
        AND tstzrange(w.starts_at, w.ends_at, '[)') && tstzrange(p.day_start, p.day_end, '[)')
    CROSS JOIN LATERAL generate_series(
        GREATEST(w.starts_at, p.day_start), LEAST(w.ends_at, p.day_end) - p.duration, p.duration
    ) AS g(starts_at)
)
SELECT s.starts_at, s.ends_at
FROM slots s
WHERE NOT EXISTS (
    SELECT 1 FROM appointment a
    WHERE a.status <> 'отменён'
      AND (a.doctor_id = s.doctor_id OR a.patient_id = s.patient_id)
      AND tstzrange(a.starts_at, a.ends_at, '[)') && tstzrange(s.starts_at, s.ends_at, '[)')
)
ORDER BY s.starts_at
LIMIT 5;
```

**Что решает** — находит до пяти свободных 30-минутных интервалов на завтра для врача № 1 и пациента № 1.

![Пять свободных интервалов для приёма в выводе Query Tool](../../.github/assets/lesson_09/stage-5-free-appointment-slots.png)

---

## 4. Описание проверок ограничений

Каждый проверочный запрос выполнен в отдельной транзакции с `ROLLBACK`.

| Ограничение | Проверочный запрос | Ожидаемый результат |
| --- | --- | --- |
| PK (ID пациента) | `INSERT INTO patient (id, full_name, phone) OVERRIDING SYSTEM VALUE VALUES (1, 'Тест', '+70000000000');` | Ошибка `23505` |
| FK (пациент приёма) | `UPDATE appointment SET patient_id = 999 WHERE id = 1;` | Ошибка `23503` |
| UNIQUE (один счёт на приём) | `INSERT INTO invoice (appointment_id, issued_on, amount) VALUES (1, CURRENT_DATE, 0);` | Ошибка `23505` |
| CHECK (границы рабочего интервала) | `UPDATE work_schedule SET ends_at = starts_at WHERE id = 1;` | Ошибка `23514` |
| CHECK (границы приёма) | `UPDATE appointment SET ends_at = starts_at WHERE id = 1;` | Ошибка `23514` |
| CHECK (статус приёма) | `UPDATE appointment SET status = 'неизвестен' WHERE id = 1;` | Ошибка `23514` |
| CHECK (сумма счёта) | `UPDATE invoice SET amount = -1 WHERE id = 1;` | Ошибка `23514` |
| CHECK (статус оплаты) | `UPDATE invoice SET payment_status = 'неизвестен' WHERE id = 1;` | Ошибка `23514` |
| CHECK (количество процедур) | `UPDATE procedure_record SET quantity = 0 WHERE id = 1;` | Ошибка `23514` |
| CHECK (цена процедуры) | `UPDATE procedure_record SET unit_price = -1 WHERE id = 1;` | Ошибка `23514` |
| CHECK (цена `NaN`) | `UPDATE procedure_record SET unit_price = 'NaN' WHERE id = 1;` | Ошибка `23514` |
| CHECK (дата изготовления) | `UPDATE material_batch SET manufactured_on = delivered_on + 1 WHERE id = 1;` | Ошибка `23514` |
| CHECK (срок годности) | `UPDATE material_batch SET expires_on = delivered_on - 1 WHERE id = 1;` | Ошибка `23514` |
| CHECK (количество поставки) | `UPDATE material_batch SET received_quantity = 0, stock = 0 WHERE id = 1;` | Ошибка `23514` |
| CHECK (остаток партии) | `UPDATE material_batch SET stock = -1 WHERE id = 1;` | Ошибка `23514` |
| CHECK (закупочная цена) | `UPDATE material_batch SET purchase_unit_price = -1 WHERE id = 1;` | Ошибка `23514` |
| CHECK (количество расхода) | `UPDATE material_usage SET quantity = 0 WHERE id = 1;` | Ошибка `23514` |
| EXCLUDE (рабочие интервалы) | `INSERT INTO work_schedule (doctor_id, starts_at, ends_at) SELECT doctor_id, starts_at, ends_at FROM work_schedule WHERE id = 1;` | Ошибка `23P01` |
| EXCLUDE (занят врач) | `INSERT INTO appointment (patient_id, doctor_id, starts_at, ends_at) SELECT 6, doctor_id, starts_at, ends_at FROM appointment WHERE id = 11;` | Ошибка `23P01` |
| EXCLUDE (занят пациент) | `INSERT INTO appointment (patient_id, doctor_id, starts_at, ends_at) SELECT patient_id, 5, starts_at, ends_at FROM appointment WHERE id = 11;` | Ошибка `23P01` |

### Примеры ошибок при нарушении ограничений (вывод из БД)

1. Нарушение PK (дубликат ID)

   ```text
   ERROR:  duplicate key value violates unique constraint "patient_pkey"
   DETAIL:  Key (id)=(1) already exists.
   ```

2. Нарушение FK (несуществующий пациент)

   ![Ошибка 23503 при указании несуществующего пациента](../../.github/assets/lesson_09/stage-5-error-foreign-key.png)

3. Нарушение CHECK (нулевая длительность приёма)

   ![Ошибка 23514 при нулевой длительности приёма](../../.github/assets/lesson_09/stage-5-error-check.png)

4. Нарушение UNIQUE (второй счёт за один приём)

   ![Ошибка 23505 при попытке добавить второй счёт за приём](../../.github/assets/lesson_09/stage-5-error-unique.png)

5. Нарушение EXCLUDE (пересечение приёмов врача)

   ![Ошибка 23P01 при попытке записать два приёма на одно время у врача](../../.github/assets/lesson_09/stage-5-error-overlap.png)

---

## 5. Соответствие требованиям и бизнес-правилам

| Бизнес-правило / требование | Как проверено |
| --- | --- |
| Б1: Доступ пациента и врача к данным | Приложение должно ограничивать доступ пациента его приёмами и счетами, доступ врача — его приёмами и историей записанных к нему пациентов. При переносе и отмене проверяется статус приёма и время. |
| Б2: Запись в рабочее время без конфликтов | `EXCLUDE` отклонил пересечения у врача и пациента. Свободные интервалы можно получить дополнительным запросом. Проверка будущего времени и рабочего интервала при записи и переносе предусмотрена в приложении под блокировкой врача. |
| Б3: Корректное рабочее расписание | `CHECK` и `EXCLUDE` отклонили нулевые и пересекающиеся интервалы. Все тестовые неотменённые приёмы покрыты рабочими интервалами. При изменении расписания предусмотрена прикладная проверка покрытия под блокировкой врача. |
| Б4: Неотрицательные цены и суммы | `CHECK` отклонил отрицательные значения и `NaN`. |
| Б5: Положительные количества | `CHECK` отклонил нулевое количество процедуры, поставки и расхода. |
| Б6: Корректное списание и остаток партии | `CHECK` отклонил неверные даты партии и отрицательный остаток. Сверка показала, что расходы относятся к выполненным процедурам, укладываются в срок использования партий и сходятся с остатками. В приложении предусмотрено списание и изменение остатка в одной транзакции с блокировкой партии. |
| Б7: Один счёт за завершённый приём | `UNIQUE` отклонил второй счёт. Все десять счетов относятся к завершённым приёмам, суммы совпали со стоимостью выполненных процедур. Проверка статуса при выставлении, фиксация цены и защита истории предусмотрены в приложении. |
| П1: Поиск свободного времени | GiST по интервалам врача и занятости врача и пациента. Дополнительный запрос использует условия пересечения интервалов. |
| П2: Запись, перенос и отмена приёма | Частичные `EXCLUDE` по врачу и пациенту. В их условие входят все приёмы, кроме отменённых. |
| П3: Просмотр приёмов и счетов | B-tree по врачу и пациенту с временем начала, `UNIQUE` по ID приёма в счёте. |
| П4: Списание и остаток партии | PK партии и B-tree по ссылкам списания на процедуру и партию. |
| П5: Расчёт и сохранение счёта | B-tree по ID приёма в процедурах. |

---

## 6. ER-диаграмма базы данных в pgAdmin

![ER-диаграмма восьми таблиц со связями по внешним ключам](../../.github/assets/lesson_09/stage-5-erd.png)

![Дополнительный вид схемы с полями и типами данных](../../.github/assets/lesson_09/stage-5-erd-table-layout.png)
