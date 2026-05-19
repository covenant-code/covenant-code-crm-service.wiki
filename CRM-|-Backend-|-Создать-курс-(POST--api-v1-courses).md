# Техническое задание: CRM | Backend | Создать курс (POST /api/v1/courses)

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

Реализовать защищённый эндпоинт создания нового учебного курса в CRM образовательного центра. Курс — базовая единица учебного процесса: он объединяет группы, занятия и студентов.

**Контекст:** это первый эндпоинт модуля `courses`. В рамках этой задачи создаётся полный слой — от DTO до контроллера. Все последующие задачи по курсам (список, обновление, удаление) будут опираться на компоненты, созданные здесь.

**Перед началом убедись, что задача CCCRM-0007 (JPA-сущность `Course`) выполнена** — класс `Course` и enum `CourseStatus` должны существовать в пакете `entity`.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/courses` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Роли `ADMIN`, `MANAGER` |

### 2.2 Входные данные — `CourseCreateRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `title` | String | да | `@NotBlank`, max 255 | Название курса |
| `description` | String | нет | — | Описание курса (длинный текст) |
| `durationInWeeks` | Integer | да | `@NotNull`, `@Positive` | Продолжительность в неделях |
| `price` | BigDecimal | да | `@NotNull`, `@PositiveOrZero` | Стоимость курса (может быть 0 для бесплатных) |
| `status` | CourseStatus | нет | — | Статус курса; если не передан, сервис устанавливает `ACTIVE` |

### 2.3 Выходные данные — успех HTTP 201

**`CourseResponse`:**

| Поле | Тип | Описание |
|------|-----|---------|
| `id` | Long | Идентификатор курса |
| `title` | String | Название курса |
| `description` | String | Описание курса |
| `durationInWeeks` | Integer | Продолжительность в неделях |
| `price` | BigDecimal | Стоимость |
| `status` | String | Статус: `"ACTIVE"` или `"ARCHIVED"` |
| `createdAt` | LocalDateTime | Дата и время создания |
| `updatedAt` | LocalDateTime | Дата и время последнего изменения |

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Ошибки валидации полей | 400 | `validation-error` | Список полей с нарушениями |
| Нет токена или токен недействителен | 401 | — | — |
| Роль не `ADMIN` и не `MANAGER` | 403 | — | — |

> Формат ошибок уже реализован в `GlobalExceptionHandler`. Твоя задача — лишь корректно расставить аннотации валидации в DTO и `@Valid` в контроллере.

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `CourseCreateRequest` | `dto/course/CourseCreateRequest.java` | DTO запроса создания |
| `CourseResponse` | `dto/course/CourseResponse.java` | DTO ответа |
| `CourseMapper` | `mapper/CourseMapper.java` | MapStruct-маппер Course ↔ DTO |
| `CourseService` | `service/CourseService.java` | Интерфейс сервиса |
| `CourseServiceImpl` | `service/impl/CourseServiceImpl.java` | Реализация бизнес-логики |
| `CourseRepository` | `repository/CourseRepository.java` | Доступ к таблице `courses` |
| `CourseController` | `controller/CourseController.java` | REST-контроллер |

### 3.2 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `Course` | `entity/Course.java` | JPA-сущность, сохраняется в БД |
| `CourseStatus` | `entity/CourseStatus.java` | Enum статуса курса |
| `GlobalExceptionHandler` | `exception/GlobalExceptionHandler.java` | Обрабатывает ошибки валидации |

### 3.3 Поток данных

