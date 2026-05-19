# Техническое задание: CRM | Backend | Блокировка / разблокировка пользователя (PATCH /api/v1/users/{id}/enabled)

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

Реализовать эндпоинт для блокировки и разблокировки пользователей системы. Только ADMIN может изменять статус `enabled`. При блокировке аккаунта все последующие запросы с его токеном будут отклоняться — `UserDetailsService` проверяет поле `enabled` при каждой аутентификации.

**Контекст:** задача строится на компонентах из CCCRM-0008 и CCCRM-0009. Добавляется один новый метод в уже существующие `UserService`, `UserServiceImpl` и `UserController`. Кроме того, создаётся `BadRequestException`, которая понадобится не только здесь, но и во многих других задачах проекта.

**Защита от самоблокировки:** ADMIN не может заблокировать собственный аккаунт. Это предотвращает ситуацию, когда единственный администратор случайно лишает себя доступа к системе.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `PATCH` |
| URL | `/api/v1/users/{id}/enabled` |
| Content-Type | `application/json` |
| Аутентификация | **Bearer JWT** — обязательна |
| Авторизация | Только роль `ADMIN` |

### 2.2 Параметры пути

| Параметр | Тип | Описание |
|---------|-----|---------|
| `id` | Long | ID пользователя, которого нужно заблокировать или разблокировать |

### 2.3 Входные данные — `EnabledUpdateRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `enabled` | Boolean | да | `@NotNull` | `true` — разблокировать, `false` — заблокировать |

### 2.4 Выходные данные — успех HTTP 200

**`UserResponse`** (тот же DTO из CCCRM-0008) с обновлённым значением поля `enabled`.

### 2.5 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| ADMIN пытается заблокировать себя | 400 | `bad-request` | `"Нельзя заблокировать собственный аккаунт"` |
| Ошибки валидации (enabled = null) | 400 | `validation-error` | Список полей с нарушениями |
| Токен отсутствует или невалиден | 401 | `unauthorized` | — |
| Роль пользователя не `ADMIN` | 403 | — | — |
| Пользователь с таким ID не найден | 404 | `resource-not-found` | — |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `EnabledUpdateRequest` | `dto/user/EnabledUpdateRequest.java` | DTO входящего запроса |
| `BadRequestException` | `exception/BadRequestException.java` | Исключение для HTTP 400 |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что изменить |
|-----------|------|-------------|
| `UserService` | `service/UserService.java` | Добавить метод `updateEnabled(Long id, boolean enabled, Long currentUserId)` → `UserResponse` |
| `UserServiceImpl` | `service/impl/UserServiceImpl.java` | Реализовать метод |
| `UserController` | `controller/UserController.java` | Добавить `@PatchMapping("/{id}/enabled")` |
| `GlobalExceptionHandler` | `exception/GlobalExceptionHandler.java` | Добавить обработчик `BadRequestException` → HTTP 400 |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `UserResponse` | `dto/user/UserResponse.java` | DTO ответа |
| `UserMapper` | `mapper/UserMapper.java` | Маппинг обновлённого `User` → `UserResponse` |
| `UserRepository` | `repository/UserRepository.java` | Загрузка и сохранение пользователя |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Если пользователь не найден |

### 3.4 Поток данных

