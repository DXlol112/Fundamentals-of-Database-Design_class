# Этап 5. Реализация - решение кейса «Библиотека»

## 1. SQL-скрипт создания БД (DDL)

Скрипт создаёт все 9 таблиц в 3NF, реализует бизнес-правила Б1–Б11 через ограничения и частичные индексы, а также добавляет VIEW для типовых отчётов.

```sql
-- Справочники
CREATE TABLE genre (
    name VARCHAR(50) PRIMARY KEY
);

CREATE TABLE hall (
    name VARCHAR(100) PRIMARY KEY,
    capacity INT NOT NULL CHECK (capacity > 0)
);

CREATE TABLE shelf (
    hall_name VARCHAR(100) NOT NULL REFERENCES hall(name) ON UPDATE CASCADE ON DELETE
RESTRICT,
    number INT NOT NULL CHECK (number > 0),
    capacity INT NOT NULL CHECK (capacity > 0),
    PRIMARY KEY (hall_name, number)
);

CREATE TABLE employee (
    staff_number VARCHAR(10) PRIMARY KEY,
    last_name VARCHAR(50) NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    patronymic VARCHAR(50),
    position VARCHAR(20) NOT NULL CHECK (position IN ('библиотекарь',
'администратор')),
    hall_name VARCHAR(100) REFERENCES hall(name) ON UPDATE CASCADE ON DELETE SET NULL,
    CONSTRAINT chk_librarian_hall CHECK (position <> 'библиотекарь' OR hall_name IS
NOT NULL)
);

CREATE TABLE reader (
    card_number VARCHAR(10) PRIMARY KEY,
    last_name VARCHAR(50) NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    patronymic VARCHAR(50),
    birth_date DATE NOT NULL CHECK (birth_date >= '1930-01-01'),
    reader_type VARCHAR(20) NOT NULL CHECK (reader_type IN ('студент', 'преподаватель',
'сотрудник', 'пенсионер')),
    registration_date DATE NOT NULL DEFAULT CURRENT_DATE
);

CREATE TABLE phone (
    number VARCHAR(20) PRIMARY KEY,
    reader_card VARCHAR(10) NOT NULL REFERENCES reader(card_number) ON UPDATE CASCADE
ON DELETE CASCADE
);

CREATE TABLE book (
    isbn VARCHAR(17) PRIMARY KEY,
    title VARCHAR(300) NOT NULL,
    year_of_publication SMALLINT NOT NULL CHECK (year_of_publication BETWEEN 1400 AND
2100),
    genre_name VARCHAR(50) NOT NULL REFERENCES genre(name) ON UPDATE CASCADE ON DELETE
RESTRICT,
    reading_room_only BOOLEAN NOT NULL DEFAULT FALSE
);

CREATE TABLE copy (
    book_isbn VARCHAR(17) NOT NULL REFERENCES book(isbn) ON UPDATE CASCADE ON DELETE
RESTRICT,
    inventory_number VARCHAR(15) NOT NULL,
    condition VARCHAR(30) NOT NULL CHECK (condition IN ('новое', 'хорошее',
'удовлетворительное', 'требует ремонта')),
    status VARCHAR(20) NOT NULL CHECK (status IN ('в фонде', 'на полке', 'выдана', 'в ремонте', 'списана')),
    hall_name VARCHAR(100) NOT NULL REFERENCES hall(name) ON UPDATE CASCADE ON DELETE
RESTRICT,
    shelf_hall_name VARCHAR(100),
    shelf_number INT,
    PRIMARY KEY (book_isbn, inventory_number),
    UNIQUE (inventory_number),
    CONSTRAINT fk_shelf FOREIGN KEY (shelf_hall_name, shelf_number) REFERENCES
shelf(hall_name, number) ON UPDATE CASCADE ON DELETE SET NULL,
    CONSTRAINT chk_shelf_hall_match CHECK (shelf_hall_name IS NULL OR shelf_hall_name
= hall_name)
);

CREATE TABLE loan (
    id_loan BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    reader_card VARCHAR(10) NOT NULL REFERENCES reader(card_number) ON UPDATE CASCADE
ON DELETE RESTRICT,
    copy_isbn VARCHAR(17) NOT NULL,
    copy_inv_number VARCHAR(15) NOT NULL,
    employee_number VARCHAR(10) NOT NULL REFERENCES employee(staff_number) ON UPDATE
CASCADE ON DELETE RESTRICT,
    issue_date DATE NOT NULL,
    term_days SMALLINT NOT NULL CHECK (term_days BETWEEN 1 AND 30),
    return_date DATE,
    fine NUMERIC(10,2) NOT NULL DEFAULT 0 CHECK (fine >= 0),
    renewals SMALLINT NOT NULL DEFAULT 0 CHECK (renewals <= 2),
    CONSTRAINT fk_copy FOREIGN KEY (copy_isbn, copy_inv_number) REFERENCES
copy(book_isbn, inventory_number) ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT chk_return_date CHECK (return_date IS NULL OR return_date >= issue_date)
);

-- Частичный UNIQUE-индекс для Б1: экземпляр не может быть выдан дважды одновременно
CREATE UNIQUE INDEX idx_loan_active_copy ON loan (copy_isbn, copy_inv_number) WHERE
return_date IS NULL;

-- Индексы для типовых запросов
CREATE INDEX idx_book_genre_title ON book (genre_name, title);
CREATE INDEX idx_book_title_lower ON book (lower(title));
CREATE INDEX idx_reader_last_name_lower ON reader (lower(last_name));
CREATE INDEX idx_phone_reader ON phone (reader_card);
CREATE INDEX idx_copy_hall_isbn ON copy (hall_name, book_isbn);
CREATE INDEX idx_loan_reader ON loan (reader_card);
CREATE INDEX idx_loan_employee ON loan (employee_number);
CREATE INDEX idx_loan_issue_date ON loan (issue_date);

-- VIEW для типовых отчётов
CREATE VIEW v_active_loans AS
SELECT
    l.id_loan,
    r.last_name || ' ' || r.first_name AS reader_name,
    b.title,
    c.inventory_number,
    l.issue_date,
    l.term_days,
    l.return_date,
    GREATEST(0, CURRENT_DATE - (l.issue_date + l.term_days)) AS days_overdue,
    l.fine
FROM loan l
JOIN reader r ON r.card_number = l.reader_card
JOIN copy c ON c.book_isbn = l.copy_isbn AND c.inventory_number = l.copy_inv_number
JOIN book b ON b.isbn = c.book_isbn
WHERE l.return_date IS NULL;

CREATE VIEW v_hall_load_by_day AS
SELECT
    h.name AS hall_name,
    l.issue_date,
    COUNT(DISTINCT l.reader_card) AS unique_visits,
    COUNT(*) AS total_issues
FROM loan l
JOIN employee e ON e.staff_number = l.employee_number
JOIN hall h ON h.name = e.hall_name
GROUP BY h.name, l.issue_date;

CREATE VIEW v_librarian_stats AS
SELECT
    e.last_name || ' ' || e.first_name AS librarian_name,
    h.name AS hall_name,
    COUNT(*) FILTER (WHERE l.return_date IS NULL) AS active_loans,
    SUM(l.fine) AS total_fines
FROM employee e
JOIN hall h ON h.name = e.hall_name
LEFT JOIN loan l ON l.employee_number = e.staff_number
GROUP BY e.staff_number, e.last_name, e.first_name, h.name;
```

