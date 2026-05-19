# Техническое задание: CRM | Backend | Создать лида (POST /api/v1/leads)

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

Реализовать защищённый эндпоинт для создания нового лида в CRM образовательного центра. Лид — это потенциальный клиент, проявивший интерес к обучению. Менеджер фиксирует контактные данные лида, источник обращения и заинтересовавший курс, а затем ведёт его по воронке продаж вплоть до конвертации в студента.

**Контекст:** это первый эндпоинт модуля `leads`. В рамках этой задачи создаётся полный слой — от DTO до контроллера. Все последующие задачи модуля (`list`, `get by id`, `update`, `status change`, `comments`, `convert`) будут опираться на компоненты, созданные здесь: `LeadRepository`, `LeadMapper`, `LeadService`, `LeadController`.

**Перед началом убедись, что задача CCCRM-0011 (модуль `courses`) выполнена** — класс `Course` и `CourseRepository` должны существовать в проекте, так как лид может ссылаться на курс через поле `interestedCourseId`.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/leads` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Роли `ADMIN`, `MANAGER` |

### 2.2 Входные данные — `LeadCreateRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `firstName` | String | да | `@NotBlank`, max 100 | Имя лида |
| `lastName` | String | нет | max 100 | Фамилия лида |
| `phone` | String | да | `@NotBlank`, max 20 | Телефон лида |
| `email` | String | нет | `@Email`, max 255 | Email лида |
| `source` | String | нет | max 255 | Источник обращения (например, «ВКонтакте», «сайт», «реклама») |
| `interestedCourseId` | Long | нет | — | ID курса, которым интересуется лид |
| `comment` | String | нет | — | Произвольный комментарий при создании |
| `assignedManagerId` | Long | нет | — | ID менеджера, которому назначается лид |

### 2.3 Выходные данные — успех HTTP 201

**`LeadResponse`:**

| Поле | Тип | Описание |
|------|-----|---------|
| `id` | Long | Идентификатор лида |
| `firstName` | String | Имя |
| `lastName` | String | Фамилия |
| `phone` | String | Телефон |
| `email` | String | Email |
| `source` | String | Источник обращения |
| `interestedCourse` | CourseShortResponse | Вложенный объект с `id` и `title` курса (или `null`) |
| `status` | String | Статус лида, всегда `"NEW"` при создании |
| `comment` | String | Комментарий |
| `assignedManager` | UserShortResponse | Вложенный объект с `id`, `firstName`, `lastName` менеджера (или `null`) |
| `convertedStudentId` | Long | ID студента при конвертации, `null` при создании |
| `createdAt` | LocalDateTime | Дата и время создания |
| `updatedAt` | LocalDateTime | Дата и время последнего изменения |

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Ошибки валидации полей | 400 | `validation-error` | Список полей с нарушениями |
| Нет токена или токен недействителен | 401 | — | — |
| Роль не `ADMIN` и не `MANAGER` | 403 | — | — |
| Курс с `interestedCourseId` не найден | 404 | `resource-not-found` | `"Course с id {id} не найден"` |
| Менеджер с `assignedManagerId` не найден | 404 | `resource-not-found` | `"User с id {id} не найден"` |

> Формат ошибок уже реализован в `GlobalExceptionHandler`. Твоя задача — выбросить нужное исключение в сервисе, всё остальное сделает обработчик.

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `LeadCreateRequest` | `dto/lead/LeadCreateRequest.java` | DTO запроса создания лида |
| `LeadResponse` | `dto/lead/LeadResponse.java` | DTO ответа с вложенными объектами |
| `CourseShortResponse` | `dto/lead/CourseShortResponse.java` | Вложенный DTO: `id` + `title` курса |
| `UserShortResponse` | `dto/lead/UserShortResponse.java` | Вложенный DTO: `id`, `firstName`, `lastName` пользователя |
| `LeadMapper` | `mapper/LeadMapper.java` | MapStruct-маппер Lead ↔ DTO |
| `LeadService` | `service/LeadService.java` | Интерфейс сервиса |
| `LeadServiceImpl` | `service/impl/LeadServiceImpl.java` | Реализация бизнес-логики |
| `LeadRepository` | `repository/LeadRepository.java` | Доступ к таблице `leads` |
| `LeadController` | `controller/LeadController.java` | REST-контроллер |

