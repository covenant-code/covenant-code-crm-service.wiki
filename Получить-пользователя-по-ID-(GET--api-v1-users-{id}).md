# Техническое задание: CRM | Backend | Получить пользователя по ID (GET /api/v1/users/{id})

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

Реализовать эндпоинт для получения данных одного пользователя по его ID с гибкой логикой авторизации: администратор может просматривать любой профиль, а обычный пользователь — только свой собственный.

**Контекст:** задача опирается на инфраструктуру, созданную в CCCRM-0008 (`UserResponse`, `UserMapper`, `UserService`, `UserController`). Новый метод добавляется в уже существующие компоненты. Никаких новых файлов создавать не требуется.

**Главная учебная цель:** освоить паттерн авторизации "я или администратор" — распространённое требование в любом REST API, где у пользователей есть профили.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/users/{id}` |
| Content-Type | — (запрос без тела) |
| Аутентификация | **Bearer JWT** — обязательна |
| Авторизация | ADMIN — любой ID; другие роли — только свой ID |

### 2.2 Параметры пути

| Параметр | Тип | Описание |
|---------|-----|---------|
| `id` | Long | ID запрашиваемого пользователя |

### 2.3 Выходные данные — успех HTTP 200

**`UserResponse`** (тот же DTO, что создан в CCCRM-0008):

| Поле | Тип | Описание |
|------|-----|---------|
| `id` | Long | Идентификатор |
| `firstName` | String | Имя |
| `lastName` | String | Фамилия |
| `email` | String | Email |
| `phone` | String | Телефон |
| `role` | String | Роль |
| `enabled` | boolean | Активен ли аккаунт |
| `createdAt` | String | Дата создания |

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Токен отсутствует или невалиден | 401 | `unauthorized` | — |
| Не-ADMIN запрашивает чужой профиль | 403 | `forbidden` | `"Доступ запрещён"` |
| Пользователь с таким ID не найден | 404 | `resource-not-found` | — |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `ForbiddenException` | `exception/ForbiddenException.java` | Исключение для HTTP 403 |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что изменить |
|-----------|------|-------------|
| `UserService` | `service/UserService.java` | Добавить метод `getUserById(Long id, Long currentUserId)` → `UserResponse` |
| `UserServiceImpl` | `service/impl/UserServiceImpl.java` | Реализовать метод |
| `UserController` | `controller/UserController.java` | Добавить `@GetMapping("/{id}")` |
| `GlobalExceptionHandler` | `exception/GlobalExceptionHandler.java` | Добавить обработчик `ForbiddenException` → HTTP 403 |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `UserResponse` | `dto/user/UserResponse.java` | DTO ответа |
| `UserMapper` | `mapper/UserMapper.java` | Маппинг `User` → `UserResponse` |
| `UserRepository` | `repository/UserRepository.java` | `findById(id)` из `JpaRepository` |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Если пользователь не найден |

### 3.4 Поток данных

```
GET /api/v1/users/{id}
           │
           ▼
  JwtAuthenticationFilter  →  SecurityContext содержит аутентифицированного User
           │
           ▼
  UserController.getUserById(@PathVariable Long id, Principal principal)
      currentUserId = extractId(principal)
           │
           ▼
  UserServiceImpl.getUserById(id, currentUserId)
           │
           ├── userRepository.findById(id)
           │       └── не найден → throw ResourceNotFoundException
           │
           ├── проверка авторизации:
           │       currentUser.role == ADMIN → разрешить
           │       currentUser.id == id     → разрешить (свой профиль)
           │       иначе                    → throw ForbiddenException
           │
           └── return userMapper.toResponse(user)
           │
           ▼
  HTTP 200 OK  {UserResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Добавить `getUserById` в `UserService` и `UserServiceImpl`

**Файлы:** `src/main/java/com/covenantcode/crm/service/UserService.java` и `service/impl/UserServiceImpl.java`

В интерфейс добавь объявление нового метода рядом с уже существующим `getAll`. В реализации поместь логику поиска и проверки прав по схеме из раздела 3.4. Аннотация `@Transactional(readOnly = true)` уже стоит на уровне класса — новый метод унаследует её.

Для проверки роли текущего пользователя понадобится получить его сущность из репозитория по `currentUserId`. После загрузки проверь, является ли текущий пользователь ADMIN или запрашивает собственный профиль. В противном случае — бросай `ForbiddenException`.

Подумай: в каком порядке должны идти проверки? Что важнее выполнить сначала — найти запрашиваемого пользователя или проверить права доступа? Какой вариант вернёт корректный HTTP-статус в граничных случаях (например, ADMIN запрашивает несуществующего пользователя, не-ADMIN запрашивает несуществующего пользователя)?

### 4.2 Получить ID текущего пользователя в контроллере

**Файл:** `src/main/java/com/covenantcode/crm/controller/UserController.java`

В методе контроллера нужно узнать, кто именно делает запрос. Spring MVC автоматически внедряет объект `Principal` или `Authentication` как параметр метода, если ты его объявишь — не нужно обращаться к `SecurityContextHolder` вручную.

`Authentication` — более информативный тип, чем `Principal`. Посмотри, какой тип хранится в `authentication.getPrincipal()` после прохождения через `JwtAuthenticationFilter`. Что туда помещает фильтр? Как из этого объекта извлечь `id` пользователя?

Подсказка: `JwtAuthenticationFilter` помещает объект `UserDetails` (а именно — саму сущность `User`) в `SecurityContext`. Значит, `principal` можно безопасно привести к типу `User` и вызвать `getId()`.

### 4.3 Создать `ForbiddenException` и зарегистрировать в `GlobalExceptionHandler`

**Файл:** `src/main/java/com/covenantcode/crm/exception/ForbiddenException.java`

Создай по образцу `ConflictException` и `UnauthorizedException`. Открой `GlobalExceptionHandler.java` и добавь обработчик: HTTP 403, type `"forbidden"`. Сравни: когда Spring Security сам возвращает 403 (через `@PreAuthorize`) — это одна ситуация. Когда ты сам выбрасываешь `ForbiddenException` в сервисе — это другая. Почему оба пути нужны и не противоречат ли они друг другу?

### 4.4 Почему `@Transactional(readOnly = true)` важен для чтения

Аннотация на уровне класса `UserServiceImpl` означает, что все методы по умолчанию транзакционны в режиме только для чтения. Это не просто подсказка — это оптимизация. Hibernate при `readOnly = true` не отслеживает изменения загруженных сущностей (dirty checking), что экономит память и время. Кроме того, некоторые СУБД и пулы соединений умеют маршрутизировать read-only транзакции на реплику, разгружая master.

Добавь метод в контроллер, оберни с `@GetMapping("/{id}")`, добавь Swagger-аннотации с кодами 200, 401, 403, 404.

---

## 5. Примеры запросов и ответов

### 5.1 ADMIN запрашивает любой профиль

**Request:**
```http
GET /api/v1/users/2
Authorization: Bearer <токен ADMIN>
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

### 5.2 Пользователь запрашивает свой профиль

**Request:**
```http
GET /api/v1/users/2
Authorization: Bearer <токен пользователя с id=2>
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

### 5.3 MANAGER запрашивает чужой профиль

**Request:**
```http
GET /api/v1/users/3
Authorization: Bearer <токен MANAGER с id=2>
```

**Response (403 Forbidden):**
```json
{
  "type": "forbidden",
  "title": "Forbidden",
  "status": 403,
  "detail": "Доступ запрещён"
}
```

### 5.4 Несуществующий ID (ADMIN)

**Request:**
```http
GET /api/v1/users/9999
Authorization: Bearer <токен ADMIN>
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

> Добавить в существующий тест-класс из CCCRM-0008.

**Тест 1: ADMIN получает любой профиль**
- Подготовить двух пользователей: `adminUser` (роль ADMIN) и `targetUser` (роль MANAGER)
- `userRepository.findById(targetUser.getId())` → `targetUser`
- `userRepository.findById(adminUser.getId())` → `adminUser`
- Проверить: `getUserById(targetUser.getId(), adminUser.getId())` возвращает ответ без исключений

**Тест 2: пользователь получает свой профиль**
- Подготовить `managerUser` (роль MANAGER, id = 5)
- `userRepository.findById(5L)` → `managerUser` (вызывается дважды: для запрашиваемого и для текущего)
- Проверить: `getUserById(5L, 5L)` — успех, нет исключений

**Тест 3: MANAGER запрашивает чужой профиль**
- Подготовить `managerUser` (id = 5) и `otherUser` (id = 7)
- Проверить: `getUserById(7L, 5L)` выбрасывает `ForbiddenException`

**Тест 4: пользователь не найден**
- `userRepository.findById(999L)` → `Optional.empty()`
- Проверить: `getUserById(999L, anyId)` выбрасывает `ResourceNotFoundException`

### 6.2 Интеграционные тесты (`UserControllerIntegrationTest`)

> Добавить в существующий класс из CCCRM-0008.

**Тест 1: ADMIN получает профиль другого пользователя — HTTP 200**

**Тест 2: пользователь получает свой профиль — HTTP 200**

**Тест 3: MANAGER запрашивает чужой профиль — HTTP 403**
- Проверить: `$.type = "forbidden"`

**Тест 4: несуществующий ID (ADMIN) — HTTP 404**
- Проверить: `$.type = "resource-not-found"`

---

## 7. Критерии успеха

- ✅ Создан `ForbiddenException`, зарегистрирован в `GlobalExceptionHandler` (HTTP 403, type `"forbidden"`)
- ✅ Метод `getUserById` добавлен в `UserService` и реализован в `UserServiceImpl`
- ✅ ADMIN получает любой профиль — HTTP 200
- ✅ Пользователь получает свой профиль — HTTP 200
- ✅ Не-ADMIN запрашивает чужой профиль — HTTP 403
- ✅ Несуществующий ID — HTTP 404
- ✅ Swagger UI отображает эндпоинт с кодами 200, 401, 403, 404
- ✅ Unit-тесты: 4 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0009`, прошёл код-ревью

---