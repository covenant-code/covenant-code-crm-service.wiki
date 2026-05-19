# Техническое задание: CRM | Backend | Обновить данные группы (PUT /api/v1/groups/{id})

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

Реализовать эндпоинт полного обновления атрибутов учебной группы. Операция следует семантике HTTP PUT: все поля объекта перезаписываются значениями из запроса. Изменение статуса группы через этот эндпоинт не предусмотрено — переходы по статусной машине реализованы отдельным эндпоинтом `PATCH /api/v1/groups/{id}/status` (CCCRM-0033). Это принципиальное разделение: данные и статус меняются независимо.

**Контекст:** задача опирается на инфраструктуру CCCRM-0029. Ключевое бизнес-ограничение: группы в финальных статусах (`COMPLETED`, `CANCELLED`) не подлежат редактированию. Также, как и при создании, при смене учителя необходима проверка его роли.

**Перед началом убедись, что задача CCCRM-0029 выполнена.**

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `PUT` |
| URL | `/api/v1/groups/{id}` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT |
| Доступные роли | `ADMIN`, `MANAGER` |

### 2.2 Path-параметры

| Параметр | Тип | Описание |
|---------|-----|---------|
| `id` | Long | ID обновляемой группы |

### 2.3 Входные данные — `StudyGroupUpdateRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `name` | String | да | `@NotBlank`, max 255 | Название группы |
| `courseId` | Long | да | `@NotNull` | ID курса |
| `teacherId` | Long | да | `@NotNull` | ID пользователя с ролью `TEACHER` |
| `startDate` | LocalDate | да | `@NotNull` | Дата начала занятий |

### 2.4 Выходные данные — успех HTTP 200

**`StudyGroupResponse`** — актуальное состояние группы после обновления.

### 2.5 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Группа не найдена | 404 | `resource-not-found` | `"StudyGroup с id {id} не найдена"` |
| Группа завершена или отменена | 400 | `bad-request` | `"Нельзя редактировать группу в статусе {status}"` |
| Учитель не имеет роли TEACHER | 400 | `bad-request` | `"Пользователь с id {teacherId} не является учителем"` |
| Курс не найден | 404 | `resource-not-found` | `"Course с id {courseId} не найден"` |
| Учитель не найден | 404 | `resource-not-found` | `"User с id {teacherId} не найден"` |
| Ошибки валидации | 400 | `validation-error` | Список нарушений |
| Нет авторизации | 401 | — | — |
| Нет прав доступа | 403 | — | — |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `StudyGroupUpdateRequest` | `dto/group/StudyGroupUpdateRequest.java` | DTO запроса на обновление группы |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что добавить |
|-----------|------|-------------|
| `StudyGroupService` | `service/StudyGroupService.java` | Объявить метод `update(Long id, StudyGroupUpdateRequest request)` |
| `StudyGroupServiceImpl` | `service/impl/StudyGroupServiceImpl.java` | Реализовать метод `update` |
| `StudyGroupController` | `controller/StudyGroupController.java` | Добавить обработчик `PUT /{id}` |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `StudyGroupRepository` | `repository/StudyGroupRepository.java` | Поиск и сохранение группы |
| `CourseRepository` | `repository/CourseRepository.java` | Проверка существования нового курса |
| `UserRepository` | `repository/UserRepository.java` | Поиск нового учителя |
| `StudyGroupMapper` | `mapper/StudyGroupMapper.java` | Маппинг обновлённой сущности в DTO |
| `GroupStatus` | `entity/enums/GroupStatus.java` | Проверка финальных статусов |
| `RoleName` | `entity/enums/RoleName.java` | Проверка роли учителя |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Если группа/курс/учитель не найдены |
| `BadRequestException` | `exception/BadRequestException.java` | Если группа в финальном статусе или роль неверна |

### 3.4 Поток данных

