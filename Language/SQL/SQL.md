---
title: "SQL"
created: 2026-12-02 09:25
updated: 2026-12-02 09:43
---
# **SQL FULL ROADMAP — BASIC TO ADVANCED (WITH EXAMPLES)**

``Dialect used: PostgreSQL. Differences for MySQL are marked with "MySQL:" notes.``

- This roadmap goes from **zero → advanced** in 22 parts.
- Every part has: explanation → important instruction → complete SQL code.
- All examples use ONE sample database (College: departments, students, courses, enrollments), so you can run every query yourself.

---

## Table of Contents

| Level | Part | Topic |
|---|---|---|
| Beginner | 0 | Setup + Sample Database |
| Beginner | 1 | SQL Basics (concepts, categories, data types, execution order) |
| Beginner | 2 | DDL — CREATE / ALTER / DROP / Constraints / Relationships |
| Beginner | 3 | DML — INSERT / UPDATE / DELETE / UPSERT |
| Beginner | 4 | SELECT — WHERE, ORDER BY, LIMIT, DISTINCT, LIKE, IN, BETWEEN, NULL |
| Beginner | 5 | Functions — Aggregate, String, Date, Numeric, CASE, COALESCE |
| Intermediate | 6 | GROUP BY + HAVING |
| Intermediate | 7 | JOINs (INNER, LEFT, RIGHT, FULL, CROSS, SELF) |
| Intermediate | 8 | Set Operations (UNION, INTERSECT, EXCEPT) |
| Intermediate | 9 | Subqueries (scalar, IN, EXISTS, correlated, derived) |
| Intermediate | 10 | CTE (WITH) + Recursive CTE |
| Advanced | 11 | Window Functions |
| Advanced | 12 | Views + Materialized Views |
| Advanced | 13 | Indexes + EXPLAIN (Performance) |
| Advanced | 14 | Transactions, ACID, Isolation, Locks |
| Advanced | 15 | Stored Procedures, Functions, Triggers |
| Advanced | 16 | Normalization + Database Design |
| Advanced | 17 | JSON, Pivot, Full-Text Search, Partitioning, Security |
| Advanced | 18 | Real-World Query Patterns (interview favourites) |
| Practical | 19 | SQL with Python / Django |
| Practical | 20 | Practice Questions |
| Practical | 21 | 12-Week Study Plan + Projects |
| Practical | 22 | Cheat Sheet |

---

# **PART 0 — SETUP + SAMPLE DATABASE**

## 0.1 Install and Tools

``Learn with ONE database first (PostgreSQL recommended). Do not mix MySQL + PostgreSQL + SQL Server on day 1.``

- **PostgreSQL** — most powerful open-source DB, best for learning advanced SQL.
- **MySQL / MariaDB** — very common in web projects.
- **SQLite** — zero setup, good for quick practice.
- GUI tools: **DBeaver** (free, all DBs), **pgAdmin** (PostgreSQL), **MySQL Workbench**.
- Online practice (no install): db-fiddle, sqlfiddle, PostgreSQL playground.

```bash
# Ubuntu / Debian
sudo apt install postgresql postgresql-contrib
sudo -u postgres psql

# Docker (any OS)
docker run --name pg -e POSTGRES_PASSWORD=secret -p 5432:5432 -d postgres:16
docker exec -it pg psql -U postgres
```

```sql
-- Useful psql commands
-- \l            list databases
-- \c college    connect to database
-- \dt           list tables
-- \d students   describe table
-- \q            quit
```

## 0.2 Sample Database (run this once)

``Run this complete script first. All later examples depend on these 4 tables.``

```sql
CREATE DATABASE college;
-- then connect:  \c college

CREATE TABLE departments (
    dept_id    SERIAL PRIMARY KEY,
    dept_name  VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE students (
    student_id  SERIAL PRIMARY KEY,
    first_name  VARCHAR(50) NOT NULL,
    last_name   VARCHAR(50),
    email       VARCHAR(100) UNIQUE,
    dob         DATE,
    gender      CHAR(1) CHECK (gender IN ('M','F','O')),
    city        VARCHAR(50),
    dept_id     INT REFERENCES departments(dept_id),
    joined_on   DATE DEFAULT CURRENT_DATE
);

CREATE TABLE courses (
    course_id    SERIAL PRIMARY KEY,
    course_name  VARCHAR(100) NOT NULL,
    credits      INT CHECK (credits > 0),
    dept_id      INT REFERENCES departments(dept_id)
);

CREATE TABLE enrollments (
    enrollment_id  SERIAL PRIMARY KEY,
    student_id     INT NOT NULL REFERENCES students(student_id) ON DELETE CASCADE,
    course_id      INT NOT NULL REFERENCES courses(course_id),
    marks          NUMERIC(5,2),
    enrolled_on    DATE DEFAULT CURRENT_DATE,
    UNIQUE (student_id, course_id)
);

INSERT INTO departments (dept_name) VALUES
('CSE'), ('ECE'), ('MECH'), ('CIVIL');

INSERT INTO students (first_name, last_name, email, dob, gender, city, dept_id, joined_on) VALUES
('Arun',    'Kumar',   'arun@college.edu',    '2004-05-12', 'M', 'Chennai',    1, '2022-06-15'),
('Priya',   'Sharma',  'priya@college.edu',   '2003-11-03', 'F', 'Madurai',    1, '2022-06-15'),
('Karthik', 'Raj',     'karthik@college.edu', '2004-01-25', 'M', 'Coimbatore', 2, '2022-06-16'),
('Divya',   'Lakshmi', 'divya@college.edu',   '2003-08-19', 'F', 'Chennai',    2, '2022-06-16'),
('Mohan',   'Das',     'mohan@college.edu',   '2002-12-30', 'M', 'Salem',      3, '2021-06-14'),
('Sneha',   'Iyer',    'sneha@college.edu',   '2004-03-07', 'F', 'Chennai',    1, '2023-06-12'),
('Vikram',  'Singh',   'vikram@college.edu',  NULL,         'M', 'Trichy',     NULL, '2023-06-12'),
('Meena',   'Devi',    'meena@college.edu',   '2003-09-09', 'F', 'Madurai',    3, '2022-06-15');

INSERT INTO courses (course_name, credits, dept_id) VALUES
('Database Systems',        4, 1),
('Data Structures',         4, 1),
('Digital Electronics',     3, 2),
('Thermodynamics',          3, 3),
('Engineering Mathematics', 4, NULL),
('Operating Systems',       3, 1);

INSERT INTO enrollments (student_id, course_id, marks) VALUES
(1, 1, 88.50), (1, 2, 76.00), (1, 5, 91.00),
(2, 1, 92.00), (2, 2, 85.50), (2, 6, NULL),
(3, 3, 67.00), (3, 5, 72.00),
(4, 3, 81.00),
(5, 4, 58.00),
(6, 1, 79.00), (6, 6, 64.50);
```

- Student 7 (Vikram) has NULL `dob` and NULL `dept_id`, and students 7 and 8 have no enrollments. This is on purpose so you can learn NULL handling and LEFT JOIN.
- Course 5 has NULL `dept_id`, and one enrollment has NULL `marks`.

---

# **PART 1 — SQL BASICS**

## 1.1 Core Concepts

- **Database** — container of tables.
- **Table** — rows + columns (like an Excel sheet).
- **Row (record / tuple)** — one entry. **Column (field / attribute)** — one property.
- **Primary Key (PK)** — uniquely identifies a row (not NULL, no duplicates).
- **Foreign Key (FK)** — column that points to a PK in another table.
- **NULL** — means "unknown / missing". It is NOT zero and NOT empty string.
- **RDBMS** — software that stores relational data: PostgreSQL, MySQL, Oracle, SQL Server, SQLite.

## 1.2 SQL Command Categories

| Category | Full Form | Commands | Purpose |
|---|---|---|---|
| DDL | Data Definition Language | CREATE, ALTER, DROP, TRUNCATE, RENAME | Structure of tables |
| DML | Data Manipulation Language | INSERT, UPDATE, DELETE, MERGE | Change data |
| DQL | Data Query Language | SELECT | Read data |
| DCL | Data Control Language | GRANT, REVOKE | Permissions |
| TCL | Transaction Control Language | BEGIN, COMMIT, ROLLBACK, SAVEPOINT | Transactions |

## 1.3 Common Data Types

| Type | PostgreSQL | MySQL | Use |
|---|---|---|---|
| Integer | `INT`, `BIGINT`, `SMALLINT` | same | counts, IDs |
| Auto ID | `SERIAL` / `GENERATED ALWAYS AS IDENTITY` | `AUTO_INCREMENT` | primary keys |
| Decimal | `NUMERIC(10,2)` | `DECIMAL(10,2)` | money, marks (exact) |
| Float | `REAL`, `DOUBLE PRECISION` | `FLOAT`, `DOUBLE` | scientific (approx) |
| Text | `VARCHAR(n)`, `TEXT`, `CHAR(n)` | same | names, descriptions |
| Date/Time | `DATE`, `TIME`, `TIMESTAMP`, `TIMESTAMPTZ` | `DATE`, `DATETIME`, `TIMESTAMP` | dates |
| Boolean | `BOOLEAN` | `TINYINT(1)` / `BOOLEAN` | flags |
| JSON | `JSON`, `JSONB` | `JSON` | flexible data |
| UUID | `UUID` | `CHAR(36)` | global unique IDs |

``Never use FLOAT for money. Use NUMERIC / DECIMAL.``

## 1.4 Logical Order of Query Execution

``This is the MOST important concept for understanding errors like "column alias not found in WHERE".``

- You write: `SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT`
- Database runs: `FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT/OFFSET`

```sql
-- WRONG: alias "total" does not exist yet when WHERE runs
SELECT marks * 1.1 AS total FROM enrollments WHERE total > 80;

-- RIGHT: repeat the expression
SELECT marks * 1.1 AS total FROM enrollments WHERE marks * 1.1 > 80;

-- ORDER BY runs after SELECT, so alias works there
SELECT marks * 1.1 AS total FROM enrollments ORDER BY total DESC;
```

## 1.5 Style Rules

- Keywords in UPPERCASE, table/column names in lowercase_snake_case.
- End each statement with `;`
- Comments: `-- single line` and `/* multi line */`
- SQL keywords are NOT case-sensitive, but string values are: `'Chennai' <> 'chennai'` (PostgreSQL).

---

# **PART 2 — DDL (DATA DEFINITION LANGUAGE)**

## 2.1 CREATE DATABASE / SCHEMA / TABLE

```sql
CREATE DATABASE library_db;
DROP DATABASE IF EXISTS library_db;

CREATE SCHEMA hostel;           -- a namespace inside a database

CREATE TABLE IF NOT EXISTS hostel.rooms (
    room_id    SERIAL PRIMARY KEY,
    room_no    VARCHAR(10) NOT NULL UNIQUE,
    capacity   INT NOT NULL DEFAULT 2 CHECK (capacity BETWEEN 1 AND 6),
    is_ac      BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW()
);
```

- MySQL: use `AUTO_INCREMENT` instead of `SERIAL`; `CREATE SCHEMA` = `CREATE DATABASE`.
- Modern PostgreSQL: prefer `id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY`.