```
PATCH /api/v1/users/{id}/enabled  {EnabledUpdateRequest}
           │
           ▼
  Spring Security: проверяет @PreAuthorize("hasRole('ADMIN')")
      не ADMIN → HTTP 403
           │
           ▼
  UserController.updateEnabled(@PathVariable id, @Valid @RequestBody request, Principal)
      currentUserId = extractId(principal)
           │
           ▼
  UserServiceImpl.updateEnabled(id, request.getEnabled(), currentUserId)
           │
           ├── id == currentUserId → throw BadRequestException("Нельзя заблокировать собственный аккаунт")
           │
           ├── userRepository.findById(id)
           │       └── не найден → throw ResourceNotFoundException
           │
           ├── user.setEnabled(enabled)
           │
           ├── userRepository.save(user)
           │
           └── return userMapper.toResponse(savedUser)
           │
           ▼
  HTTP 200 OK  {UserResponse с обновлённым enabled}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать `EnabledUpdateRequest`

**Файл:** `src/main/java/com/covenantcode/crm/dto/user/EnabledUpdateRequest.java`

Создай DTO в уже существующем пакете `dto/user`. Один файл, одно поле `enabled`. Используй тип-обёртку `Boolean` (с заглавной буквы), а не примитив `boolean`.

Почему `@NotNull`, а не `@NotBlank`? Аннотация `@NotBlank` проверяет, что строка не пустая и не состоит из пробелов — она применима только к `String`. Для `Boolean`-поля нужна именно `@NotNull`, потому что без неё JSON `{"enabled": null}` пройдёт валидацию как будто поле передано. Подумай: что будет, если ты объявишь примитив `boolean` вместо `Boolean`? Сможет ли тогда прийти `null` в этом поле вообще?

### 4.2 Создать `BadRequestException` и зарегистрировать в `GlobalExceptionHandler`

**Файл:** `src/main/java/com/covenantcode/crm/exception/BadRequestException.java`

Открой `ConflictException.java` — `BadRequestException` строится по той же схеме. Принимает сообщение в конструкторе, расширяет `RuntimeException`.

После создания класса открой `GlobalExceptionHandler.java`. Обрати внимание: там уже есть обработчик для `MethodArgumentNotValidException`, который возвращает HTTP 400 с полем `errors`. Твой новый обработчик для `BadRequestException` — это другой случай: он возвращает HTTP 400 с простым текстовым `detail`, без массива `errors`. Оба ответа имеют статус 400, но разные поля — это нормально и соответствует RFC 7807. Добавь обработчик с HTTP-статусом 400 и полем `type` равным `"bad-request"`.

### 4.3 Реализовать `updateEnabled` в `UserService` и `UserServiceImpl`

**Файлы:** `src/main/java/com/covenantcode/crm/service/UserService.java` и `service/impl/UserServiceImpl.java`

Добавь метод в интерфейс. В реализации следуй порядку из раздела 3.4.

Первая проверка — самоблокировка. Сравни `id` запрашиваемого пользователя с `currentUserId`. Зачем делать это первым шагом, до обращения к БД? Что произойдёт, если ADMIN запросит блокировку несуществующего пользователя — нужна ли нам информация о том, существует ли он вообще, прежде чем вернуть 400?

Вторая проверка — существование пользователя. Используй `userRepository.findById(id)` — он возвращает `Optional<User>`. Если `Optional` пустой — выброси `ResourceNotFoundException`.

Третий шаг — изменение поля. Установи новое значение `enabled` через сеттер. Затем вызови `userRepository.save(user)`. Зачем явный `save()`, если сущность была загружена из репозитория? В JPA изменения в управляемой (managed) сущности автоматически синхронизируются с БД при коммите транзакции. Однако явный `save()` делает намерение кода очевидным и возвращает актуальную сущность, которая нужна для маппинга. Подумай: что потребуется для корректной работы `save()`? Нужна ли аннотация `@Transactional` на методе? Аннотация `@Transactional(readOnly = true)` стоит на уровне класса — как её переопределить только для этого метода, где происходит запись?

Метод должен помечаться `@Transactional` (без `readOnly = true`) — это переопределяет аннотацию класса для конкретного метода записи.

### 4.4 Добавить метод в `UserController`

**Файл:** `src/main/java/com/covenantcode/crm/controller/UserController.java`

Добавь метод с `@PatchMapping("/{id}/enabled")` и `@PreAuthorize("hasRole('ADMIN')")`. Параметры: `@PathVariable Long id`, `@Valid @RequestBody EnabledUpdateRequest request`, а также `Principal` или `Authentication` для извлечения `currentUserId` — точно так же, как ты делал это в CCCRM-0009.

Добавь Swagger-аннотации с кодами 200, 400, 401, 403, 404.

---

## 5. Примеры запросов и ответов

### 5.1 Успешная блокировка пользователя

**Request:**
```http
PATCH /api/v1/users/2/enabled
Authorization: Bearer <токен ADMIN>
Content-Type: application/json

{
  "enabled": false
}
```

**Response (200 OK):**
```json
{
  "id": 2,
  "firstName": "Иван",
  "lastName": "Петров",
  "email": "ivan.petrov@company.ru",
  "phone": "+79161234567",
  "role": "MANAGER",
  "enabled": false,
  "createdAt": "2025-01-16T09:30:00Z"
}
```

### 5.2 Разблокировка пользователя

**Request:**
```http
PATCH /api/v1/users/2/enabled
Authorization: Bearer <токен ADMIN>
Content-Type: application/json

