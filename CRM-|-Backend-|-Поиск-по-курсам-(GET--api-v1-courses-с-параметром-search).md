# Техническое задание: CRM | Backend | Поиск по курсам (GET /api/v1/courses с параметром search)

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

Добавить текстовый поиск в эндпоинт `GET /api/v1/courses`. Сейчас доступна только фильтрация по статусу (`?status=ACTIVE`). После выполнения задачи пользователь сможет дополнительно передать параметр `search` — и получить только те курсы, в названии или описании которых встречается искомая строка.

**Контекст:** задача расширяет CCCRM-0012. `CourseController`, `CourseService`, `CourseServiceImpl`, `CourseRepository` должны существовать. Фильтрация по `status` **не ломается** — оба параметра (`status` и `search`) могут применяться одновременно.

**Подход:** JPA `Specification` — стандартный паттерн проекта для динамических фильтров. `CourseRepository` должен расширить `JpaSpecificationExecutor<Course>`.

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
| `search` | String | нет | Поиск по `title` и `description`. Нечувствителен к регистру. Если не передан — фильтрация по тексту не применяется |
| `status` | CourseStatus | нет | Фильтр по статусу: `ACTIVE` или `ARCHIVED`. Если не передан — все статусы |
| `page` | int | нет | По умолчанию: `0` |
| `size` | int | нет | По умолчанию: `20` |

> Оба параметра (`search` и `status`) являются необязательными и могут использоваться вместе: `?search=java&status=ACTIVE`.

### 2.3 Выходные данные — успех HTTP 200

`Page<CourseResponse>` — без изменений по сравнению с CCCRM-0012.

### 2.4 Ошибочные ответы

| Ситуация | HTTP |
|---------|------|
| Нет токена или токен недействителен | 401 |

---

## 3. Архитектура

### 3.1 Изменения в существующих компонентах

| Компонент | Что изменить |
|-----------|-------------|
| `CourseRepository` | Добавить `extends JpaSpecificationExecutor<Course>`. Метод `findAllByStatus` можно оставить или убрать — после перехода на Specification он больше не нужен |
| `CourseService` | Изменить сигнатуру `getAll`: добавить параметр `String search` |
| `CourseServiceImpl` | Реализовать сборку `Specification` с учётом обоих фильтров: `search` и `status` |
| `CourseController` | Добавить `@RequestParam(required = false) String search` |

### 3.2 Поток данных

```
GET /api/v1/courses?search=java&status=ACTIVE&page=0&size=20
           │
           ▼
  CourseController.getAll(search="java", status=ACTIVE, pageable)
           │
           ▼
  CourseServiceImpl.getAll("java", ACTIVE, pageable)
           │
           Specification<Course> spec = Specification.where(null)
               если search != null → .and(titleOrDescContains(search))
               если status != null → .and(statusEquals(status))
           │
           courseRepository.findAll(spec, pageable) → Page<Course>
           │
           Page.map(courseMapper::toResponse) → Page<CourseResponse>
           │
           ▼
  HTTP 200 OK
```

---

## 4. Алгоритм выполнения

### 4.1 Расширить `CourseRepository`

**Файл:** `src/main/java/com/covenantcode/crm/repository/CourseRepository.java`

Добавь `JpaSpecificationExecutor<Course>`. После этого метод `findAllByStatus` перестаёт использоваться — его можно убрать или оставить (оба варианта корректны; убрать — чище).

### 4.2 Переписать логику в `CourseServiceImpl`

**Файл:** `src/main/java/com/covenantcode/crm/service/impl/CourseServiceImpl.java`

Замени метод `getAll` с ветвлением `if (status == null)` на единую точку входа через `Specification`. Начни с `Specification.where(null)` (пустая спецификация, не добавляет условий). Затем, если `search` задан, присоедини предикат через `.and(...)`: поиск по `lower(title) LIKE lower('%search%') OR lower(description) LIKE lower('%search%')`. Если `status` задан, присоедини через `.and(...)`: `status = :status`.

Итоговый вызов: `courseRepository.findAll(spec, pageable)` — работает для всех комбинаций параметров.

Приватные вспомогательные методы:
```
private Specification<Course> titleOrDescContains(String search)
private Specification<Course> statusEquals(CourseStatus status)
```

### 4.3 Обновить интерфейс `CourseService`

Измени сигнатуру `getAll` — добавь параметр `String search`.

### 4.4 Обновить `CourseController`

Добавь `@RequestParam(required = false) String search` и передай его в сервис.

---

## 5. Примеры запросов и ответов

### 5.1 Поиск по названию

```http
GET /api/v1/courses?search=java
Authorization: Bearer eyJhbGci...
```

```json
{
  "content": [
    {
      "id": 1,
      "title": "Java для начинающих",
      "description": "Полный курс по Java.",
      "status": "ACTIVE",
      ...
    }
  ],
  "totalElements": 1,
  "totalPages": 1,
  "number": 0,
  "size": 20
}
```

### 5.2 Совмещение search и status

```http
GET /api/v1/courses?search=english&status=ARCHIVED
```

Возвращает только архивные курсы, в названии или описании которых есть "english".

### 5.3 Пустой результат

```http
GET /api/v1/courses?search=zzznobody
```

```json
{ "content": [], "totalElements": 0, "totalPages": 0, "number": 0, "size": 20 }
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`CourseServiceImplTest`)

**Тест 1: search=null, status=null — findAll(Specification.where(null), Pageable)**
- Проверить: возвращаются все курсы без фильтрации

**Тест 2: search="java", status=null — поиск только по тексту**
- Проверить: `findAll(spec, pageable)` вызван
- Проверить: результат содержит только курс с "java" в названии

**Тест 3: search=null, status=ACTIVE — только фильтр по статусу**
- Поведение без регрессий относительно CCCRM-0012

**Тест 4: search="java", status=ACTIVE — оба фильтра**
- Проверить: спецификация применяет оба условия

### 6.2 Интеграционные тесты (`CourseControllerIntegrationTest`)

**Тест 1: поиск по title — находит**
- Создать курсы `"Java Backend"` (ACTIVE) и `"English Speaking"` (ACTIVE)
- GET `/api/v1/courses?search=java`
- Проверить: HTTP 200, `$.totalElements = 1`, `$.content[0].title` содержит "Java"

**Тест 2: совмещение search + status**
- GET `/api/v1/courses?search=java&status=ARCHIVED`
- Проверить: HTTP 200, `$.totalElements = 0` (курс Java активный)

**Тест 3: без параметров — все курсы (нет регрессии)**
- GET `/api/v1/courses`
- Проверить: HTTP 200, `$.totalElements = 2`

**Тест 4: без токена — 401**
- GET `/api/v1/courses?search=java` без Authorization
- Проверить: HTTP 401

---

## 7. Критерии успеха

- ✅ `CourseRepository` расширяет `JpaSpecificationExecutor<Course>`
- ✅ `search` и `status` работают независимо и в совмещении
- ✅ Поиск нечувствителен к регистру
- ✅ Без параметров поведение не изменилось (нет регрессии CCCRM-0012)
- ✅ Unit-тесты: 4 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0046`, прошёл код-ревью