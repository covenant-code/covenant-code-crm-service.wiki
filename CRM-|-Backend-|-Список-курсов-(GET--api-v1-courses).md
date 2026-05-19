# Техническое задание: CRM | Backend | Список курсов (GET /api/v1/courses)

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

Реализовать эндпоинт получения постраничного списка курсов с возможностью фильтрации по статусу. Этот эндпоинт используется в интерфейсе CRM для отображения каталога курсов — его могут видеть все сотрудники системы, независимо от роли.

**Контекст:** задача расширяет компоненты, созданные в CCCRM-0011. Новые классы создавать не нужно — потребуется добавить метод в уже существующий сервис, репозиторий и контроллер.

**Перед началом убедись, что задача CCCRM-0011 выполнена** — `CourseController`, `CourseService`, `CourseRepository`, `CourseMapper` и `CourseResponse` должны существовать.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/courses` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Все аутентифицированные пользователи |

### 2.2 Query-параметры

| Параметр | Тип | Обязательное | Описание |
|----------|-----|-------------|---------|
| `status` | CourseStatus | нет | Фильтр по статусу: `ACTIVE` или `ARCHIVED`. Если не передан — возвращаются все курсы |
| `page` | Integer | нет | Номер страницы (с 0). По умолчанию: `0` |
| `size` | Integer | нет | Размер страницы. По умолчанию: `20` |

### 2.3 Выходные данные — успех HTTP 200

Стандартный Spring Data объект пагинации `Page<CourseResponse>` с полями:

| Поле | Описание |
|------|---------|
| `content` | Массив объектов `CourseResponse` |
| `totalElements` | Общее количество курсов (с учётом фильтра) |
| `totalPages` | Общее количество страниц |
| `size` | Размер текущей страницы |
| `number` | Номер текущей страницы |

### 2.4 Ошибочные ответы

| Ситуация | HTTP | Описание |
|---------|------|---------|
| Нет токена или токен недействителен | 401 | — |

---

## 3. Архитектура

### 3.1 Изменения в существующих компонентах

| Компонент | Путь | Что добавить |
|-----------|------|-------------|
| `CourseRepository` | `repository/CourseRepository.java` | Метод `findAllByStatus(CourseStatus status, Pageable pageable)` |
| `CourseService` | `service/CourseService.java` | Метод `getAll(CourseStatus status, Pageable pageable)` |
| `CourseServiceImpl` | `service/impl/CourseServiceImpl.java` | Реализация `getAll` с ветвлением по наличию фильтра |
| `CourseController` | `controller/CourseController.java` | Метод `getAll` с `@RequestParam(required = false)` |

### 3.2 Существующие компоненты — использовать без изменений

| Компонент | Зачем нужен |
|-----------|-------------|
| `CourseResponse` | DTO элемента списка |
| `CourseMapper` | Маппинг `Course` → `CourseResponse` |
| `CourseStatus` | Enum для параметра фильтрации |

### 3.3 Поток данных

```
GET /api/v1/courses?status=ACTIVE&page=0&size=20
           │
           ▼
  CourseController.getAll(status, pageable)
           │
           ▼
  CourseServiceImpl.getAll(status, pageable)
           │
           ├── status == null → courseRepository.findAll(pageable)
           │
           └── status != null → courseRepository.findAllByStatus(status, pageable)
           │
           ▼ Page<Course>
           │
           CourseMapper через Page.map() → Page<CourseResponse>
           │
           ▼
  HTTP 200 OK  Page<CourseResponse>
