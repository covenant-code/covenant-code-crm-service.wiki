# Техническое задание: CRM | Backend | Аутентификация (POST /api/v1/auth/login)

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

Реализовать публичный эндпоинт для входа в систему. Пользователь передаёт email и пароль, при успешной проверке получает JWT-токен для дальнейших запросов.

**Контекст:** задача строится поверх CCCRM-0006. К этому моменту уже существуют `AuthService`, `AuthController`, `AuthResponse`, `UserRepository`, `JwtService`. Твоя задача — добавить метод `login` в уже созданные компоненты, а не создавать всё с нуля.

**Принципиально важное требование безопасности:** при неверном email или пароле сервер **всегда возвращает одно и то же сообщение об ошибке**, не раскрывая, что именно оказалось неверным — email или пароль. Это требование обязательно к реализации и проверяется отдельным тестом.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/auth/login` |
| Content-Type | `application/json` |
| Аутентификация | **не требуется** (публичный эндпоинт) |

### 2.2 Входные данные — `LoginRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `email` | String | да | `@NotBlank`, `@Email` | Email пользователя |
| `password` | String | да | `@NotBlank` | Пароль в открытом виде |

### 2.3 Выходные данные — успех HTTP 200

**`AuthResponse`** (тот же DTO, что создан в CCCRM-0006):

| Поле | Тип | Описание |
|------|-----|---------|
| `token` | String | JWT access-токен |
| `userId` | Long | ID пользователя |
| `email` | String | Email пользователя |
| `firstName` | String | Имя |
| `lastName` | String | Фамилия |
| `role` | String | Роль: `"ADMIN"`, `"MANAGER"`, `"TEACHER"`, `"STUDENT"` |

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Неверный email или пароль | 401 | `unauthorized` | `"Неверный email или пароль"` |
| Ошибки валидации полей | 400 | `validation-error` | Список полей с нарушениями |

> Одинаковое сообщение для «не найден email» и «неверный пароль» — это не баг, а осознанное требование безопасности. Подробнее в разделе 4.6.

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `LoginRequest` | `dto/auth/LoginRequest.java` | DTO входящего запроса |
| `UnauthorizedException` | `exception/UnauthorizedException.java` | Исключение для HTTP 401 |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что изменить |
|-----------|------|-------------|
| `AuthService` | `service/AuthService.java` | Добавить метод `login(LoginRequest)` → `AuthResponse` |
| `AuthServiceImpl` | `service/impl/AuthServiceImpl.java` | Реализовать метод `login` |
| `GlobalExceptionHandler` | `exception/GlobalExceptionHandler.java` | Добавить обработчик `UnauthorizedException` → HTTP 401 |
| `AuthController` | `controller/AuthController.java` | Добавить `@PostMapping("/login")` |
| `UserDetailsServiceImpl` | `security/UserDetailsServiceImpl.java` | Добавить `@Transactional(readOnly = true)` на метод `loadUserByUsername` |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `AuthResponse` | `dto/auth/AuthResponse.java` | DTO ответа, уже создан в CCCRM-0006 |
| `JwtService` | `security/JwtService.java` | Генерация JWT-токена |
| `UserRepository` | `repository/UserRepository.java` | Загрузка сущности пользователя после аутентификации |
| `AuthenticationManager` | bean из `SecurityConfig` | Проверка связки email + пароль через Spring Security |

### 3.4 Поток данных