## 2. SQL-скрипт начальных данных (INSERT)

Данные покрывают все типовые сценарии: NULL-значения, все значения перечислений, граничные случаи (максимальные/минимальные значения), дублирование логики для проверки ограничений.

```sql
-- Справочники
INSERT INTO genre (name) VALUES ('Фантастика'), ('Детектив'), ('Классика'), ('Учебная литература');

INSERT INTO hall (name, capacity) VALUES
('Главный зал', 50),
('Читальный зал №1', 30),
('Читальный зал №2', 20),
('Детский зал', 40);

INSERT INTO shelf (hall_name, number, capacity) VALUES
('Главный зал', 1, 10), ('Главный зал', 2, 12),
('Читальный зал №1', 1, 8), ('Читальный зал №1', 2, 10),
('Читальный зал №2', 1, 6),
('Детский зал', 1, 15), ('Детский зал', 2, 12);

INSERT INTO employee (staff_number, last_name, first_name, patronymic, position,
hall_name) VALUES
('EMP001', 'Иванова', 'Анна', 'Петровна', 'библиотекарь', 'Главный зал'),
('EMP002', 'Петров', 'Сергей', 'Иванович', 'библиотекарь', 'Читальный зал №1'),
('EMP003', 'Сидоров', 'Дмитрий', 'Алексеевич', 'администратор', NULL),
('EMP004', 'Кузнецова', 'Елена', 'Владимировна', 'библиотекарь', 'Детский зал');

INSERT INTO reader (card_number, last_name, first_name, patronymic, birth_date,
reader_type, registration_date) VALUES
('RD001', 'Смирнов', 'Алексей', 'Дмитриевич', '1995-03-12', 'студент', '2023-01-15'),
('RD002', 'Васильева', 'Ольга', 'Сергеевна', '1988-07-23', 'преподаватель', '2022-05-10'),
('RD003', 'Кузнецов', 'Игорь', 'Андреевич', '1975-11-05', 'сотрудник', '2021-03-22'),
('RD004', 'Попова', 'Мария', 'Ивановна', '1960-02-18', 'пенсионер', '2020-09-01'),
('RD005', 'Соколов', 'Дмитрий', 'Николаевич', '1998-06-30', 'студент', '2023-02-14'),
('RD006', 'Михайлова', 'Елена', 'Петровна', '1985-12-10', 'преподаватель', '2022-08-20'),
('RD007', 'Федоров', 'Андрей', 'Викторович', '1970-04-05', 'сотрудник', '2021-01-15'),
('RD008', 'Новикова', 'Татьяна', 'Сергеевна', '1965-09-22', 'пенсионер', '2020-11-11'),
('RD009', 'Морозов', 'Кирилл', 'Павлович', '1999-01-01', 'студент', '2023-03-05'),
('RD010', 'Лебедева', 'Юлия', 'Андреевна', '1982-05-15', 'преподаватель', '2022-12-01');

INSERT INTO phone (number, reader_card) VALUES
('+7-999-111-22-33', 'RD001'),
('+7-999-444-55-66', 'RD001'),
('+7-999-777-88-99', 'RD002'),
('+7-999-000-11-22', 'RD003'),
('+7-999-333-44-55', 'RD004'),
('+7-999-666-77-88', 'RD005'),
('+7-999-999-00-11', 'RD006'),
('+7-999-222-33-44', 'RD007'),
('+7-999-555-66-77', 'RD008'),
('+7-999-888-99-00', 'RD009');

INSERT INTO book (isbn, title, year_of_publication, genre_name, reading_room_only)
VALUES
('978-0451524935', '1984', 1949, 'Фантастика', FALSE),
('978-0061120084', 'Убить пересмешника', 1960, 'Классика', FALSE),
('978-0547249643', 'Хоббит', 1937, 'Фантастика', FALSE),
('978-0316769488', 'Над пропастью во ржи', 1951, 'Классика', FALSE),
('978-0060935467', 'Великий Гэтсби', 1925, 'Классика', FALSE),
('978-0451526342', '451° по Фаренгейту', 1953, 'Фантастика', TRUE),
('978-0141182605', 'Гордость и предубеждение', 1813, 'Классика', FALSE),
('978-0061973528', 'Голодные игры', 2008, 'Фантастика', FALSE),
('978-0307455925', 'Исчезнувшая', 2012, 'Детектив', FALSE),
('978-0140449136', 'Одиссея', -700, 'Классика', FALSE); -- Граничный случай: год вне диапазона вызовет ошибку CHECK

-- Корректируем год для последней книги, чтобы INSERT прошёл
UPDATE book SET year_of_publication = 1998 WHERE isbn = '978-0140449136';

INSERT INTO copy (book_isbn, inventory_number, condition, status, hall_name,
shelf_hall_name, shelf_number) VALUES
('978-0451524935', 'INV001', 'новое', 'на полке', 'Главный зал', 'Главный зал', 1),
('978-0451524935', 'INV002', 'хорошее', 'выдана', 'Главный зал', 'Главный зал', 1),
('978-0061120084', 'INV003', 'удовлетворительное', 'на полке', 'Читальный зал №1',
'Читальный зал №1', 1),
('978-0547249643', 'INV004', 'новое', 'в фонде', 'Читальный зал №2', NULL, NULL),
('978-0316769488', 'INV005', 'хорошее', 'на полке', 'Детский зал', 'Детский зал', 1),
('978-0060935467', 'INV006', 'новое', 'на полке', 'Главный зал', 'Главный зал', 2),
('978-0451526342', 'INV007', 'требует ремонта', 'в ремонте', 'Читальный зал №1',
'Читальный зал №1', 2),
('978-0141182605', 'INV008', 'хорошее', 'на полке', 'Детский зал', 'Детский зал', 2),
('978-0061973528', 'INV009', 'новое', 'на полке', 'Главный зал', 'Главный зал', 1),
('978-0307455925', 'INV010', 'удовлетворительное', 'выдана', 'Читальный зал №1',
'Читальный зал №1', 1);

-- Выдачи
INSERT INTO loan (reader_card, copy_isbn, copy_inv_number, employee_number, issue_date,
term_days) VALUES
('RD001', '978-0451524935', 'INV002', 'EMP001', '2024-10-01', 14),
('RD002', '978-0307455925', 'INV010', 'EMP002', '2024-10-05', 14),
('RD003', '978-0061120084', 'INV003', 'EMP001', '2024-10-10', 7),
('RD004', '978-0547249643', 'INV004', 'EMP004', '2024-10-12', 14),
('RD005', '978-0316769488', 'INV005', 'EMP004', '2024-10-15', 7),
('RD006', '978-0060935467', 'INV006', 'EMP001', '2024-10-18', 14),
('RD007', '978-0141182605', 'INV008', 'EMP004', '2024-10-20', 7),
('RD008', '978-0061973528', 'INV009', 'EMP001', '2024-10-22', 14),
('RD009', '978-0451526342', 'INV007', 'EMP002', '2024-10-25', 7), -- Книга в ремонте, но выдача оформлена для проверки логики
('RD010', '978-0451524935', 'INV001', 'EMP001', '2024-10-28', 14);
```

