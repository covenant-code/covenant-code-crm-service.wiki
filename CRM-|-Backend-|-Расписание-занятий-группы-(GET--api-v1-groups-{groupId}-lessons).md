# Техническое задание: CRM | Backend | Расписание занятий группы (GET /api/v1/groups/{groupId}/lessons)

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

Реализовать защищённый эндпоинт для получения полного расписания занятий конкретной учебной группы. Занятия возвращаются в виде списка, отсортированного по дате и времени начала. Пагинация отсутствует: расписание группы является конечным и обозримым по объёму набором данных — обычно несколько десятков занятий на весь курс.

**Доступ по ролям.** Администратор и менеджер видят расписание любой группы. Преподаватель видит только расписание тех групп, в которых он назначен преподавателем. Студент видит только расписание своих групп. Это требование отражает принцип минимальных привилегий: каждый пользователь получает доступ ровно к тем данным, которые ему нужны для работы.

**Контекст:** шестой эндпоинт модуля `lessons`. Эндпоинт вложен в ресурс `/groups` — это REST-соглашение для выражения иерархических отношений «группа содержит занятия». Логика ролевых ограничений аналогична CCCRM-0039.

**Перед началом убедись, что CCCRM-0037 выполнена.**

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/groups/{groupId}/lessons` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | `ADMIN`, `MANAGER` — любая группа; `TEACHER` — только свои группы; `STUDENT` — только свои группы |

### 2.2 Параметры пути

| Параметр | Тип | Описание |
|---------|-----|---------|
| `groupId` | Long | Идентификатор учебной группы |

### 2.3 Выходные данные — успех HTTP 200

**`List<LessonResponse>`** — упорядоченный список объектов `LessonResponse` из CCCRM-0037. Список отсортирован по `lessonDate` по возрастанию, затем по `startTime` по возрастанию.

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Нет токена или токен недействителен | 401 | — | — |
| Нет доступа к этой группе по роли | 403 | — | — |
| Группа с `groupId` не найдена | 404 | `resource-not-found` | `"StudyGroup с id {id} не найдена"` |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

В рамках этой задачи новые классы не создаются.

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что изменить |
|-----------|------|-------------|
| `LessonRepository` | `repository/LessonRepository.java` | Добавить метод `findByStudyGroupIdOrderByLessonDateAscStartTimeAsc(Long groupId)` |
| `LessonService` | `service/LessonService.java` | Добавить метод `getLessonsByGroup(Long groupId, Authentication authentication)` |
| `LessonServiceImpl` | `service/impl/LessonServiceImpl.java` | Реализовать с ролевыми проверками |
| `LessonController` | `controller/LessonController.java` | Добавить метод `getLessonsByGroup(...)` |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `LessonMapper` | `mapper/LessonMapper.java` | Маппинг `Lesson` → `LessonResponse` |
| `StudyGroupRepository` | `repository/StudyGroupRepository.java` | Проверка существования группы |
| `StudentRepository` | `repository/StudentRepository.java` | Проверка принадлежности студента к группе |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Исключение 404 |
| `ForbiddenException` | `exception/ForbiddenException.java` | Исключение 403 |

### 3.4 Поток данных

```
GET /api/v1/groups/{groupId}/lessons
           │
           ▼
  LessonController.getLessonsByGroup(groupId, authentication)
           │
           ▼
  LessonServiceImpl.getLessonsByGroup(groupId, authentication)
           │
           ├── studyGroupRepository.findById(groupId)
           │       └── пусто → throw ResourceNotFoundException("StudyGroup", groupId)
           │
           ├── currentUser = из authentication
           │
           ├── если TEACHER:
           │       └── group.getTeacher().getId() != currentUser.getId()
           │               → throw ForbiddenException
           │
           ├── если STUDENT:
           │       └── student не входит в group.getStudents()
           │               → throw ForbiddenException
           │
           ├── lessonRepository.findByStudyGroupIdOrderByLessonDateAscStartTimeAsc(groupId)
           │       → List<Lesson>
           │
           └── map(lessonMapper::toResponse) → List<LessonResponse>
           │
           ▼
  HTTP 200 OK  [LessonResponse]