{
  "enabled": true
}
```

**Response (200 OK):**
```json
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
```

### 5.3 ADMIN пытается заблокировать себя

**Request:**
```http
PATCH /api/v1/users/1/enabled
Authorization: Bearer <токен ADMIN с id=1>
Content-Type: application/json

{
  "enabled": false
}
```

**Response (400 Bad Request):**
```json
{
  "type": "bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Нельзя заблокировать собственный аккаунт"
}
```

### 5.4 Запрос от MANAGER

**Request:**
```http
PATCH /api/v1/users/2/enabled
Authorization: Bearer <токен MANAGER>
Content-Type: application/json

{
  "enabled": false
}
```

**Response (403 Forbidden):**
```json
{
  "status": 403,
  "error": "Forbidden"
}
```

### 5.5 Пользователь не найден

**Request:**
```http
PATCH /api/v1/users/9999/enabled
Authorization: Bearer <токен ADMIN>
Content-Type: application/json

{
  "enabled": false
}
```

**Response (404 Not Found):**
```json
{
  "type": "resource-not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "User not found with id: 9999"
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`UserServiceImplTest`)

> Добавить в существующий тест-класс.

**Тест 1: успешная блокировка**
- Подготовить `adminUser` (id = 1, ADMIN) и `targetUser` (id = 2, MANAGER, `enabled = true`)
- `userRepository.findById(2L)` → `targetUser`
- `userRepository.save(any())` → возвращает `targetUser` с `enabled = false`
- Проверить: `updateEnabled(2L, false, 1L)` — нет исключений
- Проверить: `userRepository.save(...)` был вызван один раз

**Тест 2: попытка самоблокировки**
- Подготовить `adminUser` (id = 1)
- Проверить: `updateEnabled(1L, false, 1L)` выбрасывает `BadRequestException`
- Проверить: `userRepository.findById(...)` **не вызывался** — самоблокировка отклоняется до обращения к БД

**Тест 3: пользователь не найден**
- `userRepository.findById(999L)` → `Optional.empty()`
- Проверить: `updateEnabled(999L, false, 1L)` выбрасывает `ResourceNotFoundException`

**Тест 4: разблокировка уже активного пользователя (идемпотентность)**
- `targetUser` с `enabled = true`
- `updateEnabled(2L, true, 1L)` — нет исключений, `save` вызывается
- Операция идемпотентна: повторный вызов с теми же параметрами не вызывает ошибок

### 6.2 Интеграционные тесты (`UserControllerIntegrationTest`)

> Добавить в существующий класс.

**Тест 1: ADMIN блокирует другого пользователя — HTTP 200, `enabled: false`**
- Проверить: `$.enabled = false`
- Проверить: после повторного login с токеном заблокированного пользователя — токен не работает (опционально, продвинутый тест)

**Тест 2: ADMIN разблокирует пользователя — HTTP 200, `enabled: true`**

**Тест 3: ADMIN пытается заблокировать себя — HTTP 400**
- Проверить: `$.type = "bad-request"`
- Проверить: `$.detail = "Нельзя заблокировать собственный аккаунт"`

**Тест 4: MANAGER пытается заблокировать — HTTP 403**

**Тест 5: несуществующий ID — HTTP 404**
- Проверить: `$.type = "resource-not-found"`

---

## 7. Критерии успеха

- ✅ Создан `EnabledUpdateRequest` с полем `Boolean enabled` и аннотацией `@NotNull`
- ✅ Создан `BadRequestException`, зарегистрирован в `GlobalExceptionHandler` (HTTP 400, type `"bad-request"`)
- ✅ Метод `updateEnabled` добавлен в `UserService` и реализован в `UserServiceImpl` с `@Transactional`
- ✅ ADMIN не может заблокировать себя — HTTP 400 с сообщением `"Нельзя заблокировать собственный аккаунт"`
- ✅ Успешная блокировка → HTTP 200, `enabled: false`
- ✅ Успешная разблокировка → HTTP 200, `enabled: true`
- ✅ Не-ADMIN → HTTP 403
- ✅ Несуществующий пользователь → HTTP 404
- ✅ `enabled: null` в теле запроса → HTTP 400 (validation-error)
- ✅ Swagger UI отображает эндпоинт с кодами 200, 400, 401, 403, 404
- ✅ Unit-тесты: 4 сценария, все зелёные
- ✅ Интеграционные тесты: 5 сценариев, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0010`, прошёл код-ревью

---