### 3.2 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `Lead` | `entity/Lead.java` | JPA-сущность лида |
| `LeadStatus` | `entity/LeadStatus.java` | Enum статусов лида |
| `Course` | `entity/Course.java` | Связанная JPA-сущность курса |
| `User` | `entity/User.java` | Связанная JPA-сущность пользователя |
| `CourseRepository` | `repository/CourseRepository.java` | Поиск курса по ID |
| `UserRepository` | `repository/UserRepository.java` | Поиск менеджера по ID |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Исключение 404 |
| `GlobalExceptionHandler` | `exception/GlobalExceptionHandler.java` | Обработка ошибок |

### 3.3 Поток данных

```
POST /api/v1/leads  {LeadCreateRequest}
           │
           ▼
  LeadController.create(@Valid @RequestBody request)
           │
           ▼
  LeadServiceImpl.create(request)
           │
           ├── если request.interestedCourseId != null
           │       └── courseRepository.findById(id)
           │               └── пусто → throw ResourceNotFoundException("Course", id)
           │
           ├── если request.assignedManagerId != null
           │       └── userRepository.findById(id)
           │               └── пусто → throw ResourceNotFoundException("User", id)
           │
           ├── Lead lead = new Lead(...)
           │       └── lead.setStatus(LeadStatus.NEW)
           │
           ├── leadRepository.save(lead)
           │
           └── LeadMapper.toResponse(savedLead) → LeadResponse
           │
           ▼
  HTTP 201 Created  {LeadResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать вложенные DTO и `LeadCreateRequest`

Начни с самых простых компонентов — вложенных DTO для ответа. `CourseShortResponse` содержит только два поля: идентификатор курса и его название. `UserShortResponse` содержит три поля: идентификатор пользователя, имя и фамилию. Это намеренно упрощённые объекты — фронтенд получает достаточно информации для отображения без необходимости делать дополнительные запросы за полными данными курса или пользователя.

Затем создай `LeadCreateRequest` с полями из раздела 2.2. Обрати внимание на разницу между обязательными и необязательными полями: `firstName` и `phone` — обязательны и помечаются `@NotBlank`, остальные поля могут отсутствовать. Поле `email`, если передано, должно проходить проверку формата через `@Email`. Добавь к каждому ограничению сообщение об ошибке на русском языке.

После создай `LeadResponse` с полями из раздела 2.3, используя созданные вложенные DTO для `interestedCourse` и `assignedManager`.

### 4.2 Создать `LeadMapper`

Создай интерфейс с аннотацией `@Mapper` — в проекте настроен `defaultComponentModel = "spring"`, поэтому маппер автоматически становится Spring-бином без дополнительных параметров.

Маппинг сущности `Lead` в `LeadResponse` является нетривиальным, потому что в ответе используются вложенные DTO, а не сами сущности. Поле `interestedCourse` в `Lead` — это объект типа `Course`, из которого нужно извлечь `id` и `title` и поместить их в `CourseShortResponse`. Аналогично для `assignedManager` — это объект типа `User`, из которого нужно извлечь `id`, `firstName`, `lastName`. Изучи, как MapStruct позволяет описать маппинг вложенных объектов через отдельные методы-маперы: если объявить в том же интерфейсе метод `Course → CourseShortResponse` и метод `User → UserShortResponse`, то MapStruct будет использовать их автоматически при маппинге `Lead → LeadResponse`.

Для поля `convertedStudentId`: в сущности `Lead` хранится объект `Student convertedStudent`, а в DTO нужен только его `id`. Если связанный студент равен `null`, то и поле ответа должно быть `null`. Это можно решить через аннотацию `@Mapping` с выражением, извлекающим id.

### 4.3 Создать `LeadRepository`

Создай интерфейс, расширяющий `JpaRepository<Lead, Long>`. Для текущей задачи создания лида никаких дополнительных методов объявлять не нужно — стандартный `save()` полностью достаточен. Дополнительные методы для фильтрации и поиска будут добавлены в следующей задаче CCCRM-0017.

### 4.4 Создать `LeadService` и `LeadServiceImpl`

Объяви интерфейс `LeadService` с методом `create`, принимающим `LeadCreateRequest` и возвращающим `LeadResponse`.

В реализации `LeadServiceImpl` метод `create` должен выполнять следующее: если в запросе передан `interestedCourseId`, загрузи курс из `CourseRepository` — если курс не найден, брось `ResourceNotFoundException` с именем сущности `"Course"` и переданным ID. Аналогично поступи с `assignedManagerId` через `UserRepository`. Затем создай объект `Lead`, заполни все переданные поля, принудительно установи статус `LeadStatus.NEW` — это бизнес-правило: новый лид всегда начинает в статусе `NEW`, независимо от того, что пришло в запросе. Установи связанный курс и менеджера, если они были найдены. Сохрани через `leadRepository.save()` и верни маппированный ответ.

### 4.5 Пометить метод `create` аннотацией `@Transactional`

Все методы, изменяющие данные в базе (операции записи), должны выполняться в рамках транзакции. `@Transactional` гарантирует, что если в процессе выполнения метода произойдёт исключение, все изменения в базе данных будут отменены — база не окажется в частично изменённом состоянии. Для операции создания это особенно важно, если в будущем метод будет сохранять несколько связанных сущностей.

### 4.6 Создать `LeadController`

Создай REST-контроллер с базовым маппингом `/api/v1/leads`. Метод создания лида принимает `@RequestBody` с аннотацией `@Valid` — без неё аннотации валидации в DTO не будут активированы.

Ограничение по ролям задаётся через `@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")`. Помни, что Spring Security добавляет префикс `ROLE_` к именам ролей при проверке через `hasAnyRole()`, поэтому в самом выражении префикс указывать не нужно. Код ответа HTTP 201 задаётся аннотацией `@ResponseStatus(HttpStatus.CREATED)`.