```
POST /api/v1/courses  {CourseCreateRequest}
           │
           ▼
  CourseController.create(@Valid @RequestBody request)
           │
           ▼
  CourseServiceImpl.create(request)
           │
           ├── если request.status == null → установить ACTIVE
           │
           ├── CourseMapper.toEntity(request) → Course
           │
           ├── courseRepository.save(course)
           │
           └── CourseMapper.toResponse(savedCourse) → CourseResponse
           │
           ▼
  HTTP 201 Created  {CourseResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать `CourseCreateRequest`

**Файл:** `src/main/java/com/covenantcode/crm/dto/course/CourseCreateRequest.java`

Создай DTO-класс с полями из раздела 2.2. Обрати внимание на поле `durationInWeeks`: оно должно быть строго положительным числом — ноль недель не имеет смысла как продолжительность курса. Аннотация `@Positive` из пакета `jakarta.validation.constraints` гарантирует, что значение будет больше нуля. Поле `price` при этом может быть равно нулю (бесплатный курс), поэтому для него подходит `@PositiveOrZero`.

Посмотри, как расставлены аннотации валидации в `RegisterRequest` из задачи CCCRM-0006 — там ты увидишь используемые в проекте аннотации и стиль сообщений об ошибках. Добавь к каждому ограничению сообщение на русском языке, как это сделано в образце.

Для генерации геттеров, сеттеров и конструкторов используй Lombok.

### 4.2 Создать `CourseResponse` и `CourseMapper`

**Файлы:**
- `src/main/java/com/covenantcode/crm/dto/course/CourseResponse.java`
- `src/main/java/com/covenantcode/crm/mapper/CourseMapper.java`

`CourseResponse` — это простой DTO с полями из раздела 2.3. Обрати внимание на поле `status`: в ответе это строка (`String`), а в сущности `Course` — enum `CourseStatus`. MapStruct умеет конвертировать enum в строку автоматически, используя метод `name()`, — посмотри, как `UserMapper` из задачи CCCRM-0008 решает аналогичную задачу для поля `role` типа `RoleName`.

Для маппера создай интерфейс с аннотацией `@Mapper` — в проекте настроен `defaultComponentModel = "spring"`, поэтому дополнительных параметров указывать не нужно, маппер автоматически станет Spring-бином. Объяви методы для конвертации: из запроса в сущность и из сущности в ответ.

### 4.3 Создать `CourseRepository`

**Файл:** `src/main/java/com/covenantcode/crm/repository/CourseRepository.java`

Создай интерфейс, расширяющий `JpaRepository<Course, Long>`. Для этой задачи никаких дополнительных методов объявлять не нужно — стандартного набора операций (`save`, `findById`, `findAll` и т.д.) достаточно. Дополнительные методы будут добавлены в следующих задачах.

### 4.4 Создать `CourseService` и `CourseServiceImpl`

**Файлы:**
- `src/main/java/com/covenantcode/crm/service/CourseService.java`
- `src/main/java/com/covenantcode/crm/service/impl/CourseServiceImpl.java`

Объяви интерфейс `CourseService` с методом `create`, принимающим `CourseCreateRequest` и возвращающим `CourseResponse`.

В реализации `CourseServiceImpl` обрати внимание на обработку поля `status`: если клиент не передал статус в запросе, поле будет `null`. В этом случае сервис должен самостоятельно установить значение `ACTIVE` до сохранения в базу. Это бизнес-правило: новый курс по умолчанию является активным. Логику с умолчанием лучше реализовать явно в сервисе, а не полагаться на аннотации или значения БД — так поведение становится очевидным при чтении кода.

После установки статуса используй `CourseMapper` для преобразования DTO в сущность, сохрани через `CourseRepository.save()` и верни маппированный ответ из сохранённой сущности.

### 4.5 Создать `CourseController`

**Файл:** `src/main/java/com/covenantcode/crm/controller/CourseController.java`

Создай REST-контроллер с базовым маппингом `/api/v1/courses`. Метод создания курса должен принимать `@RequestBody` с аннотацией `@Valid` — без неё аннотации валидации в DTO не будут работать.

Ограничение по ролям задаётся через `@PreAuthorize` — изучи, как указать несколько допустимых ролей через `hasAnyRole()`. Обрати внимание: Spring Security автоматически добавляет префикс `ROLE_` к именам ролей, это нужно учитывать при написании выражения.

Код ответа HTTP 201 задаётся аннотацией `@ResponseStatus` — найди правильную константу из `HttpStatus`.

Добавь Swagger-документацию через `@Operation` и `@ApiResponses` — опиши коды ответов 201, 400, 401 и 403. Посмотри на примеры существующих контроллеров в проекте для образца.

---

## 5. Примеры запросов и ответов

### 5.1 Создание курса с полным набором полей

**Request:**
```http
POST /api/v1/courses
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "title": "Java для начинающих",
  "description": "Полный курс по Java с нуля до Junior-уровня. Включает ООП, коллекции, многопоточность.",
  "durationInWeeks": 16,
  "price": 45000.00,
  "status": "ACTIVE"
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "title": "Java для начинающих",
  "description": "Полный курс по Java с нуля до Junior-уровня. Включает ООП, коллекции, многопоточность.",
  "durationInWeeks": 16,
  "price": 45000.00,
  "status": "ACTIVE",
  "createdAt": "2026-05-19T10:00:00",
  "updatedAt": "2026-05-19T10:00:00"
}
```

### 5.2 Создание курса с минимальным набором полей (статус не передан — устанавливается ACTIVE)

**Request:**
```http
POST /api/v1/courses
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "title": "Вводный курс по английскому",
  "durationInWeeks": 8,
  "price": 0.00
}
```

**Response (201 Created):**
```json
{
  "id": 2,
  "title": "Вводный курс по английскому",
  "description": null,
  "durationInWeeks": 8,
  "price": 0.00,
  "status": "ACTIVE",
  "createdAt": "2026-05-19T11:30:00",
  "updatedAt": "2026-05-19T11:30:00"
}
```

> Обрати внимание: `description` не был передан — поле `null` в ответе. `status` не был передан — сервис установил `ACTIVE`.

### 5.3 Ошибка валидации — отрицательная продолжительность

**Request:**
```http
POST /api/v1/courses
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "title": "Некорректный курс",
  "durationInWeeks": -5,
  "price": 10000.00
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
    { "field": "durationInWeeks", "message": "Продолжительность курса должна быть положительным числом" }
  ]
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`CourseServiceImplTest`)