## 2.2 Constraints

``Constraints protect data quality at the database level. Do not rely only on application validation.``

| Constraint | Meaning |
|---|---|
| `PRIMARY KEY` | unique + not null; one per table |
| `FOREIGN KEY` | value must exist in the parent table |
| `UNIQUE` | no duplicates (NULLs allowed) |
| `NOT NULL` | value required |
| `CHECK` | custom rule, e.g. `CHECK (marks BETWEEN 0 AND 100)` |
| `DEFAULT` | value used when none is given |

```sql
CREATE TABLE fees (
    fee_id      SERIAL PRIMARY KEY,
    student_id  INT NOT NULL,
    amount      NUMERIC(10,2) NOT NULL CHECK (amount >= 0),
    paid_on     DATE DEFAULT CURRENT_DATE,
    status      VARCHAR(10) NOT NULL DEFAULT 'PENDING'
                CHECK (status IN ('PENDING','PAID','FAILED')),
    CONSTRAINT fk_fees_student
        FOREIGN KEY (student_id) REFERENCES students(student_id)
        ON DELETE CASCADE          -- delete fees when student is deleted
        ON UPDATE CASCADE
);
```

- FK actions: `CASCADE`, `SET NULL`, `SET DEFAULT`, `RESTRICT`, `NO ACTION`.

## 2.3 Relationships

- **One-to-Many (1:N)** — one department has many students (FK on the "many" side).
- **Many-to-Many (M:N)** — students ↔ courses, solved with a junction table (`enrollments`).
- **One-to-One (1:1)** — student ↔ student_profile (FK + UNIQUE).

```sql
-- One-to-One example
CREATE TABLE student_profiles (
    student_id  INT PRIMARY KEY REFERENCES students(student_id) ON DELETE CASCADE,
    bio         TEXT,
    linkedin    VARCHAR(200)
);

-- Many-to-Many junction table with composite primary key
CREATE TABLE student_clubs (
    student_id INT REFERENCES students(student_id),
    club_name  VARCHAR(50),
    PRIMARY KEY (student_id, club_name)
);
```

## 2.4 ALTER TABLE

```sql
ALTER TABLE students ADD COLUMN phone VARCHAR(15);
ALTER TABLE students ADD COLUMN is_active BOOLEAN NOT NULL DEFAULT TRUE;

ALTER TABLE students DROP COLUMN phone;

ALTER TABLE students RENAME COLUMN city TO home_city;
ALTER TABLE students RENAME COLUMN home_city TO city;
ALTER TABLE students RENAME TO learners;
ALTER TABLE learners RENAME TO students;

-- change data type (PostgreSQL)
ALTER TABLE students ALTER COLUMN last_name TYPE VARCHAR(80);
ALTER TABLE students ALTER COLUMN city SET DEFAULT 'Chennai';
ALTER TABLE students ALTER COLUMN city DROP DEFAULT;
ALTER TABLE students ALTER COLUMN last_name SET NOT NULL;
ALTER TABLE students ALTER COLUMN last_name DROP NOT NULL;

-- add / drop constraints
ALTER TABLE enrollments ADD CONSTRAINT chk_marks CHECK (marks BETWEEN 0 AND 100);
ALTER TABLE enrollments DROP CONSTRAINT chk_marks;
```

- MySQL: `ALTER TABLE students MODIFY last_name VARCHAR(80);` and `CHANGE old new type`.

## 2.5 DROP vs TRUNCATE vs DELETE

| Command | Removes | Rollback? | Resets ID counter | Speed |
|---|---|---|---|---|
| `DELETE FROM t WHERE ...` | selected rows | yes (in transaction) | no | slow on big tables |
| `TRUNCATE TABLE t` | all rows | PostgreSQL yes, MySQL no | yes (with `RESTART IDENTITY`) | very fast |
| `DROP TABLE t` | table + structure + data | PostgreSQL yes (transactional DDL) | n/a | fast |

```sql
DROP TABLE IF EXISTS fees;
TRUNCATE TABLE student_clubs RESTART IDENTITY;
TRUNCATE TABLE students, enrollments CASCADE;   -- ``dangerous``
```

---

# **PART 3 — DML (INSERT / UPDATE / DELETE)**

## 3.1 INSERT

```sql
-- single row (always list the columns)
INSERT INTO students (first_name, last_name, email, gender, city, dept_id)
VALUES ('Ravi', 'Teja', 'ravi@college.edu', 'M', 'Erode', 1);

-- multiple rows in one statement (fast)
INSERT INTO departments (dept_name) VALUES ('IT'), ('EEE');

-- insert from another query
CREATE TABLE cse_students (LIKE students INCLUDING ALL);
INSERT INTO cse_students
SELECT * FROM students WHERE dept_id = 1;

-- get the generated id back (PostgreSQL)
INSERT INTO departments (dept_name) VALUES ('BIO') RETURNING dept_id, dept_name;
```

- MySQL: use `SELECT LAST_INSERT_ID();` instead of `RETURNING`.

## 3.2 UPDATE

``ALWAYS write the WHERE clause first. UPDATE without WHERE changes EVERY row.``

```sql
UPDATE students SET city = 'Chennai' WHERE student_id = 7;

-- multiple columns
UPDATE students
SET city = 'Madurai', dept_id = 2
WHERE student_id = 7;

-- calculated update
UPDATE enrollments SET marks = marks + 5 WHERE marks < 60;

-- update using another table (PostgreSQL: UPDATE ... FROM)
UPDATE students s
SET dept_id = d.dept_id
FROM departments d
WHERE d.dept_name = 'CSE' AND s.student_id = 7;

-- MySQL equivalent:
-- UPDATE students s JOIN departments d ON d.dept_name = 'CSE'
-- SET s.dept_id = d.dept_id WHERE s.student_id = 7;
```

## 3.3 DELETE

```sql
DELETE FROM enrollments WHERE marks IS NULL;
DELETE FROM students WHERE joined_on < '2020-01-01';

-- delete using a subquery
DELETE FROM students
WHERE student_id NOT IN (SELECT DISTINCT student_id FROM enrollments);

-- return what was deleted (PostgreSQL)
DELETE FROM courses WHERE course_id = 99 RETURNING *;
```

``Safe habit: run SELECT with the same WHERE first, check the rows, then change SELECT to DELETE/UPDATE. Use BEGIN ... ROLLBACK to test (see Part 14).``

## 3.4 UPSERT (insert or update)

```sql
-- PostgreSQL
INSERT INTO enrollments (student_id, course_id, marks)
VALUES (1, 1, 90)
ON CONFLICT (student_id, course_id)
DO UPDATE SET marks = EXCLUDED.marks;

-- ignore duplicates
INSERT INTO departments (dept_name) VALUES ('CSE')
ON CONFLICT (dept_name) DO NOTHING;

-- MySQL
-- INSERT INTO enrollments (student_id, course_id, marks) VALUES (1,1,90)
-- ON DUPLICATE KEY UPDATE marks = VALUES(marks);
```

---

# **PART 4 — SELECT (QUERYING DATA)**

## 4.1 Basic SELECT

```sql
SELECT * FROM students;                              -- all columns (avoid in production)
SELECT first_name, last_name, city FROM students;    -- chosen columns
SELECT first_name AS name, city AS "Home Town" FROM students;   -- alias
SELECT first_name || ' ' || last_name AS full_name FROM students;   -- concatenation
SELECT DISTINCT city FROM students;                  -- unique values
SELECT DISTINCT city, gender FROM students;          -- unique combinations
SELECT 5 * 3 AS result, NOW() AS current_time;       -- no table needed
```

- MySQL: use `CONCAT(first_name, ' ', last_name)`; in PostgreSQL `||` or `CONCAT()` both work.

## 4.2 WHERE and Operators

| Operator | Example |
|---|---|
| `=`, `<>` or `!=`, `<`, `>`, `<=`, `>=` | `marks >= 80` |
| `AND`, `OR`, `NOT` | `city = 'Chennai' AND gender = 'F'` |
| `BETWEEN a AND b` (inclusive) | `marks BETWEEN 60 AND 80` |
| `IN (...)` | `city IN ('Chennai','Madurai')` |
| `LIKE`, `ILIKE` | `first_name LIKE 'A%'` |
| `IS NULL`, `IS NOT NULL` | `dob IS NULL` |

```sql
SELECT * FROM students WHERE city = 'Chennai';
SELECT * FROM students WHERE city = 'Chennai' AND gender = 'F';
SELECT * FROM students WHERE city = 'Chennai' OR city = 'Madurai';
SELECT * FROM students WHERE city IN ('Chennai', 'Madurai');
SELECT * FROM students WHERE city NOT IN ('Chennai', 'Madurai');
SELECT * FROM enrollments WHERE marks BETWEEN 60 AND 80;
SELECT * FROM students WHERE joined_on >= '2022-01-01' AND joined_on < '2023-01-01';

-- use parentheses to control AND/OR order
SELECT * FROM students
WHERE (city = 'Chennai' OR city = 'Madurai') AND gender = 'F';
```

## 4.3 LIKE — Pattern Matching

- `%` = any number of characters, `_` = exactly one character.
- PostgreSQL `ILIKE` = case-insensitive LIKE. In MySQL `LIKE` is case-insensitive by default.

```sql
SELECT * FROM students WHERE first_name LIKE 'A%';        -- starts with A
SELECT * FROM students WHERE first_name LIKE '%a';        -- ends with a
SELECT * FROM students WHERE first_name LIKE '%an%';      -- contains "an"
SELECT * FROM students WHERE first_name LIKE '_rya';      -- 4 letters, ends with "rya"
SELECT * FROM students WHERE email ILIKE '%COLLEGE%';     -- case-insensitive
SELECT * FROM students WHERE first_name ~ '^[A-M]';       -- regex (PostgreSQL)
```

## 4.4 NULL Handling

``NULL is not equal to anything — not even NULL. "= NULL" never works. Use IS NULL.``

```sql
SELECT * FROM students WHERE dob IS NULL;        -- correct
SELECT * FROM students WHERE dob = NULL;         -- WRONG: returns 0 rows
SELECT * FROM students WHERE dept_id IS NOT NULL;

-- NOT IN with NULL is a trap: if the list contains NULL, result is empty
SELECT * FROM courses WHERE dept_id NOT IN (1, NULL);       -- returns nothing!
SELECT * FROM courses WHERE dept_id NOT IN (SELECT dept_id FROM departments WHERE dept_id IS NOT NULL);
```

- Any arithmetic with NULL gives NULL: `5 + NULL = NULL`.
- Aggregate functions (SUM, AVG, COUNT(col)) ignore NULL values.

## 4.5 ORDER BY, LIMIT, OFFSET

```sql
SELECT * FROM students ORDER BY first_name;                  -- ascending (default)
SELECT * FROM students ORDER BY joined_on DESC;              -- descending
SELECT * FROM students ORDER BY city ASC, first_name DESC;   -- multiple columns
SELECT * FROM enrollments ORDER BY marks DESC NULLS LAST;    -- control NULL position (PostgreSQL)

SELECT * FROM students ORDER BY student_id LIMIT 3;                -- first 3
SELECT * FROM students ORDER BY student_id LIMIT 3 OFFSET 3;       -- skip 3, next 3 (pagination)
SELECT * FROM students ORDER BY student_id OFFSET 2 ROWS FETCH NEXT 3 ROWS ONLY;   -- ANSI standard
```