Добавь Swagger-документацию через `@Operation` и `@ApiResponses` с описанием кодов 201, 400, 401, 403, 404 — посмотри на примеры существующих контроллеров в проекте.

---

## 5. Примеры запросов и ответов

### 5.1 Создание лида с полным набором полей

**Request:**
```http
POST /api/v1/leads
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "firstName": "Алексей",
  "lastName": "Смирнов",
  "phone": "+79161234567",
  "email": "aleksey.smirnov@gmail.com",
  "source": "ВКонтакте",
  "interestedCourseId": 1,
  "comment": "Интересуется вечерними занятиями",
  "assignedManagerId": 2
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "firstName": "Алексей",
  "lastName": "Смирнов",
  "phone": "+79161234567",
  "email": "aleksey.smirnov@gmail.com",
  "source": "ВКонтакте",
  "interestedCourse": {
    "id": 1,
    "title": "Java для начинающих"
  },
  "status": "NEW",
  "comment": "Интересуется вечерними занятиями",
  "assignedManager": {
    "id": 2,
    "firstName": "Иван",
    "lastName": "Петров"
  },
  "convertedStudentId": null,
  "createdAt": "2026-05-19T10:00:00",
  "updatedAt": "2026-05-19T10:00:00"
}
```

### 5.2 Создание лида с минимальным набором полей

**Request:**
```http
POST /api/v1/leads
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "firstName": "Мария",
  "phone": "+79260001122"
}
```

**Response (201 Created):**
```json
{
  "id": 2,
  "firstName": "Мария",
  "lastName": null,
  "phone": "+79260001122",
  "email": null,
  "source": null,
  "interestedCourse": null,
  "status": "NEW",
  "comment": null,
  "assignedManager": null,
  "convertedStudentId": null,
  "createdAt": "2026-05-19T10:05:00",
  "updatedAt": "2026-05-19T10:05:00"
}
```

> Обрати внимание: статус всегда `"NEW"` при создании, независимо от переданных данных.

### 5.3 Ошибка валидации — обязательные поля не переданы