```
PUT /api/v1/groups/{id}  {StudyGroupUpdateRequest}
           │
           ▼
  StudyGroupController.update(id, @Valid @RequestBody request)
           │
           ▼
  StudyGroupServiceImpl.update(id, request)
           │
           ├── studyGroupRepository.findById(id)
           │       └── пусто → throw ResourceNotFoundException("StudyGroup", id)
           │
           ├── group.getStatus() == COMPLETED или CANCELLED?
           │       └── да → throw BadRequestException("Нельзя редактировать")
           │
           ├── courseRepository.findById(courseId)
           │       └── пусто → throw ResourceNotFoundException("Course", courseId)
           │
           ├── userRepository.findById(teacherId)
           │       └── пусто → throw ResourceNotFoundException("User", teacherId)
           │
           ├── teacher.getRole().getName() != TEACHER?
           │       └── да → throw BadRequestException("Не является учителем")
           │
           ├── group.setName / setCourse / setTeacher / setStartDate
           │
           ├── studyGroupRepository.save(group)
           │
           └── return studyGroupMapper.toResponse(savedGroup)
           │
           ▼
  HTTP 200 OK  {StudyGroupResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать `StudyGroupUpdateRequest`

Создай DTO в пакете `dto/group`. По составу полей он совпадает с `StudyGroupCreateRequest`, за исключением двух отличий: поле `studentIds` здесь отсутствует (управление составом студентов группы вынесено в отдельные эндпоинты CCCRM-0034 и CCCRM-0035), и все четыре поля являются обязательными — это PUT-операция, при которой клиент всегда передаёт полное состояние объекта. Используй Lombok и аннотации валидации с русскоязычными сообщениями.

### 4.2 Объявить метод в `StudyGroupService`

Добавь в интерфейс объявление метода `update`, принимающего идентификатор группы и объект запроса. Метод возвращает `StudyGroupResponse`.

### 4.3 Реализовать метод `update` в `StudyGroupServiceImpl`

Реализация следует паттерну "найти — проверить — обновить — сохранить — вернуть".

Первый шаг — поиск существующей группы. Если группа не найдена — `ResourceNotFoundException`.

Второй шаг — проверка статуса. Это критически важная бизнес-проверка, которая должна выполняться сразу после загрузки группы, до любых других операций. Логика: группы в статусах `COMPLETED` и `CANCELLED` являются финальными — они завершены или отменены, и редактирование их данных не имеет смысла с бизнес-точки зрения. Если статус группы совпадает с одним из финальных — выброси `BadRequestException` с сообщением, указывающим текущий статус.

Третий шаг — загрузка нового курса и проверка его существования. Если курс не найден — `ResourceNotFoundException`.

Четвёртый шаг — загрузка нового учителя и проверка его существования. Если не найден — `ResourceNotFoundException`.

Пятый шаг — проверка роли учителя. Пользователь, назначаемый учителем группы, обязан иметь роль `TEACHER`. Если роль не совпадает — `BadRequestException`.

Шестой шаг — обновление полей группы: `name`, `course`, `teacher`, `startDate`. Поле `students` и поле `status` в этом методе не меняются.

Седьмой шаг — сохранение через репозиторий и возврат результата через маппер.

Пометь метод аннотацией `@Transactional`.

### 4.4 Добавить обработчик в `StudyGroupController`

Добавь метод для обработки PUT-запросов к пути с переменной идентификатора. Параметры принимаются через `@PathVariable` и `@RequestBody @Valid`. Метод возвращает HTTP 200 с телом `StudyGroupResponse`.

Защити через `@PreAuthorize` с ролями `ADMIN` и `MANAGER`. Добавь Swagger-аннотации с кодами ответов: 200, 400, 401, 403, 404.

---

## 5. Примеры запросов и ответов

### 5.1 Успешное обновление

**Request:**
```http
PUT /api/v1/groups/1
Content-Type: application/json
Authorization: Bearer {token}

{
  "name": "Java Backend — лето 2026",
  "courseId": 1,
  "teacherId": 4,
  "startDate": "2026-07-01"
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "Java Backend — лето 2026",
  "course": {"id": 1, "name": "Java Backend Developer"},
  "teacher": {"id": 4, "firstName": "Мария", "lastName": "Петрова"},
  "students": [{"id": 1, "firstName": "Алиса", "lastName": "Смирнова"}],
  "startDate": "2026-07-01",
  "status": "DRAFT",
  "createdAt": "2026-05-19T10:00:00",
  "updatedAt": "2026-05-19T14:00:00"
}
```

### 5.2 Попытка редактировать завершённую группу

**Response (400 Bad Request):**
```json
{
  "type": "bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Нельзя редактировать группу в статусе COMPLETED"
}
```

### 5.3 Новый учитель не имеет роли TEACHER

**Response (400 Bad Request):**
```json
{
  "type": "bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Пользователь с id 7 не является учителем"
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`StudyGroupServiceImplTest`)

**Тест 1: успешное обновление (200)**
- Группа найдена со статусом `DRAFT`
- Новый курс и учитель найдены, учитель с ролью `TEACHER`
- Проверить: поля обновлены, возвращается `StudyGroupResponse`

**Тест 2: группа в финальном статусе (400)**
- Группа со статусом `COMPLETED`
- Проверить: выбрасывается `BadRequestException`

**Тест 3: группа в статусе CANCELLED (400)**
- Группа со статусом `CANCELLED`
- Проверить: выбрасывается `BadRequestException`

**Тест 4: группа не найдена (404)**
- `studyGroupRepository.findById(99L)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`

**Тест 5: новый учитель не найден (404)**
- Проверить: выбрасывается `ResourceNotFoundException` с типом `"User"`

**Тест 6: новый учитель не имеет роли TEACHER (400)**
- Проверить: выбрасывается `BadRequestException`

### 6.2 Интеграционные тесты (`StudyGroupControllerIntegrationTest`)

**Тест 1: успешное обновление (200)**
- Создать группу в статусе `DRAFT`
- Отправить PUT с валидными данными
- Проверить: HTTP 200, поля изменились

**Тест 2: группа в COMPLETED (400)**
- Создать группу с `status = COMPLETED`
- Отправить PUT
- Проверить: HTTP 400, `$.type = "bad-request"`

**Тест 3: новый учитель — не TEACHER (400)**
- Проверить: HTTP 400

**Тест 4: TEACHER не может обновить группу (403)**
- Отправить PUT с токеном роли `TEACHER`
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ Создан `StudyGroupUpdateRequest` с аннотациями валидации
- ✅ Метод `update(Long id, StudyGroupUpdateRequest)` добавлен в сервис и реализован
- ✅ Группы в статусах `COMPLETED` и `CANCELLED` не поддаются редактированию → HTTP 400
- ✅ Новый учитель проверяется на наличие роли `TEACHER` → иначе HTTP 400
- ✅ Несуществующие group/course/teacher → HTTP 404
- ✅ Статус группы и список студентов не изменяются при вызове этого эндпоинта
- ✅ Эндпоинт доступен только `ADMIN` и `MANAGER`
- ✅ Метод помечен `@Transactional`
- ✅ Swagger UI отображает эндпоинт с кодами 200, 400, 401, 403, 404
- ✅ Unit-тесты: 6 сценариев, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0032`, прошёл код-ревью

---