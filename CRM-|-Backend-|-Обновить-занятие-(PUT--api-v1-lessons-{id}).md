# Техническое задание: CRM | Backend | Обновить занятие (PUT /api/v1/lessons/{id})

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

Реализовать защищённый эндпоинт для полного обновления занятия. Менеджер или администратор может изменить любые атрибуты занятия: группу, преподавателя, тему, описание, дату и время. При обновлении применяются те же бизнес-правила, что и при создании — с одним принципиальным отличием: при проверке пересечений расписания текущее обновляемое занятие должно быть исключено из проверки, иначе оно всегда конфликтовало бы само с собой.

**Контекст:** это четвёртый эндпоинт модуля `lessons`. Логика обновления аналогична созданию (CCCRM-0037), большинство проверок идентичны. Ключевое отличие — передача `excludeLessonId` в `LessonOverlapService` и дополнительное бизнес-правило: нельзя редактировать занятие группы в статусе `COMPLETED`.

**Перед началом убедись, что выполнены CCCRM-0037 и CCCRM-0037b.**

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `PUT` |
| URL | `/api/v1/lessons/{id}` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Роли `ADMIN`, `MANAGER` |

### 2.2 Параметры пути

| Параметр | Тип | Описание |
|---------|-----|---------|
| `id` | Long | Идентификатор обновляемого занятия |

### 2.3 Входные данные — `LessonUpdateRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `groupId` | Long | да | `@NotNull` | Новый или прежний ID учебной группы |
| `teacherId` | Long | да | `@NotNull` | Новый или прежний ID преподавателя |
| `topic` | String | да | `@NotBlank`, max 255 | Тема занятия |
| `description` | String | нет | max 1000 | Описание занятия |
| `lessonDate` | LocalDate | да | `@NotNull` | Дата занятия |
| `startTime` | LocalTime | да | `@NotNull` | Время начала |
| `endTime` | LocalTime | да | `@NotNull` | Время окончания |

### 2.4 Выходные данные — успех HTTP 200

**`LessonResponse`** — обновлённый объект занятия со всеми полями из CCCRM-0037.

### 2.5 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Ошибки валидации полей | 400 | `validation-error` | Список полей с нарушениями |
| `endTime` не позже `startTime` | 400 | `bad-request` | `"Время окончания должно быть позже времени начала"` |
| Группа занятия в статусе `COMPLETED` | 400 | `bad-request` | `"Нельзя редактировать занятия завершённой группы"` |
| Новая группа не в статусе `ACTIVE` | 400 | `bad-request` | `"Занятия можно создавать только для активных групп"` |
| Нет токена или токен недействителен | 401 | — | — |
| Роль не `ADMIN` и не `MANAGER` | 403 | — | — |
| Занятие с `id` не найдено | 404 | `resource-not-found` | `"Lesson с id {id} не найдено"` |
| Группа с `groupId` не найдена | 404 | `resource-not-found` | `"StudyGroup с id {id} не найдена"` |
| Преподаватель с `teacherId` не найден | 404 | `resource-not-found` | `"User с id {id} не найден"` |
| Пересечение занятий у преподавателя | 409 | `conflict` | `"У преподавателя уже есть занятие в это время"` |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `LessonUpdateRequest` | `dto/lesson/LessonUpdateRequest.java` | DTO запроса обновления занятия |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что изменить |
|-----------|------|-------------|
| `LessonService` | `service/LessonService.java` | Добавить метод `update(Long id, LessonUpdateRequest request)` |
| `LessonServiceImpl` | `service/impl/LessonServiceImpl.java` | Реализовать метод `update(...)` |
| `LessonController` | `controller/LessonController.java` | Добавить метод `update(...)` |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `LessonRepository` | `repository/LessonRepository.java` | Поиск и сохранение занятия |
| `LessonMapper` | `mapper/LessonMapper.java` | Маппинг в DTO |
| `StudyGroupRepository` | `repository/StudyGroupRepository.java` | Поиск группы |
| `UserRepository` | `repository/UserRepository.java` | Поиск преподавателя |
| `LessonOverlapService` | `service/LessonOverlapService.java` | Проверка пересечений с excludeLessonId |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Исключение 404 |
| `BadRequestException` | `exception/BadRequestException.java` | Исключение 400 |