- SQL Server: `SELECT TOP 3 * FROM students;`  Oracle (old): `WHERE ROWNUM <= 3`.
- ``Without ORDER BY the row order is not guaranteed. Always add ORDER BY with LIMIT.``

---

# **PART 5 — FUNCTIONS**

## 5.1 Aggregate Functions

| Function | Meaning |
|---|---|
| `COUNT(*)` | number of rows (includes NULL rows) |
| `COUNT(col)` | number of non-NULL values |
| `COUNT(DISTINCT col)` | unique non-NULL values |
| `SUM`, `AVG`, `MIN`, `MAX` | ignore NULLs |
| `STRING_AGG(col, ',')` | join text values (MySQL: `GROUP_CONCAT`) |
| `ARRAY_AGG(col)` | collect into array (PostgreSQL) |

```sql
SELECT COUNT(*)                 AS total_rows,
       COUNT(marks)             AS rows_with_marks,
       COUNT(DISTINCT student_id) AS students_enrolled,
       SUM(marks)               AS total_marks,
       ROUND(AVG(marks), 2)     AS avg_marks,
       MIN(marks)               AS lowest,
       MAX(marks)               AS highest
FROM enrollments;

SELECT STRING_AGG(first_name, ', ' ORDER BY first_name) AS chennai_students
FROM students WHERE city = 'Chennai';
```

## 5.2 String Functions

```sql
SELECT UPPER('sql'), LOWER('SQL'), INITCAP('hello world');          -- INITCAP: PostgreSQL
SELECT LENGTH('database');                                          -- 8
SELECT TRIM('  hello  '), LTRIM('  hi'), RTRIM('hi  ');
SELECT SUBSTRING('database' FROM 1 FOR 4);                          -- 'data'   (also SUBSTR)
SELECT LEFT('database', 4), RIGHT('database', 4);                   -- 'data', 'base'
SELECT REPLACE('2026-12-02', '-', '/');                             -- '2026/12/02'
SELECT POSITION('base' IN 'database');                              -- 5
SELECT CONCAT('CAP', '-', 101);                                     -- 'CAP-101'
SELECT CONCAT_WS(' ', first_name, last_name) FROM students;         -- with separator
SELECT SPLIT_PART('arun@college.edu', '@', 2);                      -- 'college.edu'
SELECT LPAD('7', 3, '0');                                           -- '007'
SELECT REVERSE('abc');
SELECT REGEXP_REPLACE('a1b2c3', '[0-9]', '', 'g');                  -- 'abc'

-- practical: email domain, name initials
SELECT email, SPLIT_PART(email, '@', 2) AS domain,
       LEFT(first_name, 1) || LEFT(last_name, 1) AS initials
FROM students;
```

## 5.3 Numeric Functions

```sql
SELECT ROUND(85.456, 1), ROUND(85.5), CEIL(4.1), FLOOR(4.9), TRUNC(4.9);   -- 85.5, 86, 5, 4, 4
SELECT ABS(-10), POWER(2, 5), SQRT(49), MOD(17, 5), 17 % 5;                -- 10, 32, 7, 2, 2
SELECT GREATEST(10, 50, 30), LEAST(10, 50, 30);                           -- 50, 10
SELECT RANDOM();                                                           -- MySQL: RAND()
SELECT 10 / 3 AS int_div, 10 / 3.0 AS decimal_div, 10::NUMERIC / 3 AS cast_div;
```

``Integer division: 10 / 3 = 3 (not 3.33). Cast one side to NUMERIC to get decimals.``

## 5.4 Date and Time Functions

```sql
SELECT CURRENT_DATE, CURRENT_TIME, NOW(), CURRENT_TIMESTAMP;

-- extract parts
SELECT EXTRACT(YEAR FROM joined_on)  AS yr,
       EXTRACT(MONTH FROM joined_on) AS mon,
       EXTRACT(DOW FROM joined_on)   AS weekday     -- 0 = Sunday
FROM students;

-- arithmetic with intervals
SELECT CURRENT_DATE + INTERVAL '7 days'   AS next_week,
       CURRENT_DATE - INTERVAL '1 month'  AS last_month,
       DATE '2026-12-25' - CURRENT_DATE   AS days_to_christmas;

-- age / difference
SELECT first_name, AGE(dob) AS age_interval,
       EXTRACT(YEAR FROM AGE(dob))::INT AS age_years
FROM students WHERE dob IS NOT NULL;

-- truncate and format
SELECT DATE_TRUNC('month', joined_on) AS month_start FROM students;
SELECT TO_CHAR(joined_on, 'DD-Mon-YYYY') AS pretty_date FROM students;   -- 15-Jun-2022
SELECT TO_DATE('15/06/2022', 'DD/MM/YYYY');

-- students who joined in the last 2 years
SELECT * FROM students WHERE joined_on >= CURRENT_DATE - INTERVAL '2 years';
```

- MySQL: `DATEDIFF(d1, d2)`, `DATE_ADD(d, INTERVAL 7 DAY)`, `DATE_FORMAT(d, '%d-%b-%Y')`, `TIMESTAMPDIFF(YEAR, dob, CURDATE())`, `YEAR(d)`, `MONTH(d)`.

## 5.5 CASE — IF / ELSE in SQL

```sql
-- grade calculation
SELECT enrollment_id, marks,
       CASE
           WHEN marks IS NULL THEN 'Not Graded'
           WHEN marks >= 90   THEN 'O'
           WHEN marks >= 80   THEN 'A+'
           WHEN marks >= 70   THEN 'A'
           WHEN marks >= 60   THEN 'B'
           ELSE 'Fail'
       END AS grade
FROM enrollments;

-- simple CASE
SELECT first_name,
       CASE gender WHEN 'M' THEN 'Male' WHEN 'F' THEN 'Female' ELSE 'Other' END AS gender_text
FROM students;

-- CASE inside aggregate (conditional counting)
SELECT COUNT(*) AS total,
       SUM(CASE WHEN marks >= 60 THEN 1 ELSE 0 END) AS passed,
       SUM(CASE WHEN marks <  60 THEN 1 ELSE 0 END) AS failed
FROM enrollments WHERE marks IS NOT NULL;
```

## 5.6 NULL Functions and Type Casting

```sql
SELECT COALESCE(NULL, NULL, 'third');                   -- first non-NULL value
SELECT first_name, COALESCE(city, 'Unknown') FROM students;
SELECT COALESCE(marks, 0) FROM enrollments;             -- replace NULL with 0
SELECT NULLIF(10, 10);                                  -- NULL (returns NULL if both equal)
SELECT 100 / NULLIF(0, 0);                              -- avoids "division by zero" error -> NULL

SELECT CAST('123' AS INT), '45.5'::NUMERIC, CAST(NOW() AS DATE);
SELECT CAST(marks AS INT) FROM enrollments;
```

---

# **PART 6 — GROUP BY + HAVING**

## 6.1 GROUP BY

``Rule: every column in SELECT must either be inside an aggregate function OR appear in GROUP BY.``

- GROUP BY collapses rows with the same value into one summary row.

```sql
-- students per city
SELECT city, COUNT(*) AS total_students
FROM students
GROUP BY city
ORDER BY total_students DESC;

-- average marks per course
SELECT course_id, ROUND(AVG(marks), 2) AS avg_marks, MAX(marks) AS top_mark
FROM enrollments
GROUP BY course_id;

-- multiple grouping columns
SELECT dept_id, gender, COUNT(*) AS total
FROM students
GROUP BY dept_id, gender
ORDER BY dept_id, gender;

-- group by expression
SELECT EXTRACT(YEAR FROM joined_on) AS join_year, COUNT(*) AS admissions
FROM students
GROUP BY EXTRACT(YEAR FROM joined_on)
ORDER BY join_year;
```

## 6.2 HAVING (filter groups)

- `WHERE` filters rows BEFORE grouping. `HAVING` filters groups AFTER aggregation.

```sql
-- cities with more than 1 student
SELECT city, COUNT(*) AS total
FROM students
GROUP BY city
HAVING COUNT(*) > 1;

-- students whose average marks > 75 (WHERE removes NULL marks first, HAVING filters groups)
SELECT student_id, ROUND(AVG(marks), 2) AS avg_marks
FROM enrollments
WHERE marks IS NOT NULL
GROUP BY student_id
HAVING AVG(marks) > 75
ORDER BY avg_marks DESC;
```

## 6.3 ROLLUP, CUBE, GROUPING SETS (subtotals)

```sql
-- subtotals per dept + grand total
SELECT dept_id, gender, COUNT(*) AS total
FROM students
GROUP BY ROLLUP (dept_id, gender);

-- all combinations
SELECT dept_id, gender, COUNT(*) FROM students GROUP BY CUBE (dept_id, gender);

-- custom sets
SELECT dept_id, city, COUNT(*)
FROM students
GROUP BY GROUPING SETS ((dept_id), (city), ());
```

- MySQL: `GROUP BY dept_id, gender WITH ROLLUP`.

---

# **PART 7 — JOINS**

``JOIN = combine rows from two or more tables using a related column (usually PK = FK). Always write the ON condition, otherwise you get a Cartesian product.``

## 7.1 Types of Joins

| Join | Returns |
|---|---|
| `INNER JOIN` | only matching rows in both tables |
| `LEFT JOIN` | all rows from left + matching from right (else NULL) |
| `RIGHT JOIN` | all rows from right + matching from left |
| `FULL OUTER JOIN` | all rows from both (MySQL has no FULL JOIN; use UNION) |
| `CROSS JOIN` | every row × every row (Cartesian product) |
| `SELF JOIN` | table joined with itself |

## 7.2 INNER JOIN

```sql
-- student with department name (students without dept are dropped)
SELECT s.student_id, s.first_name, d.dept_name
FROM students s
INNER JOIN departments d ON s.dept_id = d.dept_id;

-- 4-table join: who studies what and got what marks
SELECT s.first_name, d.dept_name, c.course_name, e.marks
FROM enrollments e
JOIN students    s ON s.student_id = e.student_id
JOIN courses     c ON c.course_id  = e.course_id
JOIN departments d ON d.dept_id    = s.dept_id
ORDER BY s.first_name, c.course_name;
```

## 7.3 LEFT JOIN

```sql
-- all students, even those with no department
SELECT s.first_name, COALESCE(d.dept_name, 'No Department') AS dept
FROM students s
LEFT JOIN departments d ON d.dept_id = s.dept_id;

-- ANTI JOIN: students with NO enrollments
SELECT s.student_id, s.first_name
FROM students s
LEFT JOIN enrollments e ON e.student_id = s.student_id
WHERE e.enrollment_id IS NULL;

-- all departments + student count (departments with 0 students show 0)
SELECT d.dept_name, COUNT(s.student_id) AS total_students
FROM departments d
LEFT JOIN students s ON s.dept_id = d.dept_id
GROUP BY d.dept_name
ORDER BY total_students DESC;
```

``Use COUNT(right_table.column), not COUNT(*), with LEFT JOIN — otherwise empty groups show 1 instead of 0.``