```
POST /api/v1/auth/login  {LoginRequest}
           │
           ▼
  AuthController.login(@Valid @RequestBody request)
           │
           ▼
  AuthServiceImpl.login(request)
           │
           ├── authenticationManager.authenticate(
           │       new UsernamePasswordAuthenticationToken(email, password))
           │           │
           │           ├── успех → Authentication объект
           │           └── AuthenticationException → throw UnauthorizedException("Неверный email или пароль")
           │
           ├── userRepository.findByEmail(email)
           │       └── загружаем полную сущность User для построения ответа
           │
           ├── jwtService.generateToken(user)
           │
           └── return AuthResponse(token, userId, email, ...)
           │
           ▼
  HTTP 200 OK  {AuthResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать `UnauthorizedException`

**Файл:** `src/main/java/com/covenantcode/crm/exception/UnauthorizedException.java`

Открой существующий `ConflictException.java` — твоё новое исключение строится по той же структуре. Принимает сообщение в конструкторе, расширяет `RuntimeException`.

После создания класса открой `GlobalExceptionHandler.java` и изучи, как там уже реализованы обработчики для `ResourceNotFoundException` и `ConflictException`. Добавь аналогичный метод для `UnauthorizedException`: он должен возвращать `ProblemDetail` с HTTP-статусом 401 и полем `type` равным `"unauthorized"`.

### 4.2 Создать `LoginRequest`

**Файл:** `src/main/java/com/covenantcode/crm/dto/auth/LoginRequest.java`

Посмотри на `RegisterRequest` из CCCRM-0006 как на образец структуры. `LoginRequest` проще — всего два поля с аннотациями валидации. Используй те же Lombok-аннотации, что и в других DTO проекта.

Подумай: зачем здесь нужны `@NotBlank` и `@Email`, если проверка всё равно произойдёт через `AuthenticationManager`? Что произойдёт, если пропустить валидацию?

### 4.3 Добавить `login()` в `AuthService` и `AuthServiceImpl`

**Файлы:** `src/main/java/com/covenantcode/crm/service/AuthService.java` и `service/impl/AuthServiceImpl.java`

В интерфейс `AuthService` добавь объявление нового метода рядом с существующим `register`. В `AuthServiceImpl` реализуй его, следуя потоку из раздела 3.4.

Метод не помечается `@Transactional` для записи, но подумай: нужен ли здесь `@Transactional(readOnly = true)` для операции чтения пользователя из БД?

### 4.4 Использование `AuthenticationManager`

**Файл:** `src/main/java/com/covenantcode/crm/config/SecurityConfig.java`

Открой `SecurityConfig.java` и проверь, объявлен ли там `AuthenticationManager` как `@Bean`. Если нет — это нужно добавить туда (внутри класса конфигурации, не в сервисе).

`AuthenticationManager` — это центральный механизм Spring Security для проверки учётных данных. Когда ты вызываешь его метод `authenticate(...)`, он автоматически загружает пользователя через `UserDetailsServiceImpl` (который ты исправил в CCCRM-0006), извлекает хэш пароля и сравнивает его с переданным паролем через `PasswordEncoder`. Ты не делаешь это вручную — Spring Security берёт всё на себя.

Передаётся `UsernamePasswordAuthenticationToken` с двумя аргументами: email (username) и пароль в открытом виде. Зачем именно такая обёртка — и почему нельзя передать просто строки?

### 4.5 Зачем перехватывать `AuthenticationException`, а не его подклассы

Когда аутентификация проваливается, Spring Security может выбросить разные конкретные исключения: `BadCredentialsException` (неверный пароль), `UsernameNotFoundException` (пользователь не найден), `DisabledException` (аккаунт отключён) и другие. Все они — подклассы `AuthenticationException`.

Перехватывай именно `AuthenticationException` (родительский класс), а не отдельные подклассы. Это позволяет обработать все виды отказа одним блоком и вернуть единственное сообщение — которое не раскрывает причину отказа.

### 4.6 Почему нельзя разделять сообщения об ошибке

Это требование называется защитой от **user enumeration attack** (перечисление пользователей). Представь: если при несуществующем email ты возвращаешь `"Пользователь не найден"`, а при неверном пароле — `"Неверный пароль"`, злоумышленник может методично перебирать email-адреса и по ответу сервера выяснять, какие из них зарегистрированы в системе. Список реальных email-ов — уже ценная информация для фишинговых атак.

Единственное правильное поведение: одинаковое сообщение `"Неверный email или пароль"` в обоих случаях.

### 4.7 Загрузка сущности `User` после успешной аутентификации

После того как `AuthenticationManager` вернул успешный результат, тебе понадобится полная сущность `User` для заполнения `AuthResponse`. Объект `Authentication`, возвращённый `AuthenticationManager`, может содержать `UserDetails` в качестве principal — но он может не содержать всех кастомных полей, нужных для ответа.

Надёжный подход: после успешной аутентификации загрузить пользователя из `UserRepository` по email. Поскольку аутентификация уже прошла успешно, `Optional` будет присутствовать — но обработай случай с `Optional.empty()` через `ResourceNotFoundException` для дополнительной надёжности.

После реализации логики добавь `@PostMapping("/login")` в `AuthController`, делегируй в сервис, оберни с `@Valid`. Добавь Swagger-аннотации `@Operation` и `@ApiResponses` с кодами 200, 400, 401.

### 4.8 Исправить `UserDetailsServiceImpl` — добавить `@Transactional`

**Файл:** `src/main/java/com/covenantcode/crm/security/UserDetailsServiceImpl.java`

Открой `UserDetailsServiceImpl` и добавь `@Transactional(readOnly = true)` на метод `loadUserByUsername`.

Почему это необходимо: поле `role` в сущности `User` объявлено с `fetch = FetchType.LAZY`. Это значит, что Hibernate не загружает связанный объект `Role` сразу вместе с `User` — он создаёт прокси-заглушку и откладывает запрос к БД до первого обращения к полю.

Метод `loadUserByUsername` вызывается из `JwtAuthenticationFilter` при каждом входящем запросе с JWT-токеном. Без `@Transactional` Hibernate-сессия закрывается сразу после возврата из `userRepository.findByEmail()`. Когда Spring Security затем вызывает `user.getAuthorities()` — а там внутри обращение к `role.getName()` — сессия уже закрыта, прокси не может выполнить запрос и выбрасывает `LazyInitializationException`.

`@Transactional(readOnly = true)` держит сессию открытой на всё время выполнения метода, поэтому обращение к `role` внутри `getAuthorities()` происходит в рамках живой сессии и выполняется корректно.

Подумай: почему `readOnly = true`, а не просто `@Transactional`? Что происходит с производительностью Hibernate при `readOnly = true`?

---

## 5. Примеры запросов и ответов

### 5.1 Успешный вход

**Request:**
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "ivan.petrov@company.ru",
  "password": "securePass123"
}
```