**Request:**
```http
POST /api/v1/leads
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "email": "not-an-email"
}
```

**Response (400 Bad Request):**
```json
{
  "type": "validation-error",
  "title": "Bad Request",
  "status": 400,
  "detail": "Ошибка валидации",
  "errors": [
    { "field": "firstName", "message": "Имя лида обязательно" },
    { "field": "phone", "message": "Телефон лида обязателен" },
    { "field": "email", "message": "Некорректный формат email" }
  ]
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`LeadServiceImplTest`)

> Чистые unit-тесты с Mockito, без поднятия контекста Spring.

**Тест 1: создание лида со всеми полями**
- Подготовить `LeadCreateRequest` с заполненными `interestedCourseId` и `assignedManagerId`
- `courseRepository.findById(1L)` → возвращает объект `Course` с id=1
- `userRepository.findById(2L)` → возвращает объект `User` с id=2
- `leadRepository.save(any())` → возвращает сохранённый `Lead` с id=1
- Проверить: `response.getId() = 1`
- Проверить: `response.getStatus() = "NEW"`
- Проверить: `response.getInterestedCourse().getId() = 1`

**Тест 2: создание лида только с обязательными полями**
- Подготовить `LeadCreateRequest` только с `firstName` и `phone`
- `leadRepository.save(any())` → возвращает сохранённый `Lead` с id=2
- Проверить: `response.getStatus() = "NEW"`
- Проверить: `response.getInterestedCourse() = null`
- Проверить: `response.getAssignedManager() = null`

**Тест 3: несуществующий `interestedCourseId`**
- `courseRepository.findById(99L)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`
- Проверить: `leadRepository.save(...)` **не вызывался**

**Тест 4: пустое имя — ошибка валидации**
- Этот сценарий проверяется в интеграционном тесте на уровне HTTP, не в unit-тестах сервиса.

### 6.2 Интеграционные тесты (`LeadControllerIntegrationTest`)

> Наследовать от `BaseIntegrationTest`. Использовать `MockMvc` для HTTP-запросов.

**Тест 1: создание лида со всеми полями → HTTP 201**
- Предварительно создать `Course` в БД
- Предварительно создать `User` (менеджера) в БД
- Отправить POST с полным телом запроса
- Проверить: HTTP 201
- Проверить: `$.status = "NEW"`
- Проверить: `$.interestedCourse.id` совпадает с переданным

**Тест 2: создание лида только с обязательными полями → HTTP 201, статус NEW**
- Отправить POST только с `firstName` и `phone`
- Проверить: HTTP 201
- Проверить: `$.status = "NEW"`
- Проверить: `$.interestedCourse = null`

**Тест 3: несуществующий `interestedCourseId` → HTTP 404**
- Отправить POST с `interestedCourseId = 9999`
- Проверить: HTTP 404
- Проверить: `$.type = "resource-not-found"`

**Тест 4: пустое `firstName` → HTTP 400**
- Отправить POST без `firstName`
- Проверить: HTTP 400
- Проверить: `$.errors` содержит поле `firstName`

---

## 7. Критерии успеха

- ✅ Созданы: `LeadCreateRequest`, `LeadResponse`, `CourseShortResponse`, `UserShortResponse`, `LeadMapper`, `LeadService`, `LeadServiceImpl`, `LeadRepository`, `LeadController`
- ✅ Статус нового лида всегда `NEW`, независимо от входных данных
- ✅ При передаче `interestedCourseId`: если курс не найден — HTTP 404
- ✅ При передаче `assignedManagerId`: если менеджер не найден — HTTP 404
- ✅ `LeadResponse` содержит вложенные объекты `interestedCourse` и `assignedManager` (не просто ID)
- ✅ `convertedStudentId` равен `null` при создании
- ✅ Метод `create` в сервисе помечен `@Transactional`
- ✅ Ответ — HTTP 201
- ✅ Доступ только для ролей `ADMIN` и `MANAGER`, остальные получают 403
- ✅ Swagger UI отображает эндпоинт с кодами 201, 400, 401, 403, 404
- ✅ Unit-тесты: 3 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0016`, прошёл код-ревью

---