``Filtering the right table: put the condition in ON (not WHERE), otherwise the LEFT JOIN silently becomes an INNER JOIN.``

```sql
-- keeps ALL students, only joins enrollments with marks >= 80
SELECT s.first_name, e.marks
FROM students s
LEFT JOIN enrollments e ON e.student_id = s.student_id AND e.marks >= 80;
```

## 7.4 RIGHT JOIN and FULL OUTER JOIN

```sql
SELECT d.dept_name, s.first_name
FROM students s
RIGHT JOIN departments d ON d.dept_id = s.dept_id;     -- same as departments LEFT JOIN students

-- everything from both sides
SELECT s.first_name, d.dept_name
FROM students s
FULL OUTER JOIN departments d ON d.dept_id = s.dept_id;

-- MySQL FULL JOIN workaround
-- SELECT ... FROM a LEFT JOIN b ON ... UNION SELECT ... FROM a RIGHT JOIN b ON ...
```

## 7.5 CROSS JOIN

```sql
-- every student × every course (8 × 6 = 48 rows)
SELECT s.first_name, c.course_name
FROM students s CROSS JOIN courses c;

-- real use: generate all combinations, then find the missing ones
SELECT s.first_name, c.course_name
FROM students s
CROSS JOIN courses c
LEFT JOIN enrollments e ON e.student_id = s.student_id AND e.course_id = c.course_id
WHERE e.enrollment_id IS NULL;      -- courses each student has NOT taken
```

## 7.6 SELF JOIN

```sql
-- pairs of students from the same city
SELECT a.first_name AS student1, b.first_name AS student2, a.city
FROM students a
JOIN students b ON a.city = b.city AND a.student_id < b.student_id;   -- < avoids duplicates/self pairs

-- employee–manager hierarchy (see the staff table in Part 10)
-- SELECT e.staff_name AS employee, m.staff_name AS manager
-- FROM staff e LEFT JOIN staff m ON e.manager_id = m.staff_id;
```

## 7.7 JOIN with USING / NATURAL JOIN

```sql
SELECT * FROM students JOIN departments USING (dept_id);   -- when column names are same
-- NATURAL JOIN joins on all same-named columns automatically — avoid it, it is fragile.
```

## 7.8 LATERAL JOIN (advanced)

``LATERAL lets the right side reference columns of the left side — perfect for "top N per row".``

```sql
-- top 2 marks for each student
SELECT s.first_name, t.course_id, t.marks
FROM students s
CROSS JOIN LATERAL (
    SELECT e.course_id, e.marks
    FROM enrollments e
    WHERE e.student_id = s.student_id AND e.marks IS NOT NULL
    ORDER BY e.marks DESC
    LIMIT 2
) t;
```

- MySQL 8.0.14+ supports `JOIN LATERAL` too.

---

# **PART 8 — SET OPERATIONS**

``Both queries must have the same number of columns with compatible data types.``

| Operator | Meaning | Duplicates |
|---|---|---|
| `UNION` | combine results | removed |
| `UNION ALL` | combine results | kept (faster) |
| `INTERSECT` | rows present in both | removed |
| `EXCEPT` (Oracle: `MINUS`) | rows in first, not in second | removed |

```sql
-- cities of students OR cities that we put in a list
SELECT city FROM students
UNION
SELECT 'Bangalore';

-- UNION ALL keeps duplicates
SELECT city FROM students WHERE gender = 'M'
UNION ALL
SELECT city FROM students WHERE gender = 'F';

-- students who are in both CSE and have enrollments (INTERSECT)
SELECT student_id FROM students WHERE dept_id = 1
INTERSECT
SELECT student_id FROM enrollments;

-- students with no enrollments (EXCEPT)
SELECT student_id FROM students
EXCEPT
SELECT student_id FROM enrollments;

-- combine different tables with a label column
SELECT 'STUDENT' AS type, first_name AS name FROM students
UNION ALL
SELECT 'COURSE', course_name FROM courses
ORDER BY type, name;        -- ORDER BY goes only at the very end
```

---

# **PART 9 — SUBQUERIES**

## 9.1 Scalar Subquery (returns one value)

```sql
-- enrollments above the overall average
SELECT * FROM enrollments
WHERE marks > (SELECT AVG(marks) FROM enrollments);

-- show difference from overall average
SELECT enrollment_id, marks,
       marks - (SELECT AVG(marks) FROM enrollments) AS diff_from_avg
FROM enrollments;
```

## 9.2 IN / NOT IN Subquery (returns a list)

```sql
-- students enrolled in "Database Systems"
SELECT first_name FROM students
WHERE student_id IN (
    SELECT e.student_id FROM enrollments e
    JOIN courses c ON c.course_id = e.course_id
    WHERE c.course_name = 'Database Systems'
);
```

## 9.3 EXISTS / NOT EXISTS

``Prefer EXISTS / NOT EXISTS over IN / NOT IN when the subquery can return NULL or is large.``

```sql
-- students having at least one enrollment
SELECT s.first_name FROM students s
WHERE EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id);

-- students with NO enrollment (safe against NULL)
SELECT s.first_name FROM students s
WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id);
```

## 9.4 Correlated Subquery (runs once per outer row)

```sql
-- each student's highest mark
SELECT s.first_name,
       (SELECT MAX(e.marks) FROM enrollments e WHERE e.student_id = s.student_id) AS best_mark
FROM students s;

-- enrollments higher than the average of THAT course
SELECT e.*
FROM enrollments e
WHERE e.marks > (SELECT AVG(e2.marks) FROM enrollments e2 WHERE e2.course_id = e.course_id);
```

## 9.5 ANY / ALL

```sql
SELECT * FROM enrollments
WHERE marks > ALL (SELECT marks FROM enrollments WHERE course_id = 3);   -- higher than every mark in course 3

SELECT * FROM enrollments
WHERE marks > ANY (SELECT marks FROM enrollments WHERE course_id = 3);   -- higher than at least one
```

## 9.6 Derived Table (subquery in FROM)

``A subquery in FROM must have an alias.``

```sql
SELECT dept_name, avg_marks
FROM (
    SELECT d.dept_name, ROUND(AVG(e.marks), 2) AS avg_marks
    FROM enrollments e
    JOIN students s ON s.student_id = e.student_id
    JOIN departments d ON d.dept_id = s.dept_id
    GROUP BY d.dept_name
) AS dept_summary
WHERE avg_marks > 70;
```

---

# **PART 10 — CTE (WITH CLAUSE)**

## 10.1 Basic CTE

- CTE = Common Table Expression = a named temporary result that makes long queries readable.
- Think of it as "a variable that holds a table" for one query.

```sql
WITH student_avg AS (
    SELECT student_id, ROUND(AVG(marks), 2) AS avg_marks
    FROM enrollments
    WHERE marks IS NOT NULL
    GROUP BY student_id
)
SELECT s.first_name, sa.avg_marks
FROM student_avg sa
JOIN students s ON s.student_id = sa.student_id
WHERE sa.avg_marks > 75
ORDER BY sa.avg_marks DESC;
```

## 10.2 Multiple CTEs

```sql
WITH
dept_avg AS (
    SELECT s.dept_id, AVG(e.marks) AS avg_marks
    FROM enrollments e JOIN students s ON s.student_id = e.student_id
    GROUP BY s.dept_id
),
overall AS (
    SELECT AVG(marks) AS avg_all FROM enrollments
)
SELECT d.dept_name, ROUND(da.avg_marks, 2) AS dept_avg, ROUND(o.avg_all, 2) AS overall_avg,
       CASE WHEN da.avg_marks > o.avg_all THEN 'Above' ELSE 'Below' END AS status
FROM dept_avg da
JOIN departments d ON d.dept_id = da.dept_id
CROSS JOIN overall o;
```

## 10.3 Data-Modifying CTE (PostgreSQL)

```sql
-- move rows: delete from one table and insert into another in one statement
CREATE TABLE enrollments_archive (LIKE enrollments INCLUDING ALL);

WITH moved AS (
    DELETE FROM enrollments WHERE marks < 40 RETURNING *
)
INSERT INTO enrollments_archive SELECT * FROM moved;
```

## 10.4 Recursive CTE (hierarchies, trees, series)

``A recursive CTE has 2 parts joined with UNION ALL: (1) anchor query = starting rows, (2) recursive query = refers to the CTE itself. Always include a stopping condition.``

```sql
-- generate numbers 1..10
WITH RECURSIVE nums AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM nums WHERE n < 10
)
SELECT n FROM nums;

-- organisation hierarchy
CREATE TABLE staff (
    staff_id   INT PRIMARY KEY,
    staff_name VARCHAR(50),
    manager_id INT REFERENCES staff(staff_id)
);
INSERT INTO staff VALUES
(1, 'Principal',   NULL),
(2, 'HOD CSE',     1),
(3, 'HOD ECE',     1),
(4, 'Prof. Ravi',  2),
(5, 'Prof. Anu',   2),
(6, 'Asst. Kiran', 4);

WITH RECURSIVE org AS (
    SELECT staff_id, staff_name, manager_id, 0 AS level, staff_name::TEXT AS path
    FROM staff WHERE manager_id IS NULL
    UNION ALL
    SELECT s.staff_id, s.staff_name, s.manager_id, o.level + 1, o.path || ' > ' || s.staff_name
    FROM staff s
    JOIN org o ON s.manager_id = o.staff_id
)
SELECT level, path FROM org ORDER BY path;
-- Principal
-- Principal > HOD CSE
-- Principal > HOD CSE > Prof. Anu
-- Principal > HOD CSE > Prof. Ravi
-- Principal > HOD CSE > Prof. Ravi > Asst. Kiran
-- Principal > HOD ECE

-- calendar: every date of December 2026
WITH RECURSIVE days AS (
    SELECT DATE '2026-12-01' AS d
    UNION ALL
    SELECT d + 1 FROM days WHERE d < DATE '2026-12-31'
)
SELECT d, TO_CHAR(d, 'Dy') AS day_name FROM days;
```

- MySQL 8.0+ also supports `WITH RECURSIVE` (omit the `::TEXT` cast).

---

# **PART 11 — WINDOW FUNCTIONS**

``Window functions calculate over a set of rows WITHOUT collapsing them (unlike GROUP BY). Syntax: function() OVER (PARTITION BY ... ORDER BY ... frame)``

- `PARTITION BY` = split into groups (optional).
- `ORDER BY` = order inside each group.
- They are allowed only in SELECT and ORDER BY (not in WHERE — wrap in a CTE/subquery to filter).

## 11.1 Ranking Functions

| Function | Behaviour on ties |
|---|---|
| `ROW_NUMBER()` | 1,2,3,4 — always unique |
| `RANK()` | 1,2,2,4 — gaps after ties |
| `DENSE_RANK()` | 1,2,2,3 — no gaps |
| `NTILE(n)` | split into n equal buckets |
| `PERCENT_RANK()`, `CUME_DIST()` | relative position |