**Response (200 OK):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJpdmFuLnBldHJvdkBjb21wYW55LnJ1IiwiaWF0IjoxNzAwMDAwMDAwLCJleHAiOjE3MDAwODY0MDB9.XYZ",
  "userId": 2,
  "email": "ivan.petrov@company.ru",
  "firstName": "Иван",
  "lastName": "Петров",
  "role": "MANAGER"
}
```

### 5.2 Неверный пароль

**Request:**
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "ivan.petrov@company.ru",
  "password": "wrongPassword"
}
```

**Response (401 Unauthorized):**
```json
{
  "type": "unauthorized",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Неверный email или пароль"
}
```

### 5.3 Несуществующий email

**Request:**
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "nonexistent@company.ru",
  "password": "anyPassword"
}
```

**Response (401 Unauthorized):**
```json
{
  "type": "unauthorized",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Неверный email или пароль"
}
```

> Ответы 5.2 и 5.3 **идентичны** — это намеренное требование безопасности.

### 5.4 Пустой email

**Request:**
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "",
  "password": "securePass123"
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
    { "field": "email", "message": "Email обязателен" }
  ]
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`AuthServiceImplTest`)

> Добавить в существующий тест-класс из CCCRM-0006. Чистые unit-тесты с Mockito, без поднятия контекста Spring.

**Тест 1: успешный вход**
- `authenticationManager.authenticate(any())` → успех (не выбрасывает исключение)
- `userRepository.findByEmail(email)` → возвращает пользователя
- `jwtService.generateToken(any())` → `"mock.token"`
- Проверить: `response.getToken() = "mock.token"`
- Проверить: `response.getEmail()` совпадает с email из запроса

**Тест 2: неверный пароль**
- `authenticationManager.authenticate(any())` → выбрасывает `BadCredentialsException`
- Проверить: выбрасывается `UnauthorizedException`
- Проверить: сообщение исключения равно `"Неверный email или пароль"`
- Проверить: `userRepository.findByEmail(...)` **не вызывался** — `verify(userRepository, never()).findByEmail(any())`

**Тест 3: несуществующий email**
- `authenticationManager.authenticate(any())` → выбрасывает `UsernameNotFoundException`
- Проверить: выбрасывается `UnauthorizedException`
- Проверить: сообщение **то же самое**: `"Неверный email или пароль"` (не отличается от теста 2)

### 6.2 Интеграционные тесты (`AuthControllerIntegrationTest`)

> Добавить в существующий класс из CCCRM-0006. Наследовать от `BaseIntegrationTest`.

**Тест 1: успешный вход**
- Предварительно создать пользователя через `POST /api/v1/auth/register`
- Отправить `POST /api/v1/auth/login` с теми же учётными данными
- Проверить: HTTP 200
- Проверить: `$.token` не пустой
- Проверить: `$.role` присутствует и не пустой

**Тест 2: неверный пароль**
- Создать пользователя заранее
- Отправить login с правильным email и неверным паролем
- Проверить: HTTP 401
- Проверить: `$.detail = "Неверный email или пароль"`

**Тест 3: несуществующий email**
- Отправить login с email, которого нет в БД
- Проверить: HTTP 401
- Проверить: `$.detail = "Неверный email или пароль"` — **то же самое сообщение**, что в тесте 2

**Тест 4: пустой email**
- Отправить login с пустым email
- Проверить: HTTP 400
- Проверить: `$.type = "validation-error"`

---

## 7. Критерии успеха

- ✅ `UserDetailsServiceImpl.loadUserByUsername()` помечен `@Transactional(readOnly = true)` — роль пользователя загружается в рамках активной Hibernate-сессии
- ✅ Создан `LoginRequest` с валидацией `@NotBlank` + `@Email`
- ✅ Создан `UnauthorizedException`, зарегистрирован в `GlobalExceptionHandler` (HTTP 401, type `"unauthorized"`)
- ✅ Метод `login()` добавлен в интерфейс `AuthService` и реализован в `AuthServiceImpl`
- ✅ Успешный вход возвращает HTTP 200 с JWT-токеном в поле `token`
- ✅ Неверный пароль → HTTP 401, сообщение `"Неверный email или пароль"`
- ✅ Несуществующий email → HTTP 401, **то же самое** сообщение
- ✅ Ошибки валидации → HTTP 400
- ✅ Swagger UI отображает эндпоинт `/api/v1/auth/login` с кодами 200, 400, 401
- ✅ Unit-тесты: 3 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0007`, прошёл код-ревью

---