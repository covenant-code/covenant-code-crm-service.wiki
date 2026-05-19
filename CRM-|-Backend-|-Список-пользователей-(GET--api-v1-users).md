# Техническое задание: CRM | Backend | Список пользователей (GET /api/v1/users)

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

Реализовать защищённый эндпоинт для получения постраничного списка всех пользователей системы. Доступ только для роли `ADMIN`.

**Контекст:** это первый эндпоинт в новом модуле `users`. Здесь ты впервые создаёшь полный вертикальный срез: DTO → Mapper → Service → Controller — для нового ресурса, а не добавляешь метод в уже существующий сервис. Этот же набор компонентов будет переиспользован в CCCRM-0009 и CCCRM-0010.

**Важно:** перед началом убедись, что задача **CCCRM-0007** выполнена и JWT-аутентификация работает — все последующие задачи требуют передачи токена в заголовке `Authorization: Bearer <token>`.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/users` |
| Content-Type | — (запрос без тела) |
| Аутентификация | **Bearer JWT** — обязательна |
| Авторизация | Только роль `ADMIN` |

### 2.2 Параметры запроса

| Параметр | Тип | По умолчанию | Описание |
|---------|-----|-------------|---------|
| `page` | int | `0` | Номер страницы (начиная с 0) |
| `size` | int | `20` | Количество элементов на странице |

### 2.3 Выходные данные — успех HTTP 200

**`Page<UserResponse>`** — стандартная обёртка Spring Data для постраничных результатов:

| Поле верхнего уровня | Тип | Описание |
|---------------------|-----|---------|
| `content` | `UserResponse[]` | Массив пользователей текущей страницы |
| `totalElements` | long | Общее количество пользователей в БД |
| `totalPages` | int | Общее количество страниц |
| `number` | int | Текущий номер страницы |
| `size` | int | Размер страницы |

**`UserResponse`:**

| Поле | Тип | Описание |
|------|-----|---------|
| `id` | Long | Идентификатор пользователя |
| `firstName` | String | Имя |
| `lastName` | String | Фамилия |
| `email` | String | Email |
| `phone` | String | Телефон (может быть null) |
| `role` | String | Название роли: `"ADMIN"`, `"MANAGER"`, `"TEACHER"`, `"STUDENT"` |
| `enabled` | boolean | Активен ли аккаунт |
| `createdAt` | String | Дата создания в ISO 8601 |

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Токен отсутствует или невалиден | 401 | `unauthorized` | — |
| Роль пользователя не `ADMIN` | 403 | `forbidden` | — |

> HTTP 403 возвращается Spring Security автоматически при нарушении `@PreAuthorize`. Добавлять обработчик в `GlobalExceptionHandler` не нужно.

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `UserResponse` | `dto/user/UserResponse.java` | DTO ответа с данными пользователя |
| `UserMapper` | `mapper/UserMapper.java` | MapStruct: `User` → `UserResponse` |
| `UserService` | `service/UserService.java` | Интерфейс сервиса пользователей |
| `UserServiceImpl` | `service/impl/UserServiceImpl.java` | Реализация сервиса |
| `UserController` | `controller/UserController.java` | REST-контроллер `/api/v1/users` |

### 3.2 Существующие компоненты — изменить

В этой задаче ни один существующий файл не изменяется. Все создаваемые компоненты — новые.

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `UserRepository` | `repository/UserRepository.java` | `findAll(Pageable)` из `JpaRepository` |
| `User` | `entity/User.java` | Источник данных для маппинга |

### 3.4 Поток данных

```
GET /api/v1/users?page=0&size=20
           │
           ▼
  JwtAuthenticationFilter.doFilterInternal()
      проверяет токен → помещает Authentication в SecurityContext
           │
           ▼
  Spring Security: проверяет @PreAuthorize("hasRole('ADMIN')")
      не ADMIN → HTTP 403 (автоматически, без кода)
           │
           ▼
  UserController.getAll(Pageable pageable)
           │
           ▼
  UserServiceImpl.getAll(pageable)
      userRepository.findAll(pageable)  → Page<User>
      page.map(userMapper::toResponse)  → Page<UserResponse>
      return Page<UserResponse>
           │
           ▼
  HTTP 200 OK  {Page<UserResponse>}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать `UserResponse`