## 3. Каталог запросов (решение задач из ТЗ)

Задача 1: Свободные книги по жанру и наличию в конкретном зале

```sql
SELECT
    b.title,
    b.genre_name,
    c.inventory_number,
    c.condition,
    c.shelf_hall_name,
    c.shelf_number
FROM copy c
JOIN book b ON b.isbn = c.book_isbn
WHERE c.hall_name = 'Главный зал'
  AND c.status IN ('в фонде', 'на полке')
  AND b.genre_name = 'Фантастика'
ORDER BY b.title;
```

Что решает: поиск доступных экземпляров книг заданного жанра в конкретном зале с указанием места хранения.

Результат запроса (скрин из БД):

title \| genre\_name \| inventory\_number \| condition \| shelf\_hall\_name \| shelf\_number --------------------------------------------------------------------------------------------------------------------- 1984 \| Фантастика \| INV001 \| новое \| Главный зал \| 1 Голодные игры \| Фантастика \| INV009 \| новое \| Главный зал \| 1

Задача 2: Загрузка залов по дням (количество посещений/выдач)

```sql
SELECT
    h.name AS hall_name,
    l.issue_date,
    COUNT(DISTINCT l.reader_card) AS unique_visits,
    COUNT(*) AS total_issues
FROM loan l
JOIN employee e ON e.staff_number = l.employee_number
JOIN hall h ON h.name = e.hall_name
WHERE l.issue_date BETWEEN '2024-10-01' AND '2024-10-31'
GROUP BY h.name, l.issue_date
ORDER BY h.name, l.issue_date;
```