### 3.4 Поток данных

```
PUT /api/v1/lessons/{id}  {LessonUpdateRequest}
           │
           ▼
  LessonController.update(id, @Valid @RequestBody request)
           │
           ▼
  LessonServiceImpl.update(id, request)
           │
           ├── lessonRepository.findById(id)
           │       └── пусто → throw ResourceNotFoundException("Lesson", id)
           │
           ├── если existingLesson.studyGroup.status == COMPLETED
           │       └── throw BadRequestException("Нельзя редактировать занятия завершённой группы")
           │
           ├── studyGroupRepository.findById(request.groupId)
           │       └── пусто → throw ResourceNotFoundException("StudyGroup", groupId)
           │       └── newGroup.status != ACTIVE → throw BadRequestException
           │
           ├── userRepository.findById(request.teacherId)
           │       └── пусто → throw ResourceNotFoundException("User", teacherId)
           │
           ├── если endTime <= startTime → throw BadRequestException
           │
           ├── lessonOverlapService.checkTeacherOverlap(
           │       teacherId, lessonDate, startTime, endTime, id  ← excludeLessonId = id
           │   )
           │
           ├── обновить поля существующего lesson
           ├── lessonRepository.save(lesson)
           │
           └── lessonMapper.toResponse(updatedLesson) → LessonResponse
           │
           ▼
  HTTP 200 OK  {LessonResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать `LessonUpdateRequest`

`LessonUpdateRequest` по структуре полностью идентичен `LessonCreateRequest` — те же поля с теми же аннотациями валидации. Создай его как отдельный класс, а не переиспользуй `LessonCreateRequest`. Наличие двух разных DTO — стандартная практика в коммерческой разработке: она позволяет в будущем изменить требования к обновлению независимо от требований к созданию, например, сделать часть полей необязательными при обновлении.

### 4.2 Реализовать метод `update` в сервисе

Метод `update` выполняет более широкую последовательность проверок, чем метод `create`, поскольку нужно учитывать как состояние существующего занятия, так и корректность новых данных.

Первым шагом загрузи само обновляемое занятие из репозитория. Если занятие не найдено, выброси `ResourceNotFoundException`. Это занятие необходимо загрузить первым, потому что одна из следующих проверок зависит от его текущего состояния — статуса связанной группы.

Вторым шагом проверь статус группы, к которой сейчас принадлежит загруженное занятие. Если эта группа находится в статусе `COMPLETED`, обновление запрещено. Бизнес-логика здесь следующая: завершённая группа является историческим артефактом, её расписание не должно изменяться постфактум, так как эти данные могут использоваться для формирования отчётов о проведённых занятиях. Выброси `BadRequestException` с понятным сообщением.

Третьим шагом загрузи новую группу по `groupId` из запроса. Если группа не найдена, выброси `ResourceNotFoundException`. Если найдена, но её статус не `ACTIVE`, также выброси `BadRequestException` — нельзя переназначить занятие на неактивную группу.

Четвёртым шагом загрузи преподавателя по `teacherId` из запроса. Если не найден, выброси `ResourceNotFoundException`.

Пятым шагом проверь корректность временного интервала: `endTime` должно быть строго позже `startTime`. Если нет — `BadRequestException`.

Шестым и ключевым шагом вызови `LessonOverlapService.checkTeacherOverlap`, передав в качестве последнего аргумента `excludeLessonId` идентификатор текущего обновляемого занятия. Это принципиальное отличие от операции создания, где передаётся `null`. Без этого параметра сервис проверки пересечений нашёл бы само обновляемое занятие в расписании этого же преподавателя на ту же дату, и любое обновление заканчивалось бы ошибкой 409. Исключение занятия из проверки позволяет корректно изменить его время: сервис сравнит новый интервал только с другими занятиями этого преподавателя, но не с самим собой.

После успешного прохождения всех проверок обнови поля существующего объекта занятия данными из запроса, сохрани через `lessonRepository.save()` и верни маппированный ответ.

### 4.3 Транзакционность операции обновления

Пометь метод `update` аннотацией `@Transactional`. В рамках этой транзакции выполняется чтение нескольких сущностей и затем сохранение обновлённого занятия. Если сохранение завершится ошибкой базы данных (например, нарушением уникального ограничения), транзакция откатится и данные останутся в исходном состоянии.

### 4.4 Добавить метод в контроллер

Добавь в `LessonController` метод для обработки `PUT /api/v1/lessons/{id}`. Путевой параметр `id` передаётся через `@PathVariable`. Тело запроса принимается через `@RequestBody` с аннотацией `@Valid`. Ограничение по ролям — `@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")`. Добавь Swagger-документацию с кодами 200, 400, 401, 403, 404, 409.

