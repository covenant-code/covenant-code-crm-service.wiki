# Техническое задание: CRM | Backend | Создание схемы базы данных (Flyway Migrations)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Схема базы данных](#2-схема-базы-данных)
3. [Архитектура миграций](#3-архитектура-миграций)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [SQL миграций](#5-sql-миграций)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Создать Flyway-миграции, которые формируют полную схему базы данных CRM-системы учебного центра. Это **фундаментальная задача** — без неё невозможно реализовать ни один сервис или эндпоинт. После выполнения задачи все таблицы появятся в БД и будут заполнены начальными данными (роли и системный администратор).

**Что такое Flyway?** Flyway — инструмент управления версиями БД. При каждом старте приложения он читает таблицу `flyway_schema_history`, определяет, какие SQL-файлы ещё не применены, и выполняет их по порядку версий. Файл, уже попавший в БД, никогда не выполняется повторно и не изменяется — только новые версии добавляются.

**Важно: в проекте уже существуют:**
- `V1__init_schema.sql` — пустая заглушка, **применена на production**
- `V2__test_items.sql` — временная тестовая таблица, **применена на production**

Эти файлы **трогать нельзя**. Новые миграции начинаются с **V3**.

---

## 2. Схема базы данных

### 2.1 Таблицы и их назначение

| Таблица | Назначение |
|---------|-----------|
| `roles` | Справочник ролей: ADMIN, MANAGER, TEACHER, STUDENT |
| `users` | Учётные записи сотрудников (менеджеры, преподаватели, администраторы) |
| `courses` | Каталог учебных курсов |
| `leads` | Потенциальные клиенты — люди, которые ещё не стали студентами |
| `lead_comments` | Комментарии менеджеров к лидам в процессе обработки |
| `students` | Студенты — конвертированные лиды или созданные вручную |
| `study_groups` | Учебные группы, к которым привязаны курс, преподаватель и студенты |
| `study_group_students` | Связующая таблица M:N — какой студент в каких группах учится |
| `lessons` | Отдельные занятия в рамках учебной группы |

### 2.2 Связи между таблицами

```
roles ──────────────────(1:N)── users
users ──────────────────(1:N)── leads           [assigned_manager_id]
courses ────────────────(1:N)── leads           [interested_course_id]
leads ──────────────(1:0..1)── students         [converted_student_id, UNIQUE]
leads ──────────────────(1:N)── lead_comments
users ──────────────────(1:N)── lead_comments   [author_id]
users ──────────────(1:0..1)── students         [user_id, nullable]
courses ────────────────(1:N)── study_groups    [course_id]
users ──────────────────(1:N)── study_groups    [teacher_id]
students ──────────────(N:M)── study_groups     [study_group_students]
study_groups ───────────(1:N)── lessons         [study_group_id]
users ──────────────────(1:N)── lessons         [teacher_id]
```

### 2.3 Детальные схемы таблиц

#### `roles`
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|---------|
| `id` | BIGSERIAL | PK | Идентификатор |
| `name` | VARCHAR(50) | NOT NULL, UNIQUE | ADMIN / MANAGER / TEACHER / STUDENT |

#### `users`
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|---------|
| `id` | BIGSERIAL | PK | Идентификатор |
| `first_name` | VARCHAR(100) | NOT NULL | Имя |
| `last_name` | VARCHAR(100) | NOT NULL | Фамилия |
| `email` | VARCHAR(255) | NOT NULL, UNIQUE | Email — используется как логин |
| `password` | VARCHAR(255) | NOT NULL | BCrypt-хэш пароля |
| `phone` | VARCHAR(20) | — | Телефон |
| `role_id` | BIGINT | NOT NULL, FK → roles.id | Роль пользователя |
| `enabled` | BOOLEAN | NOT NULL, DEFAULT true | Заблокирован ли аккаунт |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата создания |
| `updated_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата обновления |

#### `courses`
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|---------|
| `id` | BIGSERIAL | PK | Идентификатор |
| `title` | VARCHAR(255) | NOT NULL | Название курса |
| `description` | TEXT | — | Описание |
| `duration_in_weeks` | INT | NOT NULL, CHECK > 0 | Длительность в неделях |
| `price` | NUMERIC(10,2) | NOT NULL, CHECK >= 0 | Стоимость курса |
| `status` | VARCHAR(50) | NOT NULL, DEFAULT 'ACTIVE' | ACTIVE / ARCHIVED |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата создания |
| `updated_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата обновления |

#### `leads`
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|---------|
| `id` | BIGSERIAL | PK | Идентификатор |
| `first_name` | VARCHAR(100) | NOT NULL | Имя |
| `last_name` | VARCHAR(100) | — | Фамилия |
| `phone` | VARCHAR(20) | NOT NULL | Телефон |
| `email` | VARCHAR(255) | — | Email |
| `source` | VARCHAR(255) | — | Источник лида (сайт, реклама, звонок) |
| `interested_course_id` | BIGINT | FK → courses.id, ON DELETE SET NULL | Интересующий курс |
| `status` | VARCHAR(50) | NOT NULL, DEFAULT 'NEW' | NEW / IN_PROGRESS / CONTACTED / CONVERTED_TO_STUDENT / REJECTED |
| `comment` | TEXT | — | Примечание менеджера |
| `assigned_manager_id` | BIGINT | FK → users.id, ON DELETE SET NULL | Ответственный менеджер |
| `converted_student_id` | BIGINT | UNIQUE, FK → students.id (добавляется в V6) | Студент после конвертации |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата создания |
| `updated_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата обновления |

> **Почему `converted_student_id` — UNIQUE?** Один лид может быть конвертирован только в одного студента. UNIQUE-ограничение делает это требование явным на уровне БД.

#### `lead_comments`
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|---------|
| `id` | BIGSERIAL | PK | Идентификатор |
| `lead_id` | BIGINT | NOT NULL, FK → leads.id, ON DELETE CASCADE | Лид, к которому относится комментарий |
| `author_id` | BIGINT | NOT NULL, FK → users.id | Автор комментария |
| `text` | TEXT | NOT NULL | Текст комментария |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата создания |

> **ON DELETE CASCADE** — при удалении лида все его комментарии удаляются автоматически.

#### `students`
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|---------|
| `id` | BIGSERIAL | PK | Идентификатор |
| `user_id` | BIGINT | UNIQUE, FK → users.id, ON DELETE SET NULL | Аккаунт в системе (необязателен) |
| `first_name` | VARCHAR(100) | NOT NULL | Имя |
| `last_name` | VARCHAR(100) | NOT NULL | Фамилия |
| `phone` | VARCHAR(20) | — | Телефон |
| `email` | VARCHAR(255) | — | Email |
| `birth_date` | DATE | — | Дата рождения |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата создания |
| `updated_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата обновления |

> **Почему `user_id` nullable?** Студент может быть создан без учётной записи. Например, менеджер конвертирует лида в студента, но логин для него оформляется позже. Аккаунт привязывается отдельно.

#### `study_groups`
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|---------|
| `id` | BIGSERIAL | PK | Идентификатор |
| `name` | VARCHAR(255) | NOT NULL | Название группы, например «Java Junior — Поток 5» |
| `course_id` | BIGINT | NOT NULL, FK → courses.id | Курс |
| `teacher_id` | BIGINT | NOT NULL, FK → users.id | Преподаватель |
| `start_date` | DATE | NOT NULL | Дата начала обучения |
| `status` | VARCHAR(50) | NOT NULL, DEFAULT 'DRAFT' | DRAFT / ACTIVE / COMPLETED / CANCELLED |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата создания |
| `updated_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата обновления |

#### `study_group_students` (связующая таблица M:N)
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|---------|
| `study_group_id` | BIGINT | PK часть, FK → study_groups.id, ON DELETE CASCADE | Группа |
| `student_id` | BIGINT | PK часть, FK → students.id, ON DELETE CASCADE | Студент |

> Составной PK `(study_group_id, student_id)` автоматически запрещает добавление одного студента в одну группу дважды — без какой-либо дополнительной проверки в коде.

#### `lessons`
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|---------|
| `id` | BIGSERIAL | PK | Идентификатор |
| `study_group_id` | BIGINT | NOT NULL, FK → study_groups.id, ON DELETE CASCADE | Группа |
| `teacher_id` | BIGINT | NOT NULL, FK → users.id | Преподаватель занятия |
| `topic` | VARCHAR(500) | NOT NULL | Тема занятия |
| `description` | TEXT | — | Описание / план занятия |
| `lesson_date` | DATE | NOT NULL | Дата |
| `start_time` | TIME | NOT NULL | Время начала |
| `end_time` | TIME | NOT NULL | Время окончания |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата создания |
| `updated_at` | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата обновления |

> **CHECK (end_time > start_time)** — PostgreSQL не даст создать занятие, где время окончания раньше или совпадает с временем начала. Это дополнительный уровень защиты помимо валидации в Spring.

---

## 3. Архитектура миграций

### 3.1 Как Flyway применяет миграции

```
Приложение стартует
        ↓
Flyway читает flyway_schema_history в БД
        ↓
Сравнивает с файлами в db/migration/
        ↓
Находит новые (не применённые) файлы
        ↓
Применяет по порядку: V3 → V4 → V5 → V6 → V7 → V8 → V9
        ↓
Записывает каждую версию в flyway_schema_history
```

### 3.2 Правило именования файлов

```
V{номер}__{описание}.sql
  ↑             ↑
  Версия    Два подчёркивания (обязательно!)
```

**Распространённая ошибка:** одно подчёркивание вместо двух — Flyway не распознает файл и проигнорирует его без ошибки.

### 3.3 Порядок файлов и зависимости

```
V3__create_roles_and_users.sql     ← не зависит ни от чего
V4__create_courses.sql             ← не зависит ни от чего
V5__create_leads.sql               ← нужны users (V3) и courses (V4)
V6__create_students.sql            ← нужны users (V3) и leads (V5); добавляет FK в leads
V7__create_study_groups.sql        ← нужны users (V3), courses (V4), students (V6)
V8__create_lessons.sql             ← нужны users (V3), study_groups (V7)
V9__insert_initial_data.sql        ← нужны roles и users (V3)
```

### 3.4 Расположение файлов

```
src/main/resources/db/migration/
├── V1__init_schema.sql            ← существует, пустая заглушка — НЕ ТРОГАТЬ
├── V2__test_items.sql             ← существует, временная таблица — НЕ ТРОГАТЬ
├── V3__create_roles_and_users.sql ← создать
├── V4__create_courses.sql         ← создать
├── V5__create_leads.sql           ← создать
├── V6__create_students.sql        ← создать
├── V7__create_study_groups.sql    ← создать
├── V8__create_lessons.sql         ← создать
└── V9__insert_initial_data.sql    ← создать
```

---

## 4. Алгоритм выполнения

### 4.1 Подготовка рабочего места

1. Открой проект в IntelliJ IDEA на ветке `feature/CCCRM-0003`
2. Убедись, что локальная PostgreSQL запущена: `docker compose up -d`
3. Убедись, что подключение к `jdbc:postgresql://localhost:5433/crm_dev` работает (проверь через Database в IDEA)

### 4.2 Создание файлов миграций

1. Перейди в `src/main/resources/db/migration/`
2. Создай 7 файлов с точными именами из раздела 3.4 (скопируй имена, не набирай вручную — опечатка в двойном подчёркивании не видна глазу)
3. В каждый файл вставь SQL из раздела 5 этого документа

### 4.3 Порядок работы с V5 и V6 (важный момент)

В `V5__create_leads.sql` колонка `converted_student_id` создаётся **без** FK-ограничения — таблица `students` ещё не существует в этот момент. FK добавляется позже через `ALTER TABLE` в `V6__create_students.sql`. Это стандартная практика при циклических зависимостях между таблицами.

### 4.4 Проверка перед коммитом

1. Запусти приложение: `mvn spring-boot:run -Dspring-boot.run.profiles=dev`
2. В логах найди строку:
   ```
   Successfully applied 7 migrations to schema "public", now at version v9
   ```
3. Подключись к БД и выполни проверочные запросы из раздела 6.2
4. Запусти тесты: `mvn test`
5. Убедись, что всё зелёное

---

## 5. SQL миграций

### V3__create_roles_and_users.sql

```sql
CREATE TABLE roles (
    id   BIGSERIAL   PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE users (
    id         BIGSERIAL    PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name  VARCHAR(100) NOT NULL,
    email      VARCHAR(255) NOT NULL UNIQUE,
    password   VARCHAR(255) NOT NULL,
    phone      VARCHAR(20),
    role_id    BIGINT       NOT NULL REFERENCES roles (id),
    enabled    BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE INDEX idx_users_role_id ON users (role_id);
```

### V4__create_courses.sql

```sql
CREATE TABLE courses (
    id                BIGSERIAL      PRIMARY KEY,
    title             VARCHAR(255)   NOT NULL,
    description       TEXT,
    duration_in_weeks INT            NOT NULL CHECK (duration_in_weeks > 0),
    price             NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
    status            VARCHAR(50)    NOT NULL DEFAULT 'ACTIVE',
    created_at        TIMESTAMPTZ    NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ    NOT NULL DEFAULT now()
);

CREATE INDEX idx_courses_status ON courses (status);
```

### V5__create_leads.sql

```sql
CREATE TABLE leads (
    id                   BIGSERIAL    PRIMARY KEY,
    first_name           VARCHAR(100) NOT NULL,
    last_name            VARCHAR(100),
    phone                VARCHAR(20)  NOT NULL,
    email                VARCHAR(255),
    source               VARCHAR(255),
    interested_course_id BIGINT       REFERENCES courses (id) ON DELETE SET NULL,
    status               VARCHAR(50)  NOT NULL DEFAULT 'NEW',
    comment              TEXT,
    assigned_manager_id  BIGINT       REFERENCES users (id) ON DELETE SET NULL,
    -- converted_student_id без FK: таблица students ещё не создана.
    -- FK будет добавлен в V6 через ALTER TABLE.
    converted_student_id BIGINT       UNIQUE,
    created_at           TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at           TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE TABLE lead_comments (
    id         BIGSERIAL   PRIMARY KEY,
    lead_id    BIGINT      NOT NULL REFERENCES leads (id) ON DELETE CASCADE,
    author_id  BIGINT      NOT NULL REFERENCES users (id),
    text       TEXT        NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_leads_status           ON leads (status);
CREATE INDEX idx_leads_assigned_manager ON leads (assigned_manager_id);
CREATE INDEX idx_lead_comments_lead_id  ON lead_comments (lead_id);
```

### V6__create_students.sql

```sql
CREATE TABLE students (
    id         BIGSERIAL    PRIMARY KEY,
    user_id    BIGINT       UNIQUE REFERENCES users (id) ON DELETE SET NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name  VARCHAR(100) NOT NULL,
    phone      VARCHAR(20),
    email      VARCHAR(255),
    birth_date DATE,
    created_at TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ  NOT NULL DEFAULT now()
);

-- Теперь, когда students существует, добавляем FK в leads
ALTER TABLE leads
    ADD CONSTRAINT fk_leads_converted_student
    FOREIGN KEY (converted_student_id) REFERENCES students (id) ON DELETE SET NULL;

CREATE INDEX idx_students_email ON students (email);
```

### V7__create_study_groups.sql

```sql
CREATE TABLE study_groups (
    id         BIGSERIAL    PRIMARY KEY,
    name       VARCHAR(255) NOT NULL,
    course_id  BIGINT       NOT NULL REFERENCES courses (id),
    teacher_id BIGINT       NOT NULL REFERENCES users (id),
    start_date DATE         NOT NULL,
    status     VARCHAR(50)  NOT NULL DEFAULT 'DRAFT',
    created_at TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE TABLE study_group_students (
    study_group_id BIGINT NOT NULL REFERENCES study_groups (id) ON DELETE CASCADE,
    student_id     BIGINT NOT NULL REFERENCES students (id)     ON DELETE CASCADE,
    PRIMARY KEY (study_group_id, student_id)
);

CREATE INDEX idx_study_groups_course_id  ON study_groups (course_id);
CREATE INDEX idx_study_groups_teacher_id ON study_groups (teacher_id);
CREATE INDEX idx_study_groups_status     ON study_groups (status);
```

### V8__create_lessons.sql

```sql
CREATE TABLE lessons (
    id             BIGSERIAL    PRIMARY KEY,
    study_group_id BIGINT       NOT NULL REFERENCES study_groups (id) ON DELETE CASCADE,
    teacher_id     BIGINT       NOT NULL REFERENCES users (id),
    topic          VARCHAR(500) NOT NULL,
    description    TEXT,
    lesson_date    DATE         NOT NULL,
    start_time     TIME         NOT NULL,
    end_time       TIME         NOT NULL,
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at     TIMESTAMPTZ  NOT NULL DEFAULT now(),
    CONSTRAINT chk_lesson_times CHECK (end_time > start_time)
);

CREATE INDEX idx_lessons_study_group_id ON lessons (study_group_id);
CREATE INDEX idx_lessons_teacher_id     ON lessons (teacher_id);
CREATE INDEX idx_lessons_date           ON lessons (lesson_date);
```

### V9__insert_initial_data.sql

```sql
-- Роли
INSERT INTO roles (name) VALUES
    ('ADMIN'),
    ('MANAGER'),
    ('TEACHER'),
    ('STUDENT');

-- Системный администратор по умолчанию
-- Логин:  admin@covenantcode.ru
-- Пароль: Admin1234!  (BCrypt, cost=10)
INSERT INTO users (first_name, last_name, email, password, role_id, enabled)
VALUES (
    'Admin',
    'System',
    'admin@covenantcode.ru',
    '$2a$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi',
    (SELECT id FROM roles WHERE name = 'ADMIN'),
    TRUE
);
```

> **Хэш пароля.** Строка выше — BCrypt-хэш строки `password` (именно слово "password").  
> Это значение только для первоначального развёртывания. Как только приложение будет готово — смени пароль через API.  
> Если хочешь использовать другой пароль с самого начала, сгенерируй хэш:
> ```java
> // Добавь временный метод в любой @SpringBootTest:
> System.out.println(new BCryptPasswordEncoder().encode("твой_пароль"));
> ```
> Вставь результат вместо строки `$2a$10$...` в SQL выше.

---

## 6. Требования к тестам

Для миграций специальные unit-тесты не пишутся — Flyway сам является механизмом проверки. Если SQL содержит ошибку, тесты упадут при старте контекста.

### 6.1 Автоматическая проверка

`BaseIntegrationTest` в проекте поднимает PostgreSQL через Testcontainers и применяет все миграции перед каждым тестом. Если хотя бы одна миграция падает — весь тест упадёт с ошибкой вида:
```
FlywayException: Validate failed: Migration checksum mismatch for migration version 3
```

### 6.2 Ручная проверка (выполни перед открытием PR)

Подключись к `jdbc:postgresql://localhost:5433/crm_dev` и выполни:

```sql
-- 1. Все таблицы должны существовать (9 штук, не считая flyway и test_items)
SELECT tablename
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY tablename;

-- Ожидаемый результат:
-- courses, lead_comments, leads, lessons, roles,
-- students, study_group_students, study_groups, users
-- (+ flyway_schema_history, test_items — это нормально)


-- 2. Проверка начальных данных
SELECT * FROM roles;
-- 4 строки: ADMIN, MANAGER, TEACHER, STUDENT

SELECT id, email, enabled FROM users;
-- 1 строка: admin@covenantcode.ru, enabled=true


-- 3. Проверка ограничений (должны выдавать ошибку — это ожидаемо)
INSERT INTO courses (title, duration_in_weeks, price)
VALUES ('Тест', -1, 100);
-- ERROR: new row violates check constraint "courses_duration_in_weeks_check"

INSERT INTO lessons (study_group_id, teacher_id, topic, lesson_date, start_time, end_time)
VALUES (1, 1, 'Тест', '2025-01-01', '18:00', '16:00');
-- ERROR: new row violates check constraint "chk_lesson_times"


-- 4. Проверка FK от leads к students
SELECT conname, contype
FROM pg_constraint
WHERE conname = 'fk_leads_converted_student';
-- Должна вернуть 1 строку
```

### 6.3 Запуск тестов

```bash
mvn test
```

Все существующие тесты должны проходить без изменений.

---

## 7. Критерии успеха

- ✅ Файлы V1 и V2 не изменены
- ✅ Созданы все 7 файлов: V3, V4, V5, V6, V7, V8, V9
- ✅ Имена файлов точны: двойное подчёркивание, нет пробелов
- ✅ Приложение стартует без ошибок Flyway
- ✅ Лог содержит: `Successfully applied 7 migrations to schema "public", now at version v9`
- ✅ В БД есть все 9 бизнесовых таблиц (помимо `flyway_schema_history` и `test_items`)
- ✅ Таблица `roles` содержит 4 записи: ADMIN, MANAGER, TEACHER, STUDENT
- ✅ Таблица `users` содержит 1 запись: admin@covenantcode.ru
- ✅ FK от `leads.converted_student_id` к `students.id` существует
- ✅ CHECK-ограничения работают: отрицательная `duration_in_weeks` и `end_time <= start_time` вызывают ошибку БД
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0003`, код ревьюирован

---