```sql
SELECT e.enrollment_id, e.course_id, e.marks,
       ROW_NUMBER() OVER (ORDER BY marks DESC) AS row_no,
       RANK()       OVER (ORDER BY marks DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY marks DESC) AS dense_rnk
FROM enrollments e
WHERE marks IS NOT NULL;

-- rank within each course
SELECT course_id, student_id, marks,
       RANK() OVER (PARTITION BY course_id ORDER BY marks DESC) AS rank_in_course
FROM enrollments
WHERE marks IS NOT NULL;

-- quartiles
SELECT student_id, marks, NTILE(4) OVER (ORDER BY marks DESC) AS quartile
FROM enrollments WHERE marks IS NOT NULL;
```

## 11.2 Top-N per Group (very common interview question)

```sql
-- top scorer in each course
WITH ranked AS (
    SELECT e.course_id, e.student_id, e.marks,
           ROW_NUMBER() OVER (PARTITION BY e.course_id ORDER BY e.marks DESC) AS rn
    FROM enrollments e
    WHERE e.marks IS NOT NULL
)
SELECT c.course_name, s.first_name, r.marks
FROM ranked r
JOIN courses  c ON c.course_id  = r.course_id
JOIN students s ON s.student_id = r.student_id
WHERE r.rn = 1;
```

## 11.3 Aggregates as Window Functions

```sql
SELECT enrollment_id, course_id, marks,
       AVG(marks) OVER (PARTITION BY course_id)                    AS course_avg,
       marks - AVG(marks) OVER (PARTITION BY course_id)            AS diff_from_course_avg,
       SUM(marks) OVER ()                                          AS grand_total,
       ROUND(100.0 * marks / SUM(marks) OVER (), 2)                AS pct_of_total
FROM enrollments
WHERE marks IS NOT NULL;
```

## 11.4 Running Totals and Moving Averages (Frames)

```sql
-- running total ordered by date
SELECT enrolled_on, marks,
       SUM(marks) OVER (ORDER BY enrollment_id) AS running_total
FROM enrollments WHERE marks IS NOT NULL;

-- moving average of current + previous 2 rows
SELECT enrollment_id, marks,
       ROUND(AVG(marks) OVER (
           ORDER BY enrollment_id
           ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ), 2) AS moving_avg_3
FROM enrollments WHERE marks IS NOT NULL;
```

- Frame options: `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, `... N PRECEDING AND N FOLLOWING`, `RANGE`, `GROUPS`.
- ``When you add ORDER BY inside OVER, the default frame becomes "start to current row" — that is why SUM gives a running total.``

## 11.5 LAG / LEAD / FIRST_VALUE / LAST_VALUE

```sql
SELECT enrollment_id, marks,
       LAG(marks)  OVER (ORDER BY enrollment_id)      AS previous_mark,
       LEAD(marks) OVER (ORDER BY enrollment_id)      AS next_mark,
       marks - LAG(marks, 1, 0) OVER (ORDER BY enrollment_id) AS change_from_prev,
       FIRST_VALUE(marks) OVER (PARTITION BY course_id ORDER BY marks DESC) AS course_best,
       LAST_VALUE(marks)  OVER (
           PARTITION BY course_id ORDER BY marks DESC
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS course_lowest
FROM enrollments WHERE marks IS NOT NULL;
```

## 11.6 Named Windows

```sql
SELECT course_id, marks,
       RANK()       OVER w AS rnk,
       AVG(marks)   OVER w AS avg_in_course
FROM enrollments
WHERE marks IS NOT NULL
WINDOW w AS (PARTITION BY course_id ORDER BY marks DESC);
```

## 11.7 Filtering on Window Results

```sql
-- students whose average rank is in top 3 overall
WITH avg_marks AS (
    SELECT student_id, AVG(marks) AS avg_m FROM enrollments
    WHERE marks IS NOT NULL GROUP BY student_id
),
ranked AS (
    SELECT student_id, avg_m, DENSE_RANK() OVER (ORDER BY avg_m DESC) AS rnk FROM avg_marks
)
SELECT s.first_name, ROUND(r.avg_m, 2) AS avg_marks, r.rnk
FROM ranked r JOIN students s USING (student_id)
WHERE r.rnk <= 3;
```

---

# **PART 12 — VIEWS + MATERIALIZED VIEWS**

## 12.1 View (saved query)

- A view stores the query, not the data. It simplifies complex joins and restricts column access.

```sql
CREATE OR REPLACE VIEW v_student_marks AS
SELECT s.student_id, s.first_name, d.dept_name, c.course_name, e.marks
FROM enrollments e
JOIN students    s ON s.student_id = e.student_id
JOIN courses     c ON c.course_id  = e.course_id
LEFT JOIN departments d ON d.dept_id = s.dept_id;

SELECT * FROM v_student_marks WHERE dept_name = 'CSE';

DROP VIEW IF EXISTS v_student_marks;
```

- Simple views (single table, no aggregates) are updatable. Add `WITH CHECK OPTION` to block inserts that would disappear from the view.

```sql
CREATE VIEW v_cse_students AS
SELECT * FROM students WHERE dept_id = 1
WITH CHECK OPTION;
```

## 12.2 Materialized View (stored result — PostgreSQL)

``Use it for slow reports/dashboards. The data is a snapshot — you must REFRESH it.``

```sql
CREATE MATERIALIZED VIEW mv_dept_report AS
SELECT d.dept_name, COUNT(DISTINCT s.student_id) AS students, ROUND(AVG(e.marks), 2) AS avg_marks
FROM departments d
LEFT JOIN students s ON s.dept_id = d.dept_id
LEFT JOIN enrollments e ON e.student_id = s.student_id
GROUP BY d.dept_name;

CREATE UNIQUE INDEX ON mv_dept_report (dept_name);        -- needed for CONCURRENTLY
REFRESH MATERIALIZED VIEW mv_dept_report;
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_dept_report;     -- no read lock
```

- MySQL has no materialized views (use a summary table + scheduled event).

---

# **PART 13 — INDEXES + PERFORMANCE**

## 13.1 What is an Index?

- Index = sorted lookup structure (usually a B-Tree), like the index at the back of a book.
- Speeds up: `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`. Slows down: `INSERT/UPDATE/DELETE` (index must be updated) and uses disk space.
- PRIMARY KEY and UNIQUE automatically create an index. Foreign keys are NOT indexed automatically in PostgreSQL.

``Index the columns you filter, join and sort on. Do not index everything.``

```sql
CREATE INDEX idx_students_city ON students (city);
CREATE UNIQUE INDEX idx_students_email ON students (email);

-- composite index: order matters (leftmost prefix rule)
CREATE INDEX idx_enroll_student_course ON enrollments (student_id, course_id);
-- helps: WHERE student_id = ?  and  WHERE student_id = ? AND course_id = ?
-- does NOT help: WHERE course_id = ?  alone

-- partial index (index only some rows)
CREATE INDEX idx_enroll_pending ON enrollments (student_id) WHERE marks IS NULL;

-- expression index
CREATE INDEX idx_students_lower_email ON students (LOWER(email));
-- now this uses the index:  WHERE LOWER(email) = 'arun@college.edu'

-- build without blocking writes
CREATE INDEX CONCURRENTLY idx_fk_course ON enrollments (course_id);

DROP INDEX idx_students_city;
```

## 13.2 Index Types (PostgreSQL)

| Type | Best for |
|---|---|
| B-Tree (default) | `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, prefix `LIKE 'abc%'` |
| Hash | only `=` |
| GIN | JSONB, arrays, full-text search |
| GiST | geometry / ranges / nearest-neighbour |
| BRIN | huge append-only tables (time-series) |

## 13.3 EXPLAIN — Read the Query Plan

```sql
EXPLAIN SELECT * FROM students WHERE city = 'Chennai';
EXPLAIN ANALYZE SELECT * FROM students WHERE city = 'Chennai';          -- actually runs it
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM enrollments WHERE student_id = 1;
```

- `Seq Scan` = reads whole table (OK for small tables; bad for large ones with selective filters).
- `Index Scan` / `Index Only Scan` / `Bitmap Heap Scan` = index used.
- Compare estimated rows vs actual rows. Huge difference means stale statistics → run `ANALYZE students;`
- ``EXPLAIN ANALYZE on UPDATE/DELETE really executes it — wrap in BEGIN ... ROLLBACK.``
- MySQL: `EXPLAIN SELECT ...;` and `EXPLAIN ANALYZE` (8.0.18+).

## 13.4 Query Optimisation Checklist

- Select only needed columns — avoid `SELECT *`.
- Filter early with `WHERE`; avoid functions on indexed columns:

```sql
-- BAD: function on column blocks the normal index
SELECT * FROM students WHERE EXTRACT(YEAR FROM joined_on) = 2022;
-- GOOD: range condition uses the index
SELECT * FROM students WHERE joined_on >= '2022-01-01' AND joined_on < '2023-01-01';

-- BAD: leading wildcard cannot use B-Tree
SELECT * FROM students WHERE first_name LIKE '%run';
-- GOOD: prefix match
SELECT * FROM students WHERE first_name LIKE 'Aru%';
```

- Use `EXISTS` instead of `IN` for large subqueries; use `UNION ALL` instead of `UNION` when duplicates do not matter.
- Index foreign key columns used in joins.
- Avoid `OFFSET` on large pages — use keyset pagination (Part 18).
- Run `VACUUM ANALYZE` regularly (PostgreSQL autovacuum does this automatically).
- Use `LIMIT` while exploring big tables.

---

# **PART 14 — TRANSACTIONS**

## 14.1 ACID

- **A**tomicity — all steps succeed or none do.
- **C**onsistency — database moves from one valid state to another (constraints hold).
- **I**solation — concurrent transactions do not see each other's half-done work.
- **D**urability — committed data survives crashes.

## 14.2 Basic Transaction

```sql
BEGIN;                                   -- MySQL: START TRANSACTION;

UPDATE enrollments SET marks = marks + 5 WHERE student_id = 1 AND course_id = 1;
UPDATE enrollments SET marks = marks - 5 WHERE student_id = 2 AND course_id = 1;   -- both steps succeed together

COMMIT;                                  -- save permanently
-- or
ROLLBACK;                                -- undo everything since BEGIN
```

``Use BEGIN ... ROLLBACK as a safety net when testing DELETE/UPDATE.``

```sql
BEGIN;
DELETE FROM enrollments WHERE marks < 60;
SELECT COUNT(*) FROM enrollments;        -- verify
ROLLBACK;                                -- undo, nothing deleted
```

## 14.3 SAVEPOINT

```sql
BEGIN;
INSERT INTO departments (dept_name) VALUES ('AI');
SAVEPOINT after_ai;
INSERT INTO departments (dept_name) VALUES ('CSE');      -- fails (duplicate)
ROLLBACK TO SAVEPOINT after_ai;                          -- undo only the failed part
COMMIT;                                                  -- 'AI' is saved
```

- In PostgreSQL, after an error inside a transaction you must `ROLLBACK` (or `ROLLBACK TO SAVEPOINT`) before running anything else.

## 14.4 Isolation Levels

| Level | Dirty Read | Non-repeatable Read | Phantom Read |
|---|---|---|---|
| READ UNCOMMITTED | possible (PostgreSQL treats it as READ COMMITTED) | possible | possible |
| READ COMMITTED (PostgreSQL default) | no | possible | possible |
| REPEATABLE READ (MySQL InnoDB default) | no | no | possible (no in PostgreSQL) |
| SERIALIZABLE | no | no | no |

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT AVG(marks) FROM enrollments;
-- ... other sessions change data meanwhile; this transaction still sees the same snapshot ...
COMMIT;

SHOW transaction_isolation;
```

## 14.5 Locking

```sql
-- lock the row so nobody else changes it until you commit (prevents lost updates)
BEGIN;
SELECT * FROM enrollments WHERE enrollment_id = 1 FOR UPDATE;
UPDATE enrollments SET marks = 95 WHERE enrollment_id = 1;
COMMIT;

SELECT * FROM enrollments WHERE marks IS NULL FOR UPDATE SKIP LOCKED LIMIT 1;   -- job-queue pattern
SELECT * FROM enrollments WHERE enrollment_id = 1 FOR UPDATE NOWAIT;            -- error instead of waiting
```

- **Deadlock** — two transactions wait for each other's locks; the database kills one. Prevent it by always updating tables/rows in the same order and keeping transactions short.
- Optimistic locking (version column) vs pessimistic locking (`FOR UPDATE`) — both are valid designs.

```sql
-- optimistic locking pattern (needs a version column)
ALTER TABLE enrollments ADD COLUMN version INT NOT NULL DEFAULT 1;

UPDATE enrollments SET marks = 95, version = version + 1
WHERE enrollment_id = 1 AND version = 3;       -- 0 rows updated => someone else changed it
```

---

# **PART 15 — STORED PROCEDURES, FUNCTIONS, TRIGGERS**

## 15.1 Functions (return a value)

```sql
-- scalar function (SQL language)
CREATE OR REPLACE FUNCTION grade_of(m NUMERIC) RETURNS TEXT AS $$
    SELECT CASE
        WHEN m IS NULL THEN 'NA'
        WHEN m >= 90 THEN 'O'
        WHEN m >= 80 THEN 'A+'
        WHEN m >= 70 THEN 'A'
        WHEN m >= 60 THEN 'B'
        ELSE 'F'
    END;
$$ LANGUAGE sql IMMUTABLE;

SELECT enrollment_id, marks, grade_of(marks) FROM enrollments;

-- PL/pgSQL function with logic, variables, IF
CREATE OR REPLACE FUNCTION student_avg(p_student_id INT) RETURNS NUMERIC AS $$
DECLARE
    v_avg NUMERIC;
BEGIN
    SELECT AVG(marks) INTO v_avg FROM enrollments WHERE student_id = p_student_id;
    IF v_avg IS NULL THEN
        RETURN 0;
    END IF;
    RETURN ROUND(v_avg, 2);
END;
$$ LANGUAGE plpgsql;

SELECT student_avg(1);

-- table-returning function
CREATE OR REPLACE FUNCTION top_students(p_limit INT)
RETURNS TABLE (student_id INT, first_name VARCHAR, avg_marks NUMERIC) AS $$
    SELECT s.student_id, s.first_name, ROUND(AVG(e.marks), 2)
    FROM students s JOIN enrollments e ON e.student_id = s.student_id
    GROUP BY s.student_id, s.first_name
    ORDER BY AVG(e.marks) DESC NULLS LAST
    LIMIT p_limit;
$$ LANGUAGE sql;

SELECT * FROM top_students(3);
```

## 15.2 Stored Procedures (do actions, can control transactions)

```sql
CREATE OR REPLACE PROCEDURE enroll_student(p_student INT, p_course INT)
LANGUAGE plpgsql AS $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM students WHERE student_id = p_student) THEN
        RAISE EXCEPTION 'Student % does not exist', p_student;
    END IF;

    INSERT INTO enrollments (student_id, course_id) VALUES (p_student, p_course);
    RAISE NOTICE 'Student % enrolled in course %', p_student, p_course;