**Файл:** `src/main/java/com/covenantcode/crm/dto/user/UserResponse.java`

Создай новый пакет `dto/user` и помести туда DTO. Этот класс предназначен только для отдачи данных (output-only), поэтому набор Lombok-аннотаций будет отличаться от DTO запроса. Посмотри, какие аннотации используются в `AuthResponse` и `TestItemResponse` — ориентируйся на эти примеры. Нужны ли здесь `@Builder`, `@Setter`? Подумай, кто создаёт этот объект — твой код или Jackson.

Поле `role` объявляется как `String`, несмотря на то что в сущности `User` это объект типа `Role`. Маппинг из `Role` в `String` выполнит `UserMapper`.

### 4.2 Создать `UserMapper`

**Файл:** `src/main/java/com/covenantcode/crm/mapper/UserMapper.java`

MapStruct автоматически генерирует реализацию маппера по интерфейсу. Изучи, как устроен `TestItemMapper` — там та же структура: интерфейс с аннотацией `@Mapper`. В проекте настроен `defaultComponentModel = "spring"` в `pom.xml`, поэтому аннотацию `@Mapper` можно написать без параметров, и маппер автоматически станет Spring-бином.

Большинство полей маппируются автоматически по совпадению имён. Единственное сложное поле — `role`: в `User` это объект `Role` (а внутри него — enum `RoleName`), а в `UserResponse` — строка. MapStruct не умеет делать такой маппинг самостоятельно.

Есть два способа решить это: через аннотацию `@Mapping` с параметром `expression`, позволяющим написать произвольное Java-выражение, либо через метод-по-умолчанию (`default` method) в интерфейсе маппера. Изучи оба подхода в документации MapStruct и выбери тот, который кажется тебе более читаемым. Что нужно извлечь из `role`, чтобы получить строку `"ADMIN"`?

### 4.3 Создать `UserService` и `UserServiceImpl`

**Файлы:** `src/main/java/com/covenantcode/crm/service/UserService.java` и `service/impl/UserServiceImpl.java`

Объяви интерфейс с одним методом `getAll`, принимающим `Pageable` и возвращающим `Page<UserResponse>`. Посмотри, как объявлен `AuthService` — структура аналогична.

В реализации аннотируй класс `@Transactional(readOnly = true)`. Эта аннотация на уровне класса означает, что все методы сервиса по умолчанию выполняются в транзакции только для чтения. Зачем это важно? `readOnly = true` сообщает Hibernate, что в данной транзакции не будет изменений — это позволяет ему пропустить механизм dirty checking (проверку изменений сущностей перед коммитом), что ускоряет работу.

В реализации метода: получи `Page<User>` через `userRepository.findAll(pageable)`. Затем преобразуй каждый элемент страницы в `UserResponse`. Метод `page.map(...)` — это именно то, что тебе нужно. Как он работает? Что он принимает в качестве аргумента? Как передать ссылку на метод маппера?

### 4.4 Создать `UserController`

**Файл:** `src/main/java/com/covenantcode/crm/controller/UserController.java`

Объяви контроллер с `@RequestMapping("/api/v1/users")`. Добавь метод `getAll`, возвращающий `Page<UserResponse>`.

Параметр `Pageable` в методе контроллера — это особый механизм Spring MVC. При добавлении `Pageable` как параметра метода Spring автоматически конвертирует query-параметры запроса (`?page=0&size=20`) в объект `Pageable`. Тебе не нужно парсить эти параметры вручную.