---

## 5. Примеры запросов и ответов

### 5.1 Успешное обновление занятия

**Request:**
```http
PUT /api/v1/lessons/1
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "groupId": 1,
  "teacherId": 3,
  "topic": "Введение в Java. Переменные и типы данных (обновлено)",
  "description": "Дополнен раздел про autoboxing",
  "lessonDate": "2026-06-02",
  "startTime": "18:00",
  "endTime": "20:00"
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "studyGroup": { "id": 1, "name": "Java-группа июнь 2026" },
  "teacher": { "id": 3, "firstName": "Сергей", "lastName": "Иванов" },
  "topic": "Введение в Java. Переменные и типы данных (обновлено)",
  "description": "Дополнен раздел про autoboxing",
  "lessonDate": "2026-06-02",
  "startTime": "18:00",
  "endTime": "20:00",
  "createdAt": "2026-05-19T12:00:00",
  "updatedAt": "2026-05-19T14:30:00"
}
```

### 5.2 Ошибка — группа в статусе COMPLETED

**Response (400 Bad Request):**
```json
{
  "type": "bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Нельзя редактировать занятия завершённой группы"
}
```

### 5.3 Ошибка — занятие не найдено

**Response (404 Not Found):**
```json
{
  "type": "resource-not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "Lesson с id 999 не найдено"
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`LessonServiceImplTest`)

**Тест 1: успешное обновление занятия**
- Существующее занятие в группе со статусом `ACTIVE`
- Новая группа со статусом `ACTIVE`, преподаватель найден
- `lessonOverlapService.checkTeacherOverlap(..., excludeLessonId=1)` → не выбрасывает
- `lessonRepository.save(any())` → сохранённое занятие
- Проверить: возвращается `LessonResponse` с обновлёнными полями

**Тест 2: группа занятия в статусе `COMPLETED` — `BadRequestException`**
- Существующее занятие в группе со статусом `COMPLETED`
- Проверить: выбрасывается `BadRequestException` немедленно

**Тест 3: занятие не найдено — `ResourceNotFoundException`**
- `lessonRepository.findById(99L)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`

**Тест 4: обновление без конфликта с самим собой**
- Занятие с id=1 существует у преподавателя, время 09:00–11:00
- Обновление: то же время, тот же преподаватель
- `checkTeacherOverlap(...)` вызван с `excludeLessonId = 1`
- Проверить: метод не выбрасывает исключений

**Тест 5: пересечение с другим занятием — `ConflictException`**
- `lessonOverlapService.checkTeacherOverlap(...)` → выбрасывает `ConflictException`
- Проверить: исключение пробрасывается из сервиса

### 6.2 Интеграционные тесты

**Тест 1: успешное обновление → HTTP 200, поля изменились**
**Тест 2: группа в статусе `COMPLETED` → HTTP 400**
**Тест 3: занятие не найдено → HTTP 404**
**Тест 4: пересечение занятий → HTTP 409**
**Тест 5: роль `TEACHER` → HTTP 403**

---

## 7. Критерии успеха

- ✅ Создан `LessonUpdateRequest` с идентичными `LessonCreateRequest` полями и валидацией
- ✅ Нельзя редактировать занятие группы в статусе `COMPLETED` → HTTP 400
- ✅ При проверке пересечений передаётся `excludeLessonId = id` — занятие не конфликтует само с собой
- ✅ Несуществующее занятие → HTTP 404
- ✅ Пересечение с другим занятием → HTTP 409
- ✅ Ответ — HTTP 200 с обновлёнными данными
- ✅ Метод `update` в сервисе помечен `@Transactional`
- ✅ Доступ только для `ADMIN` и `MANAGER`
- ✅ Unit-тесты: 5 сценариев, все зелёные
- ✅ Интеграционные тесты: 5 сценариев, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0040`, прошёл код-ревью

---