END;
$$;

CALL enroll_student(7, 1);
```

- MySQL syntax uses `DELIMITER $$ CREATE PROCEDURE name(IN p INT) BEGIN ... END $$ DELIMITER ;` and `CALL name(7);`

## 15.3 Triggers (run automatically on INSERT / UPDATE / DELETE)

``Triggers hide logic — use them for auditing, timestamps and integrity rules only, not for business workflows.``

```sql
-- audit table
CREATE TABLE marks_audit (
    audit_id      SERIAL PRIMARY KEY,
    enrollment_id INT,
    old_marks     NUMERIC(5,2),
    new_marks     NUMERIC(5,2),
    changed_at    TIMESTAMP DEFAULT NOW()
);

-- trigger function
CREATE OR REPLACE FUNCTION log_marks_change() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.marks IS DISTINCT FROM OLD.marks THEN
        INSERT INTO marks_audit (enrollment_id, old_marks, new_marks)
        VALUES (OLD.enrollment_id, OLD.marks, NEW.marks);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- attach it
CREATE TRIGGER trg_marks_audit
AFTER UPDATE ON enrollments
FOR EACH ROW
EXECUTE FUNCTION log_marks_change();

UPDATE enrollments SET marks = 95 WHERE enrollment_id = 1;
SELECT * FROM marks_audit;

DROP TRIGGER trg_marks_audit ON enrollments;
```

```sql
-- auto "updated_at" timestamp (BEFORE trigger changes the new row)
ALTER TABLE students ADD COLUMN updated_at TIMESTAMP DEFAULT NOW();

CREATE OR REPLACE FUNCTION set_updated_at() RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at := NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_students_updated
BEFORE UPDATE ON students
FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

- Timing: `BEFORE` / `AFTER` / `INSTEAD OF` (views). Events: `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`. Level: `FOR EACH ROW` or `FOR EACH STATEMENT`.
- Inside triggers: `NEW` = new row, `OLD` = old row.

---

# **PART 16 — NORMALIZATION + DATABASE DESIGN**

## 16.1 Why Normalize?

- Remove duplicate data, avoid update/insert/delete anomalies, keep data consistent.

## 16.2 Normal Forms with Example

**Unnormalized table**

| student | courses | dept | dept_head |
|---|---|---|---|
| Arun | DBMS, DS | CSE | Dr. Ravi |
| Priya | DBMS | CSE | Dr. Ravi |

- **1NF** — each cell holds ONE value, no repeating groups. → split `courses` into separate rows.
- **2NF** — 1NF + no partial dependency (non-key column depends on the WHOLE composite key). → move course details out of (student, course) table.
- **3NF** — 2NF + no transitive dependency (non-key column must not depend on another non-key column). → `dept_head` depends on `dept`, so move it into the `departments` table.
- **BCNF** — every determinant is a candidate key (stricter 3NF).
- 4NF / 5NF — multi-valued and join dependencies (rare in practice).

```sql
-- After normalization (3NF)
-- departments(dept_id PK, dept_name, dept_head)
-- students(student_id PK, name, dept_id FK)
-- courses(course_id PK, course_name)
-- enrollments(student_id FK, course_id FK, marks)   PK(student_id, course_id)
```

## 16.3 Denormalization

- Sometimes duplicate data on purpose for speed (reporting tables, counters, caches). Do it only after measuring a real performance problem.

## 16.4 Design Best Practices

- Every table has a primary key; prefer a surrogate key (`id`) plus a UNIQUE constraint on the natural key.
- Use proper data types (DATE for dates, NUMERIC for money, BOOLEAN for flags).
- Name consistently: plural table names (`students`), `snake_case`, FK named `<table>_id`.
- Add `created_at`, `updated_at` columns; consider soft delete (`is_deleted` / `deleted_at`).
- Never store comma-separated lists in one column.
- Never store passwords in plain text (hash them in the application).
- Index foreign keys; add `CHECK` constraints for business rules.
- Draw an ER diagram (entities, relationships, cardinality) before creating tables.

---

# **PART 17 — ADVANCED FEATURES**

## 17.1 JSON / JSONB (PostgreSQL)

``Use JSONB (binary, indexable) instead of JSON in PostgreSQL.``

```sql
CREATE TABLE student_activity (
    id         SERIAL PRIMARY KEY,
    student_id INT REFERENCES students(student_id),
    details    JSONB
);

INSERT INTO student_activity (student_id, details) VALUES
(1, '{"type": "hackathon", "rank": 2, "skills": ["python", "sql"], "team": {"size": 4}}'),
(2, '{"type": "workshop",  "rank": null, "skills": ["django"], "team": {"size": 1}}');

SELECT details -> 'type'           AS type_json,       -- returns JSON  ("hackathon")
       details ->> 'type'          AS type_text,       -- returns TEXT   hackathon
       details -> 'team' ->> 'size' AS team_size,
       details #>> '{skills,0}'    AS first_skill
FROM student_activity;

SELECT * FROM student_activity WHERE details ->> 'type' = 'hackathon';
SELECT * FROM student_activity WHERE details @> '{"type": "workshop"}';     -- contains
SELECT * FROM student_activity WHERE details -> 'skills' ? 'sql';           -- key / element exists

-- update inside JSON
UPDATE student_activity SET details = jsonb_set(details, '{rank}', '1') WHERE id = 1;
UPDATE student_activity SET details = details || '{"verified": true}';      -- merge

-- unpack arrays into rows
SELECT id, jsonb_array_elements_text(details -> 'skills') AS skill FROM student_activity;

-- index for fast JSON search
CREATE INDEX idx_activity_details ON student_activity USING GIN (details);
```

- MySQL: `JSON_EXTRACT(col, '$.type')`, `col->>'$.type'`, `JSON_SET`, `JSON_TABLE`.

## 17.2 Pivot / Cross-Tab (rows → columns)

```sql
-- marks of each student, one column per course (conditional aggregation — works in every DB)
SELECT s.first_name,
       MAX(CASE WHEN c.course_name = 'Database Systems' THEN e.marks END) AS dbms,
       MAX(CASE WHEN c.course_name = 'Data Structures'  THEN e.marks END) AS ds,
       MAX(CASE WHEN c.course_name = 'Operating Systems' THEN e.marks END) AS os
FROM students s
JOIN enrollments e ON e.student_id = s.student_id
JOIN courses c ON c.course_id = e.course_id
GROUP BY s.student_id, s.first_name
ORDER BY s.first_name;

-- PostgreSQL FILTER clause (cleaner)
SELECT s.first_name,
       MAX(e.marks) FILTER (WHERE c.course_name = 'Database Systems') AS dbms,
       MAX(e.marks) FILTER (WHERE c.course_name = 'Data Structures')  AS ds
FROM students s
JOIN enrollments e ON e.student_id = s.student_id
JOIN courses c ON c.course_id = e.course_id
GROUP BY s.student_id, s.first_name;
```

- Unpivot: `SELECT ... FROM t CROSS JOIN LATERAL (VALUES ('dbms', dbms), ('ds', ds)) AS x(course, marks);`
- SQL Server / Oracle have `PIVOT` / `UNPIVOT` keywords.

## 17.3 Full-Text Search (PostgreSQL)

```sql
SELECT course_name
FROM courses
WHERE to_tsvector('english', course_name) @@ to_tsquery('english', 'database | operating');

-- ranking + index
CREATE INDEX idx_courses_fts ON courses USING GIN (to_tsvector('english', course_name));

-- fuzzy search (typo tolerant) with trigram extension
CREATE EXTENSION IF NOT EXISTS pg_trgm;
SELECT first_name, SIMILARITY(first_name, 'Priyaa') AS score
FROM students ORDER BY score DESC LIMIT 3;
```