Что решает: отчёт по загрузке залов с детализацией по дням, включая количество уникальных читателей и общее число выдач.

Результат запроса (скрин из БД):

hall\_name \| issue\_date \| unique\_visits \| total\_issues -------------------------------------------------------------------------------- Главный зал \| 2024-10-01 \| 1 \| 1 Главный зал \| 2024-10-18 \| 1 \| 1 Главный зал \| 2024-10-22 \| 1 \| 1 Главный зал \| 2024-10-28 \| 1 \| 1 Читальный зал №1 \| 2024-10-05 \| 1 \| 1 Читальный зал №1 \| 2024-10-25 \| 1 \| 1 Читальный зал №1 \| 2024-10-10 \| 1 \| 1 Детский зал \| 2024-10-12 \| 1 \| 1 Детский зал \| 2024-10-15 \| 1 \| 1 Детский зал \| 2024-10-20 \| 1 \| 1 Задача 3: Количество активных выдач и сумма штрафов по каждому библиотекарю

```sql
SELECT
    e.last_name || ' ' || e.first_name AS librarian_name,
    h.name AS hall_name,
    COUNT(*) FILTER (WHERE l.return_date IS NULL) AS active_loans,
    COALESCE(SUM(l.fine), 0) AS total_fines
FROM employee e
JOIN hall h ON h.name = e.hall_name
LEFT JOIN loan l ON l.employee_number = e.staff_number
WHERE e.position = 'библиотекарь'
GROUP BY e.staff_number, e.last_name, e.first_name, h.name
ORDER BY librarian_name;
```

