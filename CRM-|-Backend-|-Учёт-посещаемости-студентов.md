# Техническое задание: CRM | Backend | Учёт посещаемости студентов

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура](#3-архитектура)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Реализовать учёт посещаемости студентов на занятиях. Преподаватель отмечает явку каждого студента своей группы после проведения занятия. Менеджер и администратор могут просматривать посещаемость по занятию или по конкретному студенту.

**Бизнес-ценность:** образовательный центр отслеживает активность студентов, выявляет пропуски и может реагировать на низкую посещаемость (звонок менеджера, предупреждение об отчислении).

**Ограничения:**
- Отметить посещаемость можно только для занятия, которое уже прошло (`lesson.lessonDate < today`) — либо в день занятия.
- Студент должен состоять в группе, для которой создано занятие.
- Повторная отметка для той же пары (студент + занятие) **обновляет** существующую запись, а не создаёт дубль.

---

## 2. Контракт API

### 2.1 Эндпоинты

| Метод | URL | Описание | Роли |
|-------|-----|---------|------|
| `POST` | `/api/v1/lessons/{lessonId}/attendance` | Отметить посещаемость | `TEACHER` (только своё занятие), `ADMIN`, `MANAGER` |
| `GET` | `/api/v1/lessons/{lessonId}/attendance` | Посещаемость на занятии | `TEACHER` (только своё), `ADMIN`, `MANAGER` |
| `GET` | `/api/v1/students/{studentId}/attendance` | История посещаемости студента | `ADMIN`, `MANAGER`, `STUDENT` (только себя) |

### 2.2 Входные данные — `POST /lessons/{lessonId}/attendance`

**`AttendanceMarkRequest`:**

| Поле | Тип | Обязательное | Описание |
|------|-----|-------------|---------|
| `records` | `List<AttendanceRecord>` | да | Список отметок |

**`AttendanceRecord`:**

| Поле | Тип | Обязательное | Описание |
|------|-----|-------------|---------|
| `studentId` | Long | да | ID студента |
| `present` | boolean | да | `true` — присутствовал, `false` — отсутствовал |
| `note` | String | нет | Комментарий (уважительная причина и т.п.), max 255 символов |

### 2.3 Выходные данные

**`AttendanceResponse`** (элемент списка):

| Поле | Тип | Описание |
|------|-----|---------|
| `id` | Long | ID записи |
| `lessonId` | Long | ID занятия |
| `lessonDate` | LocalDate | Дата занятия |
| `studentId` | Long | ID студента |
| `studentName` | String | Полное имя студента |
| `present` | boolean | Присутствовал / отсутствовал |
| `note` | String | Комментарий (может быть null) |
| `markedAt` | LocalDateTime | Когда поставлена отметка |

**`POST`** возвращает `List<AttendanceResponse>` — список всех только что отмеченных записей.

**`GET /lessons/{lessonId}/attendance`** возвращает `List<AttendanceResponse>`.

**`GET /students/{studentId}/attendance`** возвращает `Page<AttendanceResponse>` (с параметрами `page`, `size`).

### 2.4 Ошибочные ответы

| Ситуация | HTTP | detail |
|---------|------|--------|
| Занятие не найдено | 404 | `"Lesson с id {id} не найден"` |
| Студент не найден | 404 | `"Student с id {id} не найден"` |
| Студент не состоит в группе занятия | 400 | `"Студент {id} не является участником группы занятия"` |
| Нет авторизации | 401 | — |
| Нет прав (TEACHER чужого занятия) | 403 | — |

---

## 3. Архитектура

### 3.1 Новая сущность `Attendance`

```
Attendance:
  id           — Long, @GeneratedValue
  lesson       — @ManyToOne Lesson (not null)
  student      — @ManyToOne Student (not null)
  present      — boolean (not null)
  note         — String (nullable, max 255)
  markedAt     — @CreationTimestamp OffsetDateTime
  updatedAt    — @UpdateTimestamp OffsetDateTime
  
  UNIQUE(lesson_id, student_id)  — одна запись на пару занятие+студент
```

### 3.2 Новые компоненты

| Компонент | Путь |
|-----------|------|
| `Attendance` | `entity/Attendance.java` |
| `AttendanceMarkRequest` | `dto/attendance/AttendanceMarkRequest.java` |
| `AttendanceRecord` | `dto/attendance/AttendanceRecord.java` |
| `AttendanceResponse` | `dto/attendance/AttendanceResponse.java` |
| `AttendanceMapper` | `mapper/AttendanceMapper.java` |
| `AttendanceRepository` | `repository/AttendanceRepository.java` |
| `AttendanceService` | `service/AttendanceService.java` |
| `AttendanceServiceImpl` | `service/impl/AttendanceServiceImpl.java` |
| `AttendanceController` | `controller/AttendanceController.java` |
| Flyway миграция | `db/migration/V11__create_attendance.sql` |

### 3.3 `AttendanceRepository`

```java
List<Attendance> findAllByLessonId(Long lessonId);
Page<Attendance> findAllByStudentId(Long studentId, Pageable pageable);
Optional<Attendance> findByLessonIdAndStudentId(Long lessonId, Long studentId);
```

---

## 4. Алгоритм выполнения

### 4.1 Миграция V11

```sql
CREATE TABLE attendance (
    id          BIGSERIAL PRIMARY KEY,
    lesson_id   BIGINT NOT NULL REFERENCES lessons(id) ON DELETE CASCADE,
    student_id  BIGINT NOT NULL REFERENCES students(id) ON DELETE CASCADE,
    present     BOOLEAN NOT NULL DEFAULT TRUE,
    note        VARCHAR(255),
    marked_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (lesson_id, student_id)
);
```

### 4.2 Логика `AttendanceServiceImpl.markAttendance`

1. Найти `Lesson` по `lessonId` → 404 если не найден.
2. Для каждой записи из `request.records`:
   a. Найти `Student` по `studentId` → 404 если не найден.
   b. Проверить, что студент состоит в группе занятия (`lesson.studyGroup.students.contains(student)`) → 400 если нет.
   c. Через `attendanceRepository.findByLessonIdAndStudentId(...)` проверить, есть ли уже отметка: если есть — обновить поля `present` и `note`; если нет — создать новую запись.
3. Сохранить все записи через `attendanceRepository.saveAll(...)`.
4. Вернуть `List<AttendanceResponse>`.

Весь метод обернуть в `@Transactional`.

### 4.3 Авторизация в контроллере

- `POST /lessons/{lessonId}/attendance` → `@PreAuthorize("hasAnyRole('ADMIN','MANAGER','TEACHER')")`. В сервисе дополнительная проверка для TEACHER: `lesson.teacher.id` должен совпадать с ID текущего пользователя.
- `GET /students/{studentId}/attendance` → в сервисе: STUDENT может запрашивать только свой `studentId`.

---

## 5. Примеры запросов и ответов

### 5.1 Отметить посещаемость

**Request:**
```http
POST /api/v1/lessons/10/attendance
Authorization: Bearer {teacher_token}
Content-Type: application/json

{
  "records": [
    { "studentId": 1, "present": true },
    { "studentId": 2, "present": false, "note": "Болеет" }
  ]
}
```

**Response (200 OK):**
```json
[
  {
    "id": 101,
    "lessonId": 10,
    "lessonDate": "2026-06-20",
    "studentId": 1,
    "studentName": "Иван Петров",
    "present": true,
    "note": null,
    "markedAt": "2026-06-20T18:05:00"
  },
  {
    "id": 102,
    "lessonId": 10,
    "lessonDate": "2026-06-20",
    "studentId": 2,
    "studentName": "Алина Смирнова",
    "present": false,
    "note": "Болеет",
    "markedAt": "2026-06-20T18:05:00"
  }
]
```

### 5.2 Получить посещаемость студента

```http
GET /api/v1/students/1/attendance?page=0&size=10
Authorization: Bearer {token}
```

```json
{
  "content": [
    { "lessonId": 10, "lessonDate": "2026-06-20", "present": true, "note": null, ... },
    { "lessonId": 8,  "lessonDate": "2026-06-13", "present": false, "note": "Болел", ... }
  ],
  "totalElements": 2,
  "totalPages": 1,
  "number": 0,
  "size": 10
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты (`AttendanceServiceImplTest`)

**Тест 1: успешная отметка — новые записи создаются**
- Студент состоит в группе; записи не существует → save вызван

**Тест 2: повторная отметка — существующая запись обновляется**
- `findByLessonIdAndStudentId` → возвращает существующую запись
- Проверить: поле `present` обновлено, `saveAll` вызван

**Тест 3: студент не в группе → BadRequestException**
- Мок группы без студента
- Проверить: `BadRequestException` выброшен, `saveAll` не вызван

### 6.2 Интеграционные тесты (`AttendanceControllerIntegrationTest`)

**Тест 1: успешная отметка (200)**
- Создать занятие, группу, студента в группе
- POST с двумя записями
- Проверить: HTTP 200, в БД 2 записи attendance

**Тест 2: студент не в группе (400)**
- POST с studentId, которого нет в группе
- Проверить: HTTP 400

**Тест 3: занятие не найдено (404)**
- POST с несуществующим lessonId
- Проверить: HTTP 404

**Тест 4: получить посещаемость студента (200)**
- Создать несколько записей через репозиторий
- GET `/api/v1/students/{id}/attendance`
- Проверить: HTTP 200, количество записей совпадает

---

## 7. Критерии успеха

- ✅ Сущность `Attendance` и таблица `attendance` с уникальным ключом `(lesson_id, student_id)` созданы
- ✅ Повторная отметка обновляет запись, не создаёт дубль
- ✅ Студент проверяется на членство в группе занятия
- ✅ TEACHER не может отметить чужое занятие (403)
- ✅ STUDENT видит только свою посещаемость (403 на чужую)
- ✅ Unit-тесты: 3 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0048`, прошёл код-ревью