- MySQL: `FULLTEXT` index + `MATCH(col) AGAINST ('text')`.

## 17.4 Generate Series and Date Gaps

```sql
SELECT g::DATE AS day FROM generate_series('2026-12-01'::DATE, '2026-12-07', INTERVAL '1 day') AS g;

-- admissions per month INCLUDING months with zero admissions
SELECT m::DATE AS month, COUNT(s.student_id) AS admissions
FROM generate_series('2022-01-01'::DATE, '2023-12-01', INTERVAL '1 month') AS m
LEFT JOIN students s ON DATE_TRUNC('month', s.joined_on) = m
GROUP BY m ORDER BY m;
```

## 17.5 Arrays and Enums (PostgreSQL)

```sql
CREATE TYPE mood AS ENUM ('happy', 'neutral', 'sad');

CREATE TABLE demo_arrays (id SERIAL PRIMARY KEY, tags TEXT[]);
INSERT INTO demo_arrays (tags) VALUES (ARRAY['sql', 'python']);
SELECT * FROM demo_arrays WHERE 'sql' = ANY(tags);
SELECT UNNEST(tags) FROM demo_arrays;
```

## 17.6 Table Partitioning (huge tables)

``Partition when a table has hundreds of millions of rows and queries mostly filter by date/tenant.``

```sql
CREATE TABLE login_logs (
    log_id     BIGSERIAL,
    student_id INT,
    logged_at  TIMESTAMP NOT NULL,
    ip         INET
) PARTITION BY RANGE (logged_at);

CREATE TABLE login_logs_2026_11 PARTITION OF login_logs
    FOR VALUES FROM ('2026-11-01') TO ('2026-12-01');
CREATE TABLE login_logs_2026_12 PARTITION OF login_logs
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');

-- queries that filter on logged_at read only the needed partitions ("partition pruning")
SELECT COUNT(*) FROM login_logs WHERE logged_at >= '2026-12-01';
```

- Other types: `PARTITION BY LIST (...)` and `PARTITION BY HASH (...)`.

## 17.7 Users, Roles and Permissions (DCL)

```sql
CREATE ROLE report_reader LOGIN PASSWORD 'ChangeMe#123';
GRANT CONNECT ON DATABASE college TO report_reader;
GRANT USAGE ON SCHEMA public TO report_reader;
GRANT SELECT ON students, courses, enrollments TO report_reader;      -- read-only
GRANT INSERT, UPDATE ON enrollments TO report_reader;
REVOKE UPDATE ON enrollments FROM report_reader;

-- column-level permission (hide email/dob)
GRANT SELECT (student_id, first_name, city) ON students TO report_reader;

-- row-level security
ALTER TABLE enrollments ENABLE ROW LEVEL SECURITY;
CREATE POLICY own_rows ON enrollments USING (student_id = current_setting('app.student_id')::INT);
```

- ``Principle of least privilege: give each application user only the permissions it needs. The web app should never connect as superuser.``
- MySQL: `CREATE USER 'u'@'localhost' IDENTIFIED BY '...'; GRANT SELECT ON college.* TO 'u'@'localhost';`

## 17.8 SQL Injection (security)

``NEVER build SQL by concatenating user input. Always use parameterized queries.``

```sql
-- attacker input:  ' OR '1'='1
-- BAD (string building in application code):
--   "SELECT * FROM students WHERE email = '" + user_input + "'"
-- GOOD: parameters (placeholders): the driver sends the value separately from the SQL

PREPARE find_student (TEXT) AS SELECT * FROM students WHERE email = $1;
EXECUTE find_student('arun@college.edu');
```

## 17.9 Other Advanced Topics to Explore

- **MERGE** (PostgreSQL 15+, SQL Server, Oracle) — upsert with full control.
- **Sequences** — `CREATE SEQUENCE`, `nextval()`.
- **Temporary tables** — `CREATE TEMP TABLE`.
- **Foreign Data Wrappers** — query other databases.
- **Replication, backup & restore** — `pg_dump`, `pg_restore`, WAL, streaming replication.
- **Connection pooling** — PgBouncer.
- **Database migrations** — Django migrations, Flyway, Liquibase, Alembic.
- **OLTP vs OLAP**, star schema, data warehousing, columnar DBs (ClickHouse, BigQuery), `dbt`.
- **NoSQL comparison** — MongoDB, Redis, Cassandra: when relational is not the best fit.

```sql
-- backup / restore (run in terminal, not in psql)
-- pg_dump -U postgres -d college -F c -f college.dump
-- pg_restore -U postgres -d college_copy college.dump
-- mysqldump -u root -p college > college.sql
```

---

# **PART 18 — REAL-WORLD QUERY PATTERNS**

## 18.1 Nth Highest Value

```sql
-- 2nd highest mark (distinct)
SELECT DISTINCT marks FROM enrollments
WHERE marks IS NOT NULL
ORDER BY marks DESC
LIMIT 1 OFFSET 1;

-- works for any N and handles ties
SELECT marks FROM (
    SELECT marks, DENSE_RANK() OVER (ORDER BY marks DESC) AS rnk
    FROM enrollments WHERE marks IS NOT NULL
) t WHERE rnk = 2 GROUP BY marks;

-- classic subquery way
SELECT MAX(marks) FROM enrollments WHERE marks < (SELECT MAX(marks) FROM enrollments);
```

## 18.2 Find and Delete Duplicates

```sql
-- find duplicate emails
SELECT email, COUNT(*) FROM students GROUP BY email HAVING COUNT(*) > 1;

-- delete duplicates, keep the lowest id
DELETE FROM students
WHERE student_id IN (
    SELECT student_id FROM (
        SELECT student_id,
               ROW_NUMBER() OVER (PARTITION BY email ORDER BY student_id) AS rn
        FROM students
    ) t
    WHERE rn > 1
);
```

## 18.3 Top-N per Group

(See Part 11.2 — `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)` with `rn <= N`.)

## 18.4 Running Total and Percentage of Total

```sql
SELECT d.dept_name, COUNT(*) AS students,
       SUM(COUNT(*)) OVER (ORDER BY COUNT(*) DESC)                AS running_total,
       ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 1)         AS pct
FROM students s JOIN departments d ON d.dept_id = s.dept_id
GROUP BY d.dept_name;
```

## 18.5 Month-over-Month Growth

```sql
WITH monthly AS (
    SELECT DATE_TRUNC('month', joined_on) AS month, COUNT(*) AS admissions
    FROM students GROUP BY 1
)
SELECT month::DATE, admissions,
       LAG(admissions) OVER (ORDER BY month) AS prev_month,
       ROUND(100.0 * (admissions - LAG(admissions) OVER (ORDER BY month))
             / NULLIF(LAG(admissions) OVER (ORDER BY month), 0), 1) AS growth_pct
FROM monthly ORDER BY month;
```

## 18.6 Consecutive Days / Streaks (Gaps and Islands)

```sql
CREATE TABLE attendance (student_id INT, att_date DATE, PRIMARY KEY (student_id, att_date));
INSERT INTO attendance VALUES
(1,'2026-12-01'),(1,'2026-12-02'),(1,'2026-12-03'),(1,'2026-12-05'),(1,'2026-12-06');

-- trick: date minus row_number is constant inside one streak
SELECT student_id, MIN(att_date) AS streak_start, MAX(att_date) AS streak_end, COUNT(*) AS days
FROM (
    SELECT student_id, att_date,
           att_date - (ROW_NUMBER() OVER (PARTITION BY student_id ORDER BY att_date))::INT AS grp
    FROM attendance
) t
GROUP BY student_id, grp
ORDER BY streak_start;
-- 1 | 2026-12-01 | 2026-12-03 | 3
-- 1 | 2026-12-05 | 2026-12-06 | 2
```

## 18.7 Keyset (Seek) Pagination — fast for big tables

```sql
-- page 1
SELECT student_id, first_name FROM students ORDER BY student_id LIMIT 3;
-- page 2: remember the last id from page 1 (here 3)
SELECT student_id, first_name FROM students WHERE student_id > 3 ORDER BY student_id LIMIT 3;
```

- ``OFFSET 100000 still reads and throws away 100000 rows. Keyset pagination jumps straight to the position using the index.``

## 18.8 Students Who Did Not Do Something (anti-patterns)

```sql
-- three equivalent ways: NOT EXISTS (best), LEFT JOIN ... IS NULL, NOT IN (careful with NULL)
SELECT s.* FROM students s WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id);
SELECT s.* FROM students s LEFT JOIN enrollments e USING (student_id) WHERE e.student_id IS NULL;
SELECT s.* FROM students s WHERE s.student_id NOT IN (SELECT student_id FROM enrollments);
```

## 18.9 Students Who Did ALL of Something (relational division)

```sql
-- students enrolled in every CSE course
SELECT e.student_id
FROM enrollments e
JOIN courses c ON c.course_id = e.course_id AND c.dept_id = 1
GROUP BY e.student_id
HAVING COUNT(DISTINCT c.course_id) = (SELECT COUNT(*) FROM courses WHERE dept_id = 1);
```

## 18.10 Compare Each Row with Group Average

```sql
SELECT s.first_name, d.dept_name, ROUND(AVG(e.marks), 2) AS student_avg,
       ROUND(AVG(AVG(e.marks)) OVER (PARTITION BY d.dept_name), 2) AS dept_avg
FROM students s
JOIN departments d ON d.dept_id = s.dept_id
JOIN enrollments e ON e.student_id = s.student_id
GROUP BY s.student_id, s.first_name, d.dept_name;
```

## 18.11 Soft Delete + Unique Constraint

```sql
-- allow re-using an email after soft delete
ALTER TABLE students ADD COLUMN deleted_at TIMESTAMP;
CREATE UNIQUE INDEX uq_students_email_active ON students (email) WHERE deleted_at IS NULL;
```

---

# **PART 19 — SQL WITH PYTHON / DJANGO**

## 19.1 Django ORM vs Raw SQL

``Learn SQL first, then the ORM. Knowing SQL helps you understand what the ORM generates and fix slow queries.``

```python
# ORM — students with their average marks, best first
from django.db.models import Avg, Count
Student.objects.annotate(avg_marks=Avg("enrollments__marks")).order_by("-avg_marks")[:5]

# see the SQL Django runs
qs = Student.objects.filter(city="Chennai")
print(qs.query)
print(qs.explain(analyze=True))     # EXPLAIN ANALYZE (PostgreSQL)

# N+1 problem fix: JOIN with select_related / separate IN query with prefetch_related
Enrollment.objects.select_related("student", "course")      # SQL JOIN (FK / one-to-one)
Student.objects.prefetch_related("enrollments")             # 2 queries (reverse FK / M2M)

# conditional aggregation = CASE WHEN
from django.db.models import Q, Sum, Case, When, IntegerField
Enrollment.objects.aggregate(
    passed=Sum(Case(When(marks__gte=60, then=1), default=0, output_field=IntegerField()))
)
```

## 19.2 Raw SQL Safely (parameterized)

