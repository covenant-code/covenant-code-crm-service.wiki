# Техническое задание: CRM | Backend | Контроль доступа для роли TEACHER

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Матрица доступа](#2-матрица-доступа)
3. [Архитектура](#3-архитектура)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры поведения](#5-примеры-поведения)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Реализовать ролевой контроль доступа для преподавателей (`TEACHER`). Преподаватель видит только те данные, которые относятся лично к нему: свои группы, студентов этих групп, своё расписание. Курсы доступны все (для просмотра/самообразования). Лиды и пользователи недоступны.

**Контекст:** эта задача не создаёт новых эндпоинтов, а модифицирует существующие сервисы. Реализуется после всех предыдущих задач модуля teachers (CCCRM-0054–0058) и после реализации основных модулей (CCCRM-0016–0044).

---

## 2. Матрица доступа

### 2.1 Что TEACHER видит и может делать

| Раздел | Эндпоинт | Поведение для TEACHER |
|--------|---------|----------------------|
| Группы | `GET /groups` | Только группы, где `teacher_id = currentUser.id` |
| Группы | `GET /groups/{id}` | Только если он является преподавателем этой группы, иначе 403 |
| Студенты группы | `GET /groups/{id}/students` | Только если он преподаватель этой группы |
| Студенты | `GET /students` | Только студенты его групп (подзапрос) |
| Студенты | `GET /students/{id}` | Только если студент состоит хотя бы в одной его группе |
| Занятия | `GET /lessons` | Только занятия, где `teacher_id = currentUser.id` |
| Занятия | `GET /lessons/{id}` | Только если он преподаватель этого занятия |
| Расписание группы | `GET /groups/{id}/lessons` | Только если он преподаватель этой группы |
| Расписание учителя | `GET /teachers/{teacherId}/lessons` | Только если `teacherId = currentUser.id` |
| Курсы | `GET /courses` | Все курсы (read-only) |
| Курсы | `GET /courses/{id}` | Любой курс (read-only) |
| Преподаватели | `GET /teachers` | Только преподаватели тех курсов, которые он ведёт |
| Преподаватели | `GET /teachers/{id}` | Только своя карточка (`id = currentUser.id`), иначе 403 |
| Посещаемость | `POST /lessons/{id}/attendance` | Только своих занятий |

### 2.2 Что TEACHER не может делать (403)

| Раздел | Запрет |
|--------|-------|
| Лиды | Любой доступ к `/leads/**` |
| Пользователи | Любой доступ к `/users/**` |
| Создание/изменение данных | POST/PUT/PATCH/DELETE для курсов, групп, студентов, занятий |

---

## 3. Архитектура

### 3.1 Принцип реализации

Использовать комбинацию двух механизмов:

**Механизм A — `@PreAuthorize` на уровне контроллера** (запрет доступа по роли):
```java
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
public ResponseEntity<LeadResponse> create(...) // TEACHER не пройдёт
```

**Механизм B — Авто-скоупинг в сервисе** (ограничение видимости данных):
```java
// В сервисе получить текущего пользователя
User currentUser = getCurrentUser(); // вспомогательный метод
if (currentUser.getRole().getName() == RoleName.TEACHER) {
    spec = spec.and(hasTeacher(currentUser.getId())); // принудительный фильтр
}
```

### 3.2 Вспомогательный метод получения текущего пользователя

Добавить в `BaseService` (или создать utility-класс `SecurityUtils`):

```java
protected User getCurrentUser() {
    String email = SecurityContextHolder.getContext()
        .getAuthentication().getName();
    return userRepository.findByEmail(email)
        .orElseThrow(() -> new ResourceNotFoundException("Текущий пользователь не найден"));
}
```

### 3.3 Компоненты, требующие изменений

| Компонент | Что изменить |
|-----------|-------------|
| `GroupServiceImpl.getAll(...)` | При TEACHER → добавить `teacherId = currentUser.id` к Specification |
| `GroupServiceImpl.getById(...)` | При TEACHER → проверить, что `group.teacher.id == currentUser.id`, иначе `ForbiddenException` |
| `StudentServiceImpl.getAll(...)` | При TEACHER → фильтровать только студентов из его групп через подзапрос |
| `StudentServiceImpl.getById(...)` | При TEACHER → проверить принадлежность к его группам |
| `LessonServiceImpl.getAll(...)` | При TEACHER → добавить `teacherId = currentUser.id` к Specification |
| `LessonServiceImpl.getById(...)` | При TEACHER → проверить, что `lesson.teacher.id == currentUser.id` |
| `TeacherServiceImpl.getAll(...)` | При TEACHER → фильтровать только коллег по курсам |
| `TeacherServiceImpl.getById(...)` | При TEACHER → разрешить только свою карточку |
| `AttendanceServiceImpl.mark(...)` | При TEACHER → проверить, что занятие его |
| Все write-эндпоинты (POST/PUT/DELETE) | `@PreAuthorize` запрет для TEACHER |

---

## 4. Алгоритм выполнения

### 4.1 Группы — авто-скоупинг

В `GroupServiceImpl.getAll(...)`:
```
if currentUser.role == TEACHER:
    принудительно добавить к Specification: group.teacher.id == currentUser.id
```

В `GroupServiceImpl.getById(id)`:
```
найти группу по id
if currentUser.role == TEACHER AND group.teacher.id != currentUser.id:
    throw ForbiddenException("Нет доступа к этой группе")
```

### 4.2 Студенты — авто-скоупинг

В `StudentServiceImpl.getAll(...)` при TEACHER:
```
добавить Specification: student IN (
    SELECT gs.student_id FROM group_students gs
    JOIN study_groups g ON gs.group_id = g.id
    WHERE g.teacher_id = currentUser.id
)
```

Реализуется через `JPA Subquery` в `StudentSpecifications`.

### 4.3 Занятия — авто-скоупинг

В `LessonServiceImpl.getAll(...)`:
```
if currentUser.role == TEACHER:
    добавить Specification: lesson.teacher.id == currentUser.id
```

### 4.4 Преподаватели — видимость коллег

В `TeacherServiceImpl.getAll(...)` при TEACHER:
```
courseIds = SELECT DISTINCT course_id FROM study_groups WHERE teacher_id = currentUser.id
добавить Specification: teacher.id IN (
    SELECT DISTINCT teacher_id FROM study_groups WHERE course_id IN courseIds
)
```

В `TeacherServiceImpl.getById(id)` при TEACHER:
```
if id != currentUser.id:
    throw ForbiddenException("Вы можете просматривать только свою карточку")
```

### 4.5 Запрет write-операций для TEACHER

Убедиться, что следующие методы контроллеров имеют `@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")`:
- `POST /courses`, `PUT /courses/{id}`, `DELETE /courses/{id}`
- `POST /groups`, `PUT /groups/{id}`, `PATCH /groups/{id}/status`
- `POST /groups/{id}/students`, `DELETE /groups/{id}/students/{studentId}`
- `POST /students`, `PUT /students/{id}`, `DELETE /students/{id}`
- `POST /lessons`, `PUT /lessons/{id}`, `DELETE /lessons/{id}`
- `GET /leads/**`, `POST /leads/**` — любой доступ

---

## 5. Примеры поведения

### 5.1 TEACHER запрашивает список групп

```http
GET /api/v1/groups
Authorization: Bearer <teacher-token>
```

**Ответ:** только группы, где teacher_id = ID текущего преподавателя. Другие группы не видны.

### 5.2 TEACHER пытается открыть чужую группу

```http
GET /api/v1/groups/99
Authorization: Bearer <teacher-token>
```

**Ответ — 403 Forbidden:**
```json
{
  "type": "forbidden",
  "title": "Forbidden",
  "status": 403,
  "detail": "Нет доступа к этой группе"
}
```

### 5.3 TEACHER пытается создать курс

```http
POST /api/v1/courses
Authorization: Bearer <teacher-token>
```

**Ответ — 403 Forbidden** (Spring Security отклоняет по `@PreAuthorize`).

### 5.4 TEACHER просматривает студентов

```http
GET /api/v1/students
Authorization: Bearer <teacher-token>
```

**Ответ:** только студенты из групп этого преподавателя.

---

## 6. Требования к тестам

### 6.1 Интеграционные тесты (`TeacherAccessControlIntegrationTest`)

Для каждого сценария создать в БД: двух teachers, две группы (одна с teacher1, одна с teacher2), студентов.

**Тест 1: TEACHER видит только свои группы**
- GET /groups с токеном teacher1 → только его группы

**Тест 2: TEACHER не видит чужую группу**
- GET /groups/{id} где group принадлежит teacher2 → 403

**Тест 3: TEACHER видит только своих студентов**
- GET /students с токеном teacher1 → только студенты его групп

**Тест 4: TEACHER не видит студента чужой группы**
- GET /students/{id} где студент только в группе teacher2 → 403

**Тест 5: TEACHER видит только свои занятия**
- GET /lessons с токеном teacher1 → только его занятия

**Тест 6: TEACHER не может создать курс**
- POST /courses с токеном teacher → 403

**Тест 7: TEACHER не может просматривать лиды**
- GET /leads с токеном teacher → 403

**Тест 8: TEACHER видит расписание только своих групп**
- GET /groups/{id}/lessons где group принадлежит teacher2 → 403

---

## 7. Критерии успеха

- ✅ TEACHER видит только свои группы, занятия и студентов своих групп
- ✅ TEACHER видит все курсы (read-only)
- ✅ TEACHER видит только преподавателей общих курсов
- ✅ TEACHER видит только свою карточку в разделе /teachers/{id}
- ✅ TEACHER не имеет доступа к лидам и пользователям
- ✅ TEACHER не может создавать/изменять/удалять курсы, группы, студентов, занятия
- ✅ Все 8 интеграционных тестов зелёные
- ✅ Существующие тесты (ADMIN и MANAGER) не сломаны
- ✅ PR открыт на ветке `feature/CCCRM-0059`