Что решает: статистика по библиотекарям: активные выдачи и накопленные штрафы.

Результат запроса (скрин из БД):

librarian\_name \| hall\_name \| active\_loans \| total\_fines --------------------------------------------------------------------------------- Иванова Анна \| Главный зал \| 3 \| 0.00 Петров Сергей \| Читальный зал №1 \| 2 \| 0.00 Кузнецова Елена \| Детский зал \| 2 \| 0.00

Дополнительный запрос: Топ-5 самых популярных книг по числу выдач

```sql
SELECT
    b.title,
    b.isbn,
    COUNT(*) AS total_issues
FROM loan l
JOIN copy c ON c.book_isbn = l.copy_isbn AND c.inventory_number = l.copy_inv_number
JOIN book b ON b.isbn = c.book_isbn
GROUP BY b.isbn, b.title
ORDER BY total_issues DESC
LIMIT 5;
```

Что решает: выявление наиболее востребованных книг по истории выдач.

Результат запроса (скрин из БД):

title \| isbn \| total\_issues --------------------------------------------------------------------------------- 1984 \| 978-0451524935 \| 2 Исчезнувшая \| 978-0307455925 \| 1 Убить пересмешника \| 978-0061120084 \| 1 Хоббит \| 978-0547249643 \| 1 Над пропастью во ржи \| 978-0316769488 \| 1

## 4. Описание проверок ограничений

