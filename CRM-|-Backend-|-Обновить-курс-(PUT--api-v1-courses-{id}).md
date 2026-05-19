# Техническое задание: CRM | Backend | Обновить курс (PUT /api/v1/courses/{id})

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

Реализовать эндпоинт полного обновления курса. Менеджер или администратор может изменить любые атрибуты курса: название, описание, продолжительность, цену и статус. Операция выполняется методом PUT — все поля заменяются значениями из запроса.

**Контекст:** в этой задаче вводится паттерн «загрузить — обновить — сохранить» (load-update-save), который является стандартным для операций обновления сущностей в JPA. Этот же паттерн будет применяться во всех последующих модулях CRM.

**Перед началом убедись, что задача CCCRM-0013 выполнена** — метод `getById` и все базовые компоненты модуля курсов должны существовать.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `PUT` |
| URL | `/api/v1/courses/{id}` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Роли `ADMIN`, `MANAGER` |

### 2.2 Параметры пути

| Параметр | Тип | Описание |
|----------|-----|---------|
| `id` | Long | Идентификатор обновляемого курса |

### 2.3 Входные данные — `CourseUpdateRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `title` | String | да | `@NotBlank`, max 255 | Новое название курса |
| `description` | String | нет | — | Новое описание курса |
| `durationInWeeks` | Integer | да | `@NotNull`, `@Positive` | Новая продолжительность в неделях |
| `price` | BigDecimal | да | `@NotNull`, `@PositiveOrZero` | Новая стоимость |
| `status` | CourseStatus | да | `@NotNull` | Новый статус |

> Это операция PUT — полное замещение ресурса. Все поля обязательны (за исключением `description`). Передавая только часть полей, клиент рискует затереть остальные значением `null`.

### 2.4 Выходные данные — успех HTTP 200

**`CourseResponse`** — тот же DTO, что и при создании и чтении, с обновлёнными значениями полей.

### 2.5 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Курс с таким `id` не найден | 404 | `resource-not-found` | `"Course with id {id} not found"` |
| Ошибки валидации полей | 400 | `validation-error` | Список полей с нарушениями |
| Нет токена или токен недействителен | 401 | — | — |
| Роль не `ADMIN` и не `MANAGER` | 403 | — | — |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `CourseUpdateRequest` | `dto/course/CourseUpdateRequest.java` | DTO запроса полного обновления |

### 3.2 Изменения в существующих компонентах

| Компонент | Путь | Что добавить |
|-----------|------|-------------|
| `CourseService` | `service/CourseService.java` | Метод `update(Long id, CourseUpdateRequest request)` → `CourseResponse` |
| `CourseServiceImpl` | `service/impl/CourseServiceImpl.java` | Реализация `update` по паттерну load-update-save |
| `CourseController` | `controller/CourseController.java` | Метод `update` с `@PathVariable` и `@Valid @RequestBody` |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Зачем нужен |
|-----------|-------------|
| `CourseRepository` | `findById` для загрузки, `save` для сохранения |
| `CourseMapper` | Маппинг сохранённой сущности в `CourseResponse` |
| `ResourceNotFoundException` | Если курс не найден по `id` |

### 3.4 Поток данных

