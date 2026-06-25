# Техническое задание: CRM | Backend | Поиск по пользователям (GET /api/v1/users с параметром search)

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

Добавить поддержку текстового поиска в эндпоинт `GET /api/v1/users`. Сейчас эндпоинт возвращает постраничный список всех пользователей без какой-либо фильтрации. После выполнения задачи менеджер или администратор сможет искать пользователя по имени, фамилии или email через единый параметр `search`.

**Контекст:** задача является расширением CCCRM-0008. Перед началом убедись, что CCCRM-0008 реализована: `UserController`, `UserService`, `UserServiceImpl`, `UserMapper`, `UserResponse` должны существовать. В этой задаче все они изменяются — добавляется новый параметр поиска.

**Подход:** динамическая фильтрация реализуется через JPA `Specification` — это стандартный паттерн проекта (см. CLAUDE.md). `UserRepository` должен расширить `JpaSpecificationExecutor<User>`.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/users` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Только роль `ADMIN` |

### 2.2 Query-параметры

| Параметр | Тип | Обязательное | Описание |
|----------|-----|-------------|---------|
| `search` | String | нет | Полнотекстовый поиск по `firstName`, `lastName`, `email`. Нечувствителен к регистру. Если не передан — возвращаются все пользователи |
| `page` | int | нет | Номер страницы (с 0). По умолчанию: `0` |
| `size` | int | нет | Размер страницы. По умолчанию: `20` |

> Поиск работает как `ILIKE '%{search}%'` по каждому из трёх полей — возвращаются записи, у которых хотя бы одно поле содержит строку поиска.

### 2.3 Выходные данные — успех HTTP 200

`Page<UserResponse>` — не изменяется по сравнению с CCCRM-0008.

### 2.4 Ошибочные ответы

| Ситуация | HTTP |
|---------|------|
| Токен отсутствует или невалиден | 401 |
| Роль не `ADMIN` | 403 |

---

## 3. Архитектура

### 3.1 Изменения в существующих компонентах

| Компонент | Что изменить |
|-----------|-------------|
| `UserRepository` | Добавить `extends JpaSpecificationExecutor<User>` |
| `UserService` | Изменить сигнатуру метода `getAll`: добавить параметр `String search` |
| `UserServiceImpl` | Реализовать динамическую сборку `Specification` по наличию `search` |
| `UserController` | Добавить `@RequestParam(required = false) String search` в метод `getAll` |

### 3.2 Поток данных

```
GET /api/v1/users?search=иван&page=0&size=20
           │
           ▼
  UserController.getAll(search="иван", pageable)
           │
           ▼
  UserServiceImpl.getAll("иван", pageable)
           │
           ├── search == null → userRepository.findAll(pageable)
           │
           └── search != null →
                   Specification<User> spec =
                       where(firstNameContains(search))
                           .or(lastNameContains(search))
                           .or(emailContains(search))
                   userRepository.findAll(spec, pageable)
           │
           ▼ Page<User> → Page.map(userMapper::toResponse)
           │
           ▼
  HTTP 200 OK  Page<UserResponse>
```

---

## 4. Алгоритм выполнения

### 4.1 Расширить `UserRepository`

**Файл:** `src/main/java/com/covenantcode/crm/repository/UserRepository.java`

Добавь `JpaSpecificationExecutor<User>` к списку интерфейсов, которые расширяет `UserRepository`. После этого репозиторий получит метод `findAll(Specification<T>, Pageable)`, который принимает динамически составленный предикат.

### 4.2 Реализовать `Specification` в `UserServiceImpl`

**Файл:** `src/main/java/com/covenantcode/crm/service/impl/UserServiceImpl.java`

Измени метод `getAll`, добавив параметр `String search`. Если `search` равен `null` или пустой строке — передавай запрос без спецификации (как раньше). Если `search` задан — составь `Specification<User>` через статический фабричный метод `Specification.where(...)`.

Каждый предикат строится через `CriteriaBuilder.like(...)` с преобразованием обеих сторон в нижний регистр (`lower(root.get("firstName"))` и `lower(search.toLowerCase())`). Три предиката объединяются через `cb.or(...)`.

Спецификацию можно определить как приватный вспомогательный метод `private Specification<User> searchSpec(String search)` внутри класса — это сделает метод `getAll` читаемым.

### 4.3 Обновить `UserService` (интерфейс)

Измени сигнатуру метода `getAll` — добавь параметр `String search`.

### 4.4 Обновить `UserController`

Добавь `@RequestParam(required = false) String search` в метод `getAll` и передай его в сервис.

---

## 5. Примеры запросов и ответов

### 5.1 Поиск по имени

**Request:**
```http
GET /api/v1/users?search=иван
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 2,
      "firstName": "Иван",
      "lastName": "Петров",
      "email": "ivan.petrov@company.ru",
      "phone": "+79161234567",
      "role": "MANAGER",
      "enabled": true,
      "createdAt": "2025-01-16T09:30:00Z"
    }
  ],
  "totalElements": 1,
  "totalPages": 1,
  "number": 0,
  "size": 20
}
```

### 5.2 Поиск по email — ничего не найдено

**Request:**
```http
GET /api/v1/users?search=unknown@test.com
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):**
```json
{
  "content": [],
  "totalElements": 0,
  "totalPages": 0,
  "number": 0,
  "size": 20
}
```

### 5.3 Без параметра search — все пользователи (поведение не изменилось)

```http
GET /api/v1/users?page=0&size=20
```
Ответ — как в CCCRM-0008.

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`UserServiceImplTest`)

**Тест 1: search = null — вызывается `findAll(Pageable)` без спецификации**
- Проверить: `userRepository.findAll(any(Pageable.class))` вызван
- Проверить: `userRepository.findAll(any(Specification.class), any(Pageable.class))` не вызван

**Тест 2: search = "иван" — вызывается `findAll(Specification, Pageable)`**
- `userRepository.findAll(any(Specification.class), any(Pageable.class))` → страница с одним пользователем
- Проверить: `result.getTotalElements() = 1`

**Тест 3: search = "" (пустая строка) — обрабатывается как null**
- Поведение идентично тесту 1

### 6.2 Интеграционные тесты (`UserControllerIntegrationTest`)

**Тест 1: поиск по имени — находит совпадение**
- Создать пользователей `Иван Петров` и `Алина Смирнова` в БД
- GET `/api/v1/users?search=иван` с токеном ADMIN
- Проверить: HTTP 200, `$.totalElements = 1`, `$.content[0].firstName = "Иван"`

**Тест 2: поиск без результатов — пустой список**
- GET `/api/v1/users?search=zzznobody`
- Проверить: HTTP 200, `$.totalElements = 0`

**Тест 3: без параметра search — все пользователи**
- GET `/api/v1/users` без `search`
- Проверить: HTTP 200, `$.totalElements >= 2`

---

## 7. Критерии успеха

- ✅ `UserRepository` расширяет `JpaSpecificationExecutor<User>`
- ✅ Параметр `search` добавлен в `UserController.getAll` и передаётся в сервис
- ✅ При `search = null` поведение идентично CCCRM-0008 (без регрессии)
- ✅ Поиск нечувствителен к регистру: `"иван"` находит `"Иван"`
- ✅ Поиск работает по `firstName`, `lastName`, `email` через OR
- ✅ Unit-тесты: 3 сценария, все зелёные
- ✅ Интеграционные тесты: 3 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0045`, прошёл код-ревью