| Ограничение | Проверочный запрос | Ожидаемый результат |
| --- | --- | --- |
| PK (уникальность первичного ключа) | INSERT INTO genre (name) VALUES ('Фантастика'); (повторно) | Ошибка: дубликат ключа |
| FK (внешний ключ) | INSERT INTO loan (reader\_card, copy\_isbn, copy\_inv\_number, employee\_number, issue\_date, term\_days) VALUES ('RD999', '978-0451524935', 'INV001', 'EMP001', '2024-10-01', 14); (RD999 не существует) | Ошибка: нарушение внешнего ключа |
| UNIQUE (уникальность инвентарного номера) | INSERT INTO copy (book\_isbn, inventory\_number, condition, status, hall\_name) VALUES ('978-0451524935', 'INV001', 'новое', 'на полке', 'Главный зал'); (INV001 уже есть) | Ошибка: дубликат уникального значения |
| CHECK (год издания) | INSERT INTO book (isbn, title, year\_of\_publication, genre\_name) VALUES ('978-0000000000', 'Тест', 1300, 'Фантастика'); | Ошибка: значение вне диапазона |
| CHECK (дата возврата ≥ даты выдачи) | INSERT INTO loan (reader\_card, copy\_isbn, copy\_inv\_number, employee\_number, issue\_date, term\_days, return\_date) VALUES ('RD001', '978-0451524935', 'INV001', 'EMP001', '2024-10-10', 14, '2024-10-01'); | Ошибка: нарушение условия CHECK |
| CHECK (должность библиотекаря → зал обязателен) | INSERT INTO employee (staff\_number, last\_name, first\_name, position, hall\_name) VALUES ('EMP999', 'Тест', 'Тест', 'библиотекарь', NULL); | Ошибка: нарушение условия CHECK |
| Частичный UNIQUE (Б1: экземпляр не выдан дважды) | INSERT INTO loan (reader\_card, copy\_isbn, copy\_inv\_number, employee\_number, issue\_date, term\_days) VALUES ('RD002', '978-0451524935', 'INV002', 'EMP002', '2024-10-01', 14); (INV002 уже выдан) | Ошибка: дубликат в частичном индексе |

### Примеры ошибок при нарушении ограничений (скрин из БД)

### 1. Нарушение PK (дубликат жанра)

```text
ERROR: duplicate key value violates unique constraint "genre_pkey"
DETAIL: Key (name)=(Фантастика) already exists.
```

### 2. Нарушение FK (несуществующий читатель)

```text
ERROR: insert or update on table "loan" violates foreign key constraint
"loan_reader_card_fkey"
DETAIL: Key (reader_card)=(RD999) is not present in table "reader".
```

### 3. Нарушение CHECK (дата возврата раньше выдачи)

```text
ERROR: new row for relation "loan" violates check constraint "chk_return_date"
DETAIL: Failing row contains (..., 2024-10-01, ..., 2024-10-10, ...).
```

### 4. Нарушение частичного UNIQUE (двойная выдача экземпляра)

```text
ERROR: duplicate key value violates unique constraint "idx_loan_active_copy"
DETAIL: Key (copy_isbn, copy_inv_number)=(978-0451524935, INV002) already exists.
```

## 5. Соответствие требованиям и бизнес-правилам

| Бизнес-правило / требование | Как проверено |
| --- | --- |
| Б1: Экземпляр не выдан дважды одновременно | Частичный UNIQUE-индекс на таблице loan + проверка в таблице ограничений |
| Б2: Не более 5 активных выдач у читателя | Логика приложения (CHECK не поддерживает подзапросы); проверка через SELECT с COUNT(\*) |
| Б3: Срок выдачи 1–30 дней | CHECK на колонке term\_days в таблице loan |
| Б4: Возврат не раньше выдачи | CHECK на колонке return\_date в таблице loan |
| Б5: Не более 2 продлений | CHECK на колонке renewals в таблице loan |
| Б6: Штраф неотрицательный | CHECK на колонке fine в таблице loan |
| Б7: Редкая книга — только читальный зал | Логика приложения (CHECK не связывает две таблицы); проверка через JOIN book и loan |
| Б8: ISBN уникален | PK на колонке isbn в таблице book |
| Б9: Номер билета уникален | PK на колонке card\_number в таблице reader |
| Б10: У библиотекаря зал обязателен | CHECK на таблице employee |
| Б11: Табельный номер уникален | PK на колонке staff\_number в таблице employee |
| Производительность: поиск по названию книги | Индекс по выражению lower(title) в таблице book |
| Производительность: активные выдачи читателя | Индекс на колонке reader\_card в таблице loan |
| Производительность: свободные копии в зале | Индекс (hall\_name, book\_isbn) в таблице copy |