```
PUT /api/v1/courses/1  {CourseUpdateRequest}
           │
           ▼
  CourseController.update(@PathVariable id, @Valid @RequestBody request)
           │
           ▼
  CourseServiceImpl.update(id, request)
           │
           ├── courseRepository.findById(id)
           │       └── Optional.empty() → throw ResourceNotFoundException("Course", id)
           │
           ├── course.setTitle(request.getTitle())
           ├── course.setDescription(request.getDescription())
           ├── course.setDurationInWeeks(request.getDurationInWeeks())
           ├── course.setPrice(request.getPrice())
           └── course.setStatus(request.getStatus())
           │
           ├── courseRepository.save(course)
           │
           └── CourseMapper.toResponse(savedCourse) → CourseResponse
           │
           ▼
  HTTP 200 OK  {CourseResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать `CourseUpdateRequest`

**Файл:** `src/main/java/com/covenantcode/crm/dto/course/CourseUpdateRequest.java`

Создай DTO с полями из раздела 2.3. Аннотации валидации — те же, что и в `CourseCreateRequest`. На этом этапе стоит задать себе вопрос: могли бы `CourseCreateRequest` и `CourseUpdateRequest` быть одним классом? Технически — да, структура полей почти совпадает. Однако разделение на два класса оправдано: в будущем требования могут разойтись (например, при создании какие-то поля станут опциональными, а при обновлении — обязательными), и тогда изменение одного DTO не затронет другое. Сейчас создай отдельный класс — это безопаснее с точки зрения эволюции кода.

Поле `status` здесь обязательно (`@NotNull`), в отличие от `CourseCreateRequest`, где оно необязательно (сервис устанавливает значение по умолчанию). При полном обновлении клиент должен явно передать желаемый статус.

### 4.2 Реализовать `update` в `CourseServiceImpl`

**Файл:** `src/main/java/com/covenantcode/crm/service/impl/CourseServiceImpl.java`

Метод `update` должен следовать паттерну «загрузить — обновить — сохранить»:

Первый шаг — загрузить существующую сущность из базы по идентификатору. Используй `courseRepository.findById(id)`, и если курс не найден — выброси `ResourceNotFoundException`, как это сделано в методе `getById`. Это важно: нельзя обновить то, чего не существует, и клиент должен получить понятный ответ.

Второй шаг — обновить поля загруженной сущности значениями из запроса. Устанавливай значения напрямую через сеттеры. JPA при этом не делает немедленного запроса в базу — изменения фиксируются в контексте персистентности и будут сохранены при вызове `save`.

Третий шаг — сохранить сущность через `courseRepository.save(course)`. Метод `save` вернёт актуальное состояние сущности после сохранения — именно этот объект, а не объект запроса, нужно передать в маппер для формирования ответа. Не используй поля из `request` напрямую для построения `CourseResponse`: сохранённый объект содержит актуальные данные, включая обновлённое поле `updatedAt`.

### 4.3 Почему PUT, а не PATCH

PUT заменяет ресурс целиком: клиент передаёт полное новое состояние объекта. PATCH позволяет передавать только изменяемые поля, оставляя остальные нетронутыми. Для курсов выбран PUT: набор полей небольшой, частичное обновление не требуется, а полная замена проще в реализации и тестировании. Если в будущем понадобится частичное обновление (например, архивирование курса без изменения остальных полей) — это можно реализовать отдельным эндпоинтом с чёткой семантикой (например, `POST /api/v1/courses/{id}/archive`).

### 4.4 Добавить метод в `CourseController`

**Файл:** `src/main/java/com/covenantcode/crm/controller/CourseController.java`

Добавь метод для обработки `PUT /api/v1/courses/{id}`. Метод принимает два параметра: `@PathVariable Long id` и `@Valid @RequestBody CourseUpdateRequest request`. Без `@Valid` аннотации валидации в `CourseUpdateRequest` работать не будут — это частая ошибка.

Ограничение по ролям — через `@PreAuthorize`, как в методе создания курса из CCCRM-0011.

Метод возвращает HTTP 200 по умолчанию — дополнительных аннотаций для кода ответа не нужно.

Добавь Swagger-документацию с кодами 200, 400, 401, 403, 404.

---

## 5. Примеры запросов и ответов

### 5.1 Успешное обновление — HTTP 200

**Request:**
```http
PUT /api/v1/courses/1
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "title": "Java для начинающих — обновлённая версия",
  "description": "Курс обновлён с учётом Java 21. Включает новые возможности языка.",
  "durationInWeeks": 20,
  "price": 49900.00,
  "status": "ACTIVE"
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "title": "Java для начинающих — обновлённая версия",
  "description": "Курс обновлён с учётом Java 21. Включает новые возможности языка.",
  "durationInWeeks": 20,
  "price": 49900.00,
  "status": "ACTIVE",
  "createdAt": "2026-05-19T10:00:00",
  "updatedAt": "2026-05-19T15:30:00"
}
```

> Обрати внимание: `updatedAt` изменился, `createdAt` остался прежним.

### 5.2 Курс не найден — HTTP 404

**Request:**
```http
PUT /api/v1/courses/999
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "title": "Несуществующий курс",
  "durationInWeeks": 10,
  "price": 0.00,
  "status": "ACTIVE"
}
```

**Response (404 Not Found):**
```json
{
  "type": "resource-not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "Course with id 999 not found"
}
```

### 5.3 Ошибка валидации — HTTP 400

**Request:**
```http
PUT /api/v1/courses/1
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "title": "",
  "durationInWeeks": -1,
  "price": 1000.00,
  "status": "ACTIVE"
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
    { "field": "title", "message": "Название курса не может быть пустым" },
    { "field": "durationInWeeks", "message": "Продолжительность курса должна быть положительным числом" }
  ]
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`CourseServiceImplTest`)