Для ограничения доступа добавь аннотацию `@PreAuthorize("hasRole('ADMIN')")` на метод. Почему используется `hasRole('ADMIN')`, а не `hasAuthority('ADMIN')`? Открой метод `getAuthorities()` в классе `User` и посмотри, с каким префиксом возвращается роль. Метод `hasRole` в Spring Security автоматически добавляет префикс `ROLE_` при сравнении — это соглашение, которое нужно понимать, чтобы не совершать типичную ошибку.

Убедись, что `@EnableMethodSecurity` уже есть в `SecurityConfig` — без него аннотации `@PreAuthorize` игнорируются.

Добавь Swagger-документацию через `@Operation` и `@ApiResponses` с кодами 200, 401, 403. Посмотри на `TestItemController` как на образец оформления.

---

## 5. Примеры запросов и ответов

### 5.1 Успешный запрос (ADMIN)

**Request:**
```http
GET /api/v1/users?page=0&size=3
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 1,
      "firstName": "Admin",
      "lastName": "System",
      "email": "admin@covenantcode.ru",
      "phone": null,
      "role": "ADMIN",
      "enabled": true,
      "createdAt": "2025-01-15T10:00:00Z"
    },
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
  "totalElements": 2,
  "totalPages": 1,
  "number": 0,
  "size": 3
}
```

### 5.2 Запрос без токена

**Request:**
```http
GET /api/v1/users
```

**Response (401 Unauthorized):**
```json
{
  "type": "unauthorized",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Full authentication is required to access this resource"
}
```

### 5.3 Запрос от MANAGER (нет доступа)

**Request:**
```http
GET /api/v1/users
Authorization: Bearer <токен менеджера>
```

**Response (403 Forbidden):**
```json
{
  "status": 403,
  "error": "Forbidden"
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`UserServiceImplTest`)

> Чистые unit-тесты с Mockito.

**Тест 1: успешное получение списка**
- `userRepository.findAll(any(Pageable.class))` → страница с двумя пользователями
- Проверить: `result.getTotalElements() = 2`
- Проверить: каждый элемент `content` содержит корректно смапленный `role` в виде строки

**Тест 2: пустой список**
- `userRepository.findAll(any(Pageable.class))` → пустая страница
- Проверить: `result.getContent()` — пустой список
- Проверить: `result.getTotalElements() = 0`

### 6.2 Интеграционные тесты (`UserControllerIntegrationTest`)

> Наследовать от `BaseIntegrationTest`. Использовать `MockMvc`.

**Тест 1: ADMIN получает список**
- Зарегистрировать пользователя, получить его токен
- Изменить роль в БД на ADMIN (или создать ADMIN напрямую)
- `GET /api/v1/users?page=0&size=5` с токеном ADMIN
- Проверить: HTTP 200
- Проверить: `$.content` — массив
- Проверить: `$.totalElements >= 1`

**Тест 2: MANAGER не получает список**
- Зарегистрировать пользователя (роль MANAGER по умолчанию)
- `GET /api/v1/users` с токеном MANAGER
- Проверить: HTTP 403

**Тест 3: запрос без токена**
- `GET /api/v1/users` без заголовка Authorization
- Проверить: HTTP 401

---

## 7. Критерии успеха

- ✅ Созданы: `UserResponse`, `UserMapper`, `UserService`, `UserServiceImpl`, `UserController`
- ✅ `UserMapper` корректно маппирует поле `role` из объекта `Role` в строку
- ✅ `UserServiceImpl` аннотирован `@Transactional(readOnly = true)`
- ✅ Доступ к эндпоинту ограничен `@PreAuthorize("hasRole('ADMIN')")`
- ✅ Пагинация работает: параметры `page` и `size` влияют на результат
- ✅ ADMIN получает HTTP 200 со списком пользователей
- ✅ MANAGER получает HTTP 403
- ✅ Запрос без токена → HTTP 401
- ✅ Swagger UI отображает эндпоинт с кодами 200, 401, 403
- ✅ Unit-тесты: 2 сценария, все зелёные
- ✅ Интеграционные тесты: 3 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0008`, прошёл код-ревью

---