> Чистые unit-тесты с Mockito, без поднятия контекста Spring.

**Тест 1: успешное создание курса со всеми полями**
- Подготовить `CourseCreateRequest` с заполненными полями, включая `status = ACTIVE`
- `courseRepository.save(any())` → возвращает сохранённую сущность с `id = 1`
- Проверить: `response.getId() = 1`
- Проверить: `response.getStatus() = "ACTIVE"`
- Проверить: `courseRepository.save(...)` был вызван ровно один раз

**Тест 2: статус не передан — устанавливается ACTIVE**
- Подготовить `CourseCreateRequest` с `status = null`
- `courseRepository.save(any())` → возвращает сущность со `status = ACTIVE`
- Проверить: сущность, переданная в `save()`, имеет `status = ACTIVE`
- Проверить: `response.getStatus() = "ACTIVE"`

**Тест 3: отрицательная продолжительность — 400**
- Передать запрос с `durationInWeeks = -3`
- Проверить: Spring Validation выбрасывает `ConstraintViolationException` или аналогичное исключение в зависимости от способа тестирования
- Проверить: `courseRepository.save(...)` **не вызывался**

**Тест 4: отрицательная цена — 400**
- Передать запрос с `price = -100`
- Аналогично тесту 3

**Тест 5: TEACHER пытается создать курс — 403**
- В интеграционном тесте (см. ниже) отправить запрос с токеном пользователя роли `TEACHER`
- Проверить: HTTP 403

### 6.2 Интеграционные тесты (`CourseControllerIntegrationTest`)

> Наследовать от `BaseIntegrationTest`. Использовать `MockMvc`.

**Тест 1: успешное создание — HTTP 201, все поля в ответе**
- Отправить POST с валидным телом и токеном `ADMIN` или `MANAGER`
- Проверить: HTTP 201
- Проверить: `$.id` не пустой
- Проверить: `$.title`, `$.durationInWeeks`, `$.price`, `$.status` соответствуют запросу

**Тест 2: статус не передан → в ответе `status = "ACTIVE"`**
- Отправить POST без поля `status`
- Проверить: `$.status = "ACTIVE"`

**Тест 3: `durationInWeeks` отрицательный → 400**
- Проверить: HTTP 400, `$.type = "validation-error"`

**Тест 4: `price` отрицательная → 400**
- Проверить: HTTP 400, `$.type = "validation-error"`

**Тест 5: запрос с токеном роли `TEACHER` → 403**
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ Созданы: `CourseCreateRequest`, `CourseResponse`, `CourseMapper`, `CourseService`, `CourseServiceImpl`, `CourseRepository`, `CourseController`
- ✅ При успешном запросе возвращается HTTP 201 с полным `CourseResponse`
- ✅ Если `status` не передан — сервис устанавливает `ACTIVE` до сохранения
- ✅ Валидация работает: отрицательный `durationInWeeks` и отрицательный `price` возвращают HTTP 400
- ✅ Доступ разрешён только для ролей `ADMIN` и `MANAGER` — остальные получают 403
- ✅ Swagger UI отображает эндпоинт с кодами ответов 201, 400, 401, 403
- ✅ Unit-тесты: минимум 4 сценария, все зелёные
- ✅ Интеграционные тесты: 5 сценариев, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0011`, прошёл код-ревью

---