> Чистые unit-тесты с Mockito.

**Тест 1: успешное обновление — поля изменились**
- `courseRepository.findById(1L)` → существующая сущность с исходными данными
- `courseRepository.save(any())` → сущность с обновлёнными данными
- Проверить: `response.getTitle()` равен новому значению из запроса
- Проверить: `response.getPrice()` равен новому значению из запроса
- Проверить: `courseRepository.save(...)` был вызван ровно один раз

**Тест 2: курс не найден — выбрасывается `ResourceNotFoundException`**
- `courseRepository.findById(999L)` → `Optional.empty()`
- Проверить: метод выбрасывает `ResourceNotFoundException`
- Проверить: `courseRepository.save(...)` **не вызывался**

### 6.2 Интеграционные тесты (`CourseControllerIntegrationTest`)

> Наследовать от `BaseIntegrationTest`. Использовать `MockMvc`.

**Тест 1: успешное обновление — HTTP 200, данные изменились**
- Создать курс в БД с исходными данными
- Отправить PUT с обновлёнными данными и токеном `ADMIN`
- Проверить: HTTP 200
- Проверить: `$.title`, `$.price`, `$.durationInWeeks` соответствуют новым значениям
- Проверить: запись в БД действительно изменилась (через репозиторий)

**Тест 2: курс не найден — HTTP 404**
- Отправить PUT `/api/v1/courses/99999`
- Проверить: HTTP 404, `$.type = "resource-not-found"`

**Тест 3: ошибка валидации — HTTP 400**
- Отправить PUT с пустым `title` и отрицательным `durationInWeeks`
- Проверить: HTTP 400, `$.type = "validation-error"`
- Проверить: `$.errors` содержит поля `title` и `durationInWeeks`

**Тест 4: роль `TEACHER` — HTTP 403**
- Отправить PUT с токеном пользователя роли `TEACHER`
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ Создан `CourseUpdateRequest` с теми же аннотациями валидации, что и `CourseCreateRequest`, плюс `@NotNull` на `status`
- ✅ Метод `update(Long id, CourseUpdateRequest)` реализован в `CourseServiceImpl` по паттерну load-update-save
- ✅ При несуществующем `id` выбрасывается `ResourceNotFoundException` → HTTP 404
- ✅ Ответ строится из сохранённой сущности, а не из объекта запроса
- ✅ Доступ разрешён только для ролей `ADMIN` и `MANAGER` — остальные получают 403
- ✅ Ошибки валидации возвращают HTTP 400 с перечислением нарушений
- ✅ Swagger UI отображает эндпоинт с кодами ответов 200, 400, 401, 403, 404
- ✅ Unit-тесты: 2 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0014`, прошёл код-ревью

---