```

---

## 4. Алгоритм выполнения

### 4.1 Добавить метод в `CourseRepository`

**Файл:** `src/main/java/com/covenantcode/crm/repository/CourseRepository.java`

Spring Data JPA умеет генерировать реализацию методов репозитория автоматически, основываясь только на их имени. Этот механизм называется производными запросами (derived queries). Если объявить метод с именем `findAllByStatus`, Spring Data поймёт, что нужно выполнить запрос `WHERE status = ?`, и создаст реализацию самостоятельно — тебе не нужно писать ни SQL, ни JPQL.

Метод должен принимать два параметра: значение статуса для фильтрации и объект `Pageable` для управления пагинацией. Возвращаемый тип — `Page<Course>`, что даёт клиенту информацию о полном количестве записей и страниц.

### 4.2 Реализовать логику ветвления в `CourseServiceImpl`

**Файл:** `src/main/java/com/covenantcode/crm/service/impl/CourseServiceImpl.java`

Метод `getAll` должен обрабатывать два случая. Если параметр `status` равен `null` — пользователь не указал фильтр, нужно вернуть все курсы: вызови `courseRepository.findAll(pageable)`. Если `status` передан — вызови `courseRepository.findAllByStatus(status, pageable)`. В обоих случаях результатом будет `Page<Course>`.

Обрати внимание: метод `findAll(Pageable)` унаследован от `JpaRepository` и не требует отдельного объявления в репозитории.

Пометь метод аннотацией `@Transactional(readOnly = true)` — это оптимизация для операций чтения: Hibernate не будет отслеживать изменения в сущностях и создаст более лёгкий контекст транзакции.

### 4.3 Маппинг `Page<Course>` в `Page<CourseResponse>`

После получения `Page<Course>` из репозитория нужно преобразовать каждый элемент в `CourseResponse`. Spring Data предоставляет для этого идиоматичный способ — метод `map()` прямо на объекте `Page`. Он принимает функцию преобразования и применяет её к каждому элементу, сохраняя при этом метаданные пагинации (`totalElements`, `totalPages` и т.д.). Используй ссылку на метод маппера как аргумент `map()`.

### 4.4 Добавить метод в `CourseController`

**Файл:** `src/main/java/com/covenantcode/crm/controller/CourseController.java`

Добавь метод для обработки `GET /api/v1/courses`. Параметр `status` является необязательным — используй `@RequestParam` с атрибутом `required = false`. Параметры пагинации (`page`, `size`) Spring MVC автоматически собирает в объект `Pageable` — достаточно объявить его параметром метода с аннотацией `@PageableDefault` для задания значений по умолчанию.

Ограничений по ролям нет — все аутентифицированные пользователи видят список курсов. Охранное выражение `@PreAuthorize` не требуется: достаточно того, что эндпоинт защищён базовой политикой `authenticated()` из `SecurityConfig`.

---

## 5. Примеры запросов и ответов

### 5.1 Получить все курсы (без фильтра)

**Request:**
```http
GET /api/v1/courses?page=0&size=20
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 1,
      "title": "Java для начинающих",
      "description": "Полный курс по Java.",
      "durationInWeeks": 16,
      "price": 45000.00,
      "status": "ACTIVE",
      "createdAt": "2026-05-19T10:00:00",
      "updatedAt": "2026-05-19T10:00:00"
    },
    {
      "id": 2,
      "title": "Вводный курс по английскому",
      "description": null,
      "durationInWeeks": 8,
      "price": 0.00,
      "status": "ARCHIVED",
      "createdAt": "2026-04-01T09:00:00",
      "updatedAt": "2026-05-01T12:00:00"
    }
  ],
  "totalElements": 2,
  "totalPages": 1,
  "size": 20,
  "number": 0
}
```

### 5.2 Получить только активные курсы

**Request:**
```http
GET /api/v1/courses?status=ACTIVE
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 1,
      "title": "Java для начинающих",
      "description": "Полный курс по Java.",
      "durationInWeeks": 16,
      "price": 45000.00,
      "status": "ACTIVE",
      "createdAt": "2026-05-19T10:00:00",
      "updatedAt": "2026-05-19T10:00:00"
    }
  ],
  "totalElements": 1,
  "totalPages": 1,
  "size": 20,
  "number": 0
}
```

### 5.3 Получить архивные курсы — пустой список

**Request:**
```http
GET /api/v1/courses?status=ARCHIVED
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):**
```json
{
  "content": [],
  "totalElements": 0,
  "totalPages": 0,
  "size": 20,
  "number": 0
}
```

> Пустой список — это не ошибка. HTTP 200 с пустым `content` — корректный ответ, когда курсов с таким статусом не существует.

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`CourseServiceImplTest`)

> Чистые unit-тесты с Mockito.

**Тест 1: запрос без фильтра — возвращаются все курсы**
- Подготовить `Page<Course>` с двумя курсами разных статусов
- `courseRepository.findAll(any(Pageable.class))` → возвращает подготовленную страницу
- Проверить: результат содержит 2 элемента
- Проверить: `findAllByStatus(...)` не вызывался — `verify(courseRepository, never()).findAllByStatus(...)`

**Тест 2: фильтр по статусу ACTIVE**
- `courseRepository.findAllByStatus(eq(ACTIVE), any(Pageable.class))` → страница с одним курсом
- Проверить: `findAll(...)` не вызывался
- Проверить: в ответе один элемент со `status = "ACTIVE"`

**Тест 3: фильтр по статусу ARCHIVED — пустой результат**
- `courseRepository.findAllByStatus(eq(ARCHIVED), any(Pageable.class))` → пустая страница
- Проверить: `response.getTotalElements() = 0`

### 6.2 Интеграционные тесты (`CourseControllerIntegrationTest`)

> Наследовать от `BaseIntegrationTest`. Использовать `MockMvc`.

**Тест 1: получить все курсы — 200 с пагинацией**
- Создать в БД несколько курсов через репозиторий напрямую
- Отправить GET без параметра `status`
- Проверить: HTTP 200
- Проверить: `$.totalElements` соответствует количеству созданных курсов
- Проверить: `$.content` — массив с элементами

**Тест 2: фильтр `status=ACTIVE` — только активные курсы**
- Создать курс со статусом `ACTIVE` и курс со статусом `ARCHIVED`
- Отправить GET с `?status=ACTIVE`
- Проверить: HTTP 200
- Проверить: `$.totalElements = 1`, все элементы `$.content[*].status = "ACTIVE"`

**Тест 3: фильтр `status=ARCHIVED` — только архивные курсы**
- Аналогично тесту 2, но с `?status=ARCHIVED`

**Тест 4: запрос без токена — 401**
- Отправить GET без заголовка `Authorization`
- Проверить: HTTP 401

---

## 7. Критерии успеха

- ✅ Метод `findAllByStatus(CourseStatus, Pageable)` добавлен в `CourseRepository`
- ✅ Метод `getAll(CourseStatus, Pageable)` реализован в `CourseServiceImpl` с ветвлением
- ✅ `@Transactional(readOnly = true)` установлен на метод чтения
- ✅ Маппинг `Page<Course>` → `Page<CourseResponse>` использует `Page.map()`
- ✅ Запрос без фильтра возвращает все курсы
- ✅ Запрос с `status=ACTIVE` возвращает только активные курсы
- ✅ Запрос без токена возвращает HTTP 401
- ✅ Unit-тесты: 3 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0012`, прошёл код-ревью

---