```python
from django.db import connection

def top_students(limit=5):
    sql = """
        SELECT s.first_name, ROUND(AVG(e.marks), 2) AS avg_marks
        FROM students s
        JOIN enrollments e ON e.student_id = s.student_id
        GROUP BY s.student_id, s.first_name
        ORDER BY avg_marks DESC NULLS LAST
        LIMIT %s
    """
    with connection.cursor() as cur:
        cur.execute(sql, [limit])          # values passed separately => no SQL injection
        cols = [c[0] for c in cur.description]
        return [dict(zip(cols, row)) for row in cur.fetchall()]

# Model.objects.raw("SELECT * FROM students WHERE city = %s", ["Chennai"])
```

- Django table names are `<app>_<model>` (e.g. `library_book`) unless `db_table` is set.

## 19.3 Plain Python (psycopg2 / psycopg)

```python
import psycopg2

conn = psycopg2.connect(dbname="college", user="postgres", password="secret", host="localhost")
with conn, conn.cursor() as cur:          # "with conn" = commit on success, rollback on error
    cur.execute("SELECT first_name FROM students WHERE city = %s", ("Chennai",))
    print(cur.fetchall())
conn.close()
```

---

# **PART 20 — PRACTICE QUESTIONS**

``Solve these on the sample database before looking at hints. Write the query, run it, and check with EXPLAIN.``

## Level 1 — Basic

1. Show all students from Chennai.
2. Show first name and email of female students, sorted by first name.
3. List unique cities.
4. Show students whose first name starts with 'P' or ends with 'a'.
5. Show students who joined between 2022-01-01 and 2022-12-31.
6. Show students with no date of birth.
7. Add a new department "AI" and a new student into it.
8. Increase all marks below 60 by 5 (max 100).
9. Delete enrollments that have NULL marks.
10. Show the top 3 highest marks.

## Level 2 — Intermediate

11. Count students per department (include departments with 0 students).
12. Average marks per course with the course name; show only courses with average above 70.
13. Show student name, course name and marks for all enrollments.
14. List students not enrolled in any course (3 different ways).
15. Find the student(s) with the highest total marks.
16. List the departments that have more than 2 students.
17. Show each student's age in years and the age group (<20, 20-21, 22+) using CASE.
18. Show courses that nobody scored above 80 in.
19. Show pairs of students who share the same city and department.
20. Show the number of students who passed (>= 60) and failed per course.

## Level 3 — Advanced

21. Rank students inside each department by average marks (`DENSE_RANK`).
22. Show the top 2 courses per student by marks (`ROW_NUMBER` or `LATERAL`).
23. Calculate the running total of marks per student ordered by enrolment id.
24. For each enrollment show the difference from the previous mark of the same student (`LAG`).
25. Find the 2nd highest average mark in each department.
26. Create a view `v_dept_summary` (dept, students, avg marks) and a materialized version.
27. Create a trigger that blocks marks outside 0–100 and logs failed attempts.
28. Create a function `get_result(student_id)` returning 'PASS' if all marks ≥ 40 else 'FAIL'.
29. Build a pivot report: rows = students, columns = courses, values = marks.
30. Use a recursive CTE to list every employee under the "Principal" with depth level.
31. Find all students enrolled in every course of their own department.
32. Explain (with `EXPLAIN ANALYZE`) why `WHERE EXTRACT(YEAR FROM joined_on) = 2022` is slow and rewrite it to use an index.
33. Write two transactions that cause a deadlock, then fix the order.
34. Convert the `enrollments` table to be range-partitioned by `enrolled_on`.
35. Design an ER diagram + SQL schema for a **Library** system: books, authors, members, loans, fines, reservations.

## Hints

```sql
-- Q15
SELECT student_id, SUM(marks) AS total
FROM enrollments
GROUP BY student_id
HAVING SUM(marks) = (SELECT MAX(t) FROM (SELECT SUM(marks) AS t FROM enrollments GROUP BY student_id) x);

-- Q17
SELECT first_name,
       EXTRACT(YEAR FROM AGE(dob))::INT AS age,
       CASE WHEN EXTRACT(YEAR FROM AGE(dob)) < 20 THEN '<20'
            WHEN EXTRACT(YEAR FROM AGE(dob)) BETWEEN 20 AND 21 THEN '20-21'
            ELSE '22+' END AS age_group
FROM students WHERE dob IS NOT NULL;

-- Q20
SELECT c.course_name,
       COUNT(*) FILTER (WHERE e.marks >= 60) AS passed,
       COUNT(*) FILTER (WHERE e.marks <  60) AS failed
FROM enrollments e JOIN courses c USING (course_id)
GROUP BY c.course_name;
```

---

# **PART 21 — 12-WEEK STUDY PLAN + PROJECTS**

## 21.1 Weekly Plan

| Week | Focus | Practice |
|---|---|---|
| 1 | Setup, Parts 1–2 (basics, DDL, constraints) | Create the college DB, design 3 own tables |
| 2 | Part 3–4 (DML, SELECT, WHERE, LIKE, NULL) | Practice Level 1 questions |
| 3 | Part 5 (functions, CASE, dates, strings) | Clean and format messy data |
| 4 | Part 6 (GROUP BY, HAVING, ROLLUP) | Reports: counts, averages per group |
| 5 | Part 7 (all JOINs) | Draw Venn diagrams; practice anti-joins |
| 6 | Parts 8–9 (set ops, subqueries, EXISTS) | Level 2 questions |
| 7 | Part 10 (CTE, recursive CTE) | Rewrite old subqueries as CTEs |
| 8 | Part 11 (window functions) | Top-N, running total, LAG/LEAD |
| 9 | Parts 12–13 (views, indexes, EXPLAIN) | Make a slow query fast with an index |
| 10 | Parts 14–15 (transactions, procedures, triggers) | Bank transfer + audit-log project |
| 11 | Parts 16–17 (normalization, JSON, security) | Normalize a messy Excel file |
| 12 | Parts 18–19 + revision | Solve LeetCode/HackerRank SQL + one full project |

## 21.2 Daily Habit

- 30–60 min: learn one concept → write 5 queries by hand (don't copy-paste) → note mistakes in a "SQL mistakes" file.
- Weekly: re-solve last week's hardest queries without looking.

## 21.3 Project Ideas (portfolio)

1. **Library Management** — books, authors, members, loans, fines (views, triggers for fines, overdue report).
2. **College / Student Management** — attendance, marks, fees, timetable (window functions for rankings).
3. **E-commerce** — products, orders, order_items, payments, inventory (transactions, stock locking).
4. **Hospital / Clinic** — patients, doctors, appointments (constraints, no double booking with `EXCLUDE` constraint).
5. **Analytics dashboard** — import a CSV dataset, build monthly/yearly KPIs with CTE + window functions + materialized views.
6. **Banking** — accounts, transfers, ledger (ACID, isolation, deadlock handling).

## 21.4 Where to Practice

- LeetCode (Database), HackerRank (SQL), SQLZoo, Mode SQL Tutorial, StrataScratch, DataLemur, pgexercises.com (PostgreSQL).
- Official docs: PostgreSQL manual, MySQL reference manual — read the doc page of each command you learn.
- Books: *SQL Antipatterns* (Karwin), *Learning SQL* (Beaulieu), *High Performance MySQL*, *The Art of PostgreSQL*, *Use The Index, Luke!* (free website on indexing).

## 21.5 Interview Topics Checklist

- [ ] DELETE vs TRUNCATE vs DROP
- [ ] WHERE vs HAVING
- [ ] INNER vs LEFT vs FULL JOIN, self join, anti join
- [ ] UNION vs UNION ALL
- [ ] RANK vs DENSE_RANK vs ROW_NUMBER
- [ ] PRIMARY KEY vs UNIQUE, FK actions
- [ ] Clustered vs non-clustered index, composite index order
- [ ] Normalization (1NF–3NF) and when to denormalize
- [ ] ACID, isolation levels, deadlocks
- [ ] CTE vs subquery vs temp table vs view
- [ ] Nth highest salary/mark, duplicates, top-N per group, running total
- [ ] How to find and fix a slow query (EXPLAIN)
- [ ] SQL injection prevention

---

# **PART 22 — CHEAT SHEET**

## 22.1 Query Template

```sql
WITH cte AS (...)
SELECT   DISTINCT col, AGG(col) AS alias, WINDOW_FN() OVER (...)
FROM     table1 t1
JOIN     table2 t2 ON t1.id = t2.t1_id
WHERE    row_condition
GROUP BY col
HAVING   group_condition
UNION / INTERSECT / EXCEPT
ORDER BY col DESC
LIMIT    10 OFFSET 0;
```

## 22.2 Quick Reference

| Task | Syntax |
|---|---|
| Rows count | `SELECT COUNT(*) FROM t;` |
| Unique values | `SELECT DISTINCT col FROM t;` |
| Replace NULL | `COALESCE(col, 0)` |
| If / else | `CASE WHEN cond THEN a ELSE b END` |
| Pattern | `col LIKE 'A%'` / `ILIKE` |
| Range | `col BETWEEN 1 AND 10` |
| List | `col IN (1, 2, 3)` |
| Exists | `WHERE EXISTS (SELECT 1 FROM ...)` |
| Rank | `RANK() OVER (PARTITION BY g ORDER BY v DESC)` |
| Previous row | `LAG(col) OVER (ORDER BY d)` |
| Running sum | `SUM(col) OVER (ORDER BY d)` |
| Upsert | `INSERT ... ON CONFLICT (k) DO UPDATE SET ...` |
| Date part | `EXTRACT(YEAR FROM d)` |
| Add days | `d + INTERVAL '7 days'` |
| Cast | `CAST(x AS INT)` or `x::INT` |
| Explain | `EXPLAIN ANALYZE SELECT ...` |
| Transaction | `BEGIN; ... COMMIT;` / `ROLLBACK;` |

## 22.3 PostgreSQL vs MySQL Differences

| Feature | PostgreSQL | MySQL |
|---|---|---|
| Auto ID | `SERIAL` / `IDENTITY` | `AUTO_INCREMENT` |
| String concat | `a \|\| b` or `CONCAT` | `CONCAT(a, b)` |
| Case-insensitive search | `ILIKE` | `LIKE` (default collation) |
| Upsert | `ON CONFLICT DO UPDATE` | `ON DUPLICATE KEY UPDATE` |
| Return inserted row | `RETURNING` | `LAST_INSERT_ID()` |
| Full outer join | supported | use `UNION` of LEFT + RIGHT |
| Date diff | `d1 - d2`, `AGE()` | `DATEDIFF()`, `TIMESTAMPDIFF()` |
| Group concat | `STRING_AGG` | `GROUP_CONCAT` |
| Materialized views | yes | no |
| Transactional DDL | yes | no (DDL auto-commits) |
| Top N | `LIMIT n` | `LIMIT n` |
| Quote identifiers | `"name"` | `` `name` `` |

---

## FINAL ADVICE

``Do not just read — type every query yourself, change it, break it, and fix it.``

- Order of learning: **SELECT + JOIN + GROUP BY (core) → subqueries/CTE → window functions → indexes/EXPLAIN → transactions → design.**
- 80% of real jobs use: JOINs, GROUP BY, subqueries/CTEs, window functions, indexes. Master these first.
- Build one real project with your own data and write all the reports in pure SQL.

**Happy Querying! 🚀**