```

---

## 4. Алгоритм выполнения

### 4.1 Добавить метод в `LessonRepository`

Добавь в интерфейс `LessonRepository` объявление метода `findByStudyGroupIdOrderByLessonDateAscStartTimeAsc`. Spring Data JPA построит реализацию этого метода автоматически по его имени: часть `findByStudyGroupId` означает фильтр по полю `studyGroup.id`, а часть `OrderByLessonDateAscStartTimeAsc` задаёт двухуровневую сортировку — сначала по дате занятия по возрастанию, затем по времени начала по возрастанию. Двухуровневая сортировка здесь необходима: в один день может быть несколько занятий, и порядок между ними должен определяться временем начала.

### 4.2 Реализовать ролевые ограничения

Базовая логика ролевых ограничений в этом эндпоинте идентична CCCRM-0039. Однако есть важный нюанс: здесь проверяется доступ к группе, а не к занятию. Для роли `TEACHER` проверяется, является ли текущий пользователь преподавателем именно этой группы (поле `studyGroup.teacher.id`), а не занятия. Для роли `STUDENT` — входит ли студент в список участников данной группы (`studyGroup.students`).

Ролевые проверки выполняются до запроса занятий из базы данных. Это позволяет сэкономить один SQL-запрос в случае, если пользователь не имеет доступа к группе.

### 4.3 Обработка пустого расписания

Если группа существует, пользователь имеет право доступа, но занятия ещё не созданы — метод репозитория вернёт пустой список. Это корректный результат и не является ошибкой. Метод возвращает `List<LessonResponse>` с нулевым количеством элементов, а HTTP-ответ будет иметь код 200 с телом `[]`. Это стандартное поведение: отсутствие данных не равно отсутствию ресурса. Ошибка 404 должна возвращаться только если сама группа не найдена.

### 4.4 Маппинг результата

После получения `List<Lesson>` из репозитория преобразуй каждый элемент в `LessonResponse` с помощью `lessonMapper::toResponse`. Используй метод `stream().map(...).collect(Collectors.toList())` или аналогичный способ потоковой обработки. Порядок элементов, обеспеченный базой данных через `ORDER BY`, сохраняется при маппинге.

### 4.5 Пометить метод аннотацией `@Transactional(readOnly = true)`

Операция только читает данные — пометь метод аннотацией `@Transactional(readOnly = true)` для оптимизации.

### 4.6 Добавить метод в контроллер

В `LessonController` добавь метод с маппингом `GET /api/v1/groups/{groupId}/lessons`. Обрати внимание: этот метод является частью `LessonController`, но его URL начинается с `/groups`. Это нормально — контроллер отвечает за логику занятий, а URL отражает иерархию ресурсов. Способ реализации: можно добавить аннотацию `@GetMapping` с полным путём `/api/v1/groups/{groupId}/lessons`, переопределив базовый маппинг контроллера для этого метода, или вынести его в отдельный `StudyGroupLessonsController` — оба варианта приемлемы, выбор за тобой. Ограничение по ролям — `@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER', 'TEACHER', 'STUDENT')")`.

---

## 5. Примеры запросов и ответов

### 5.1 Расписание группы — успешный ответ

**Request:**
```http
GET /api/v1/groups/1/lessons
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "studyGroup": { "id": 1, "name": "Java-группа июнь 2026" },
    "teacher": { "id": 3, "firstName": "Сергей", "lastName": "Иванов" },
    "topic": "Введение в Java",
    "description": null,
    "lessonDate": "2026-06-02",
    "startTime": "18:00",
    "endTime": "19:30",
    "createdAt": "2026-05-19T12:00:00",
    "updatedAt": "2026-05-19T12:00:00"
  },
  {
    "id": 2,
    "studyGroup": { "id": 1, "name": "Java-группа июнь 2026" },
    "teacher": { "id": 3, "firstName": "Сергей", "lastName": "Иванов" },
    "topic": "Условные операторы и циклы",
    "description": null,
    "lessonDate": "2026-06-05",
    "startTime": "18:00",
    "endTime": "19:30",
    "createdAt": "2026-05-19T12:05:00",
    "updatedAt": "2026-05-19T12:05:00"
  }
]
```

### 5.2 Группа существует, занятий нет — пустой список

**Response (200 OK):**
```json
[]
```

### 5.3 Группа не найдена

**Response (404 Not Found):**
```json
{
  "type": "resource-not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "StudyGroup с id 999 не найдена"
}
```

### 5.4 Преподаватель запрашивает расписание чужой группы

**Response (403 Forbidden)**

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`LessonServiceImplTest`)

**Тест 1: ADMIN получает расписание группы — успех**
- `studyGroupRepository.findById(1L)` → группа найдена
- `lessonRepository.findByStudyGroupIdOrderByLessonDateAscStartTimeAsc(1L)` → список из 2 занятий
- Проверить: возвращается список из 2 элементов

**Тест 2: TEACHER запрашивает расписание своей группы — успех**
- Группа с `teacher.id = 3`, `authentication` с userId=3 и ролью TEACHER
- Проверить: список возвращается успешно

**Тест 3: TEACHER запрашивает расписание чужой группы — `ForbiddenException`**
- Группа с `teacher.id = 3`, `authentication` с userId=5
- Проверить: выбрасывается `ForbiddenException`

**Тест 4: группа не найдена — `ResourceNotFoundException`**
- `studyGroupRepository.findById(99L)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`

### 6.2 Интеграционные тесты

**Тест 1: GET расписания активной группы → HTTP 200, список занятий**
- Создать группу и 3 занятия в разном порядке дат
- Проверить: HTTP 200, результат отсортирован по дате и времени

**Тест 2: группа не найдена → HTTP 404**

**Тест 3: TEACHER не своя группа → HTTP 403**

**Тест 4: STUDENT не своя группа → HTTP 403**

---

## 7. Критерии успеха

- ✅ В `LessonRepository` добавлен метод `findByStudyGroupIdOrderByLessonDateAscStartTimeAsc`
- ✅ Занятия отсортированы по дате по возрастанию, затем по времени начала по возрастанию
- ✅ Группа не найдена → HTTP 404
- ✅ `TEACHER` видит расписание только своих групп, иначе HTTP 403
- ✅ `STUDENT` видит расписание только своих групп, иначе HTTP 403
- ✅ Пустое расписание возвращает `[]` с HTTP 200, а не 404
- ✅ Метод помечен `@Transactional(readOnly = true)`
- ✅ Unit-тесты: 4 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0042`, прошёл код-ревью

---