# Техническое задание: CRM | Backend | Получить курс по ID (GET /api/v1/courses/{id})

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

Реализовать эндпоинт получения детальной информации об одном курсе по его идентификатору. Этот эндпоинт используется при открытии карточки курса в интерфейсе CRM.

**Контекст:** задача минимальная по объёму — новые классы не создаются. Требуется добавить один метод в сервис и один обработчик в контроллер. Логика поиска с выбросом исключения при отсутствии записи — это стандартный паттерн, который будет применяться во всех последующих модулях CRM.

**Перед началом убедись, что задача CCCRM-0012 выполнена** — все базовые компоненты модуля курсов должны существовать.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/courses/{id}` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Все аутентифицированные пользователи |

### 2.2 Параметры пути

| Параметр | Тип | Описание |
|----------|-----|---------|
| `id` | Long | Идентификатор курса |

### 2.3 Выходные данные — успех HTTP 200

**`CourseResponse`** — тот же DTO, что и при создании:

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
| Курс с таким `id` не найден | 404 | `resource-not-found` | `"Course with id {id} not found"` |
| Нет токена или токен недействителен | 401 | — | — |

> Обработчик `ResourceNotFoundException` уже зарегистрирован в `GlobalExceptionHandler` и возвращает корректный `ProblemDetail` с типом `resource-not-found`. Тебе нужно лишь выбросить это исключение в сервисе.

---

## 3. Архитектура

### 3.1 Изменения в существующих компонентах

| Компонент | Путь | Что добавить |
|-----------|------|-------------|
| `CourseService` | `service/CourseService.java` | Метод `getById(Long id)` → `CourseResponse` |
| `CourseServiceImpl` | `service/impl/CourseServiceImpl.java` | Реализация `getById`: поиск с выбросом 404 |
| `CourseController` | `controller/CourseController.java` | Метод `getById` с `@PathVariable Long id` |

### 3.2 Существующие компоненты — использовать без изменений

| Компонент | Зачем нужен |
|-----------|-------------|
| `CourseRepository` | `findById(id)` — стандартный метод `JpaRepository` |
| `CourseMapper` | Маппинг найденной сущности в `CourseResponse` |
| `ResourceNotFoundException` | Выбрасывается, если курс не найден |

### 3.3 Поток данных

```
GET /api/v1/courses/1
           │
           ▼
  CourseController.getById(@PathVariable Long id)
           │
           ▼
  CourseServiceImpl.getById(id)
           │
           ├── courseRepository.findById(id)
           │       └── Optional.empty() → throw new ResourceNotFoundException("Course", id)
           │
           └── CourseMapper.toResponse(course) → CourseResponse
           │
           ▼
  HTTP 200 OK  {CourseResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Реализовать `getById` в `CourseServiceImpl`

**Файл:** `src/main/java/com/covenantcode/crm/service/impl/CourseServiceImpl.java`

Добавь метод `getById`, принимающий `Long id` и возвращающий `CourseResponse`. Используй `courseRepository.findById(id)` — этот метод возвращает `Optional<Course>`. Если курс не найден, нужно выбросить `ResourceNotFoundException`, передав имя сущности и идентификатор — посмотри на конструктор этого класса в пакете `exception`, чтобы передать аргументы в правильном порядке.

Пометь метод аннотацией `@Transactional(readOnly = true)`. Читающие методы всегда должны использовать эту аннотацию: она сообщает Hibernate, что в рамках транзакции изменений не будет, что позволяет использовать более лёгкий режим работы с контекстом и повышает производительность. Это особенно важно при высокой нагрузке, когда таких запросов много.

### 4.2 Добавить метод в `CourseController`

**Файл:** `src/main/java/com/covenantcode/crm/controller/CourseController.java`

Добавь метод для обработки `GET /api/v1/courses/{id}`. Переменная пути извлекается с помощью `@PathVariable` — убедись, что тип параметра в сигнатуре метода объявлен как `Long`, а не `String` или `Integer`. Несоответствие типов приведёт к ошибке преобразования при некорректном запросе.

Ограничений по ролям нет — достаточно базовой аутентификации.

Добавь `@Operation` и `@ApiResponses` для Swagger: опиши коды ответов 200, 401 и 404.

---

## 5. Примеры запросов и ответов

### 5.1 Курс найден — HTTP 200

**Request:**
```http
GET /api/v1/courses/1
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):**
```json
{
  "id": 1,
  "title": "Java для начинающих",
  "description": "Полный курс по Java с нуля до Junior-уровня.",
  "durationInWeeks": 16,
  "price": 45000.00,
  "status": "ACTIVE",
  "createdAt": "2026-05-19T10:00:00",
  "updatedAt": "2026-05-19T10:00:00"
}
```

### 5.2 Курс не найден — HTTP 404

**Request:**
```http
GET /api/v1/courses/999
Authorization: Bearer eyJhbGci...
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

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`CourseServiceImplTest`)

> Чистые unit-тесты с Mockito.

**Тест 1: курс найден — возвращается `CourseResponse`**
- `courseRepository.findById(1L)` → `Optional.of(course)` с заполненными полями
- Проверить: `response.getId() = 1`
- Проверить: `response.getTitle()` соответствует данным тестовой сущности

**Тест 2: курс не найден — выбрасывается `ResourceNotFoundException`**
- `courseRepository.findById(999L)` → `Optional.empty()`
- Проверить: метод выбрасывает `ResourceNotFoundException`
- Проверить: `courseMapper.toResponse(...)` **не вызывался**

### 6.2 Интеграционные тесты (`CourseControllerIntegrationTest`)

> Наследовать от `BaseIntegrationTest`. Использовать `MockMvc`.

**Тест 1: курс найден — HTTP 200 с полным `CourseResponse`**
- Создать курс в БД через репозиторий, запомнить его `id`
- Отправить GET `/api/v1/courses/{id}`
- Проверить: HTTP 200
- Проверить: `$.id`, `$.title`, `$.status` соответствуют созданному курсу

**Тест 2: курс не найден — HTTP 404**
- Отправить GET `/api/v1/courses/99999`
- Проверить: HTTP 404
- Проверить: `$.type = "resource-not-found"`
- Проверить: `$.status = 404`

**Тест 3: запрос без токена — HTTP 401**
- Отправить GET без заголовка `Authorization`
- Проверить: HTTP 401

---

## 7. Критерии успеха

- ✅ Метод `getById(Long id)` добавлен в интерфейс `CourseService` и реализован в `CourseServiceImpl`
- ✅ При существующем `id` возвращается HTTP 200 с полным `CourseResponse`
- ✅ При несуществующем `id` выбрасывается `ResourceNotFoundException`, клиент получает HTTP 404 с `ProblemDetail`
- ✅ Метод помечен `@Transactional(readOnly = true)`
- ✅ Запрос без токена возвращает HTTP 401
- ✅ Swagger UI отображает эндпоинт с кодами ответов 200, 401, 404
- ✅ Unit-тесты: 2 сценария, все зелёные
- ✅ Интеграционные тесты: 3 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0013`, прошёл код-ревью

---