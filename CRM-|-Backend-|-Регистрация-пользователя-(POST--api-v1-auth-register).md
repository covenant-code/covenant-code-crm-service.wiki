# Техническое задание: CRM | Backend | Регистрация пользователя (POST /api/v1/auth/register)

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

Реализовать публичный эндпоинт для регистрации нового сотрудника CRM-системы. При успешной регистрации сразу возвращается JWT-токен — чтобы пользователю не нужно было делать отдельный запрос на вход.

**Контекст:** это первый эндпоинт, который работает с базой данных через JPA. Перед началом убедись, что задача **CCCRM-0005 (JPA-сущности)** выполнена — классы `User` и `Role` должны существовать в коде.

**Роль по умолчанию: `MANAGER`.**  
Студенты не регистрируются здесь — они создаются только через конвертацию лида (CCCRM-0023). Роли `ADMIN` и `TEACHER` назначает администратор отдельно.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/auth/register` |
| Content-Type | `application/json` |
| Аутентификация | **не требуется** (публичный эндпоинт) |

### 2.2 Входные данные — `RegisterRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `firstName` | String | да | `@NotBlank`, max 100 | Имя |
| `lastName` | String | да | `@NotBlank`, max 100 | Фамилия |
| `email` | String | да | `@NotBlank`, `@Email` | Email — станет логином в системе |
| `password` | String | да | `@NotBlank`, `@Size(min=8)` | Пароль в открытом виде (хэшируется в сервисе) |
| `phone` | String | нет | `@Size(max=20)` | Телефон |

### 2.3 Выходные данные — успех HTTP 201

**`AuthResponse`:**

| Поле | Тип | Описание |
|------|-----|---------|
| `token` | String | JWT access-токен для дальнейших запросов |
| `userId` | Long | ID созданного пользователя |
| `email` | String | Email пользователя |
| `firstName` | String | Имя |
| `lastName` | String | Фамилия |
| `role` | String | Назначенная роль: `"MANAGER"` |

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Email уже занят | 409 | `conflict` | `"Пользователь с email {email} уже существует"` |
| Ошибки валидации | 400 | `validation-error` | Список полей с нарушениями |

> Формат ошибок уже реализован в `GlobalExceptionHandler`. Твоя задача — выбросить нужное исключение в сервисе, всё остальное сделает обработчик.

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `RegisterRequest` | `dto/auth/RegisterRequest.java` | DTO запроса |
| `AuthResponse` | `dto/auth/AuthResponse.java` | DTO ответа |
| `ConflictException` | `exception/ConflictException.java` | Исключение для 409 |
| `AuthService` | `service/AuthService.java` | Интерфейс |
| `AuthServiceImpl` | `service/impl/AuthServiceImpl.java` | Реализация бизнес-логики |
| `UserRepository` | `repository/UserRepository.java` | Доступ к таблице `users` |
| `RoleRepository` | `repository/RoleRepository.java` | Доступ к таблице `roles` |
| `AuthController` | `controller/AuthController.java` | REST-контроллер |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что изменить |
|-----------|------|-------------|
| `UserDetailsServiceImpl` | `security/UserDetailsServiceImpl.java` | Убрать заглушку — подключить `UserRepository` |
| `GlobalExceptionHandler` | `exception/GlobalExceptionHandler.java` | Добавить обработчик `ConflictException` → HTTP 409 |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `JwtService` | `security/JwtService.java` | Генерация JWT-токена |
| `PasswordEncoder` | bean из `SecurityConfig` | BCrypt-хэширование пароля |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Если роль MANAGER не найдена в БД |

### 3.4 Поток данных

```
POST /api/v1/auth/register  {RegisterRequest}
           │
           ▼
  AuthController.register(@Valid @RequestBody request)
           │
           ▼
  AuthServiceImpl.register(request)
           │
           ├── userRepository.existsByEmail(email)
           │       └── true → throw new ConflictException(...)
           │
           ├── roleRepository.findByName(RoleName.MANAGER)
           │       └── пусто → throw new ResourceNotFoundException(...)
           │
           ├── User user = User.builder()
           │       .password(passwordEncoder.encode(request.password))
           │       ...build()
           │
           ├── userRepository.save(user)
           │
           ├── jwtService.generateToken(savedUser)
           │
           └── return AuthResponse(token, userId, email, ...)
           │
           ▼
  HTTP 201 Created  {AuthResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать `UserRepository`

**Файл:** `src/main/java/com/covenantcode/crm/repository/UserRepository.java`

Создай интерфейс, который наследует `JpaRepository<User, Long>`. Это даст тебе стандартные операции (`save`, `findById`, `delete` и др.) без единой строки реализации.

Дополнительно объяви два метода: один для поиска пользователя по email (возвращает `Optional<User>`), второй — для проверки, существует ли пользователь с таким email (возвращает `boolean`). Изучи, как Spring Data JPA генерирует реализацию методов по их именам — это ключевой механизм, который тебе потребуется во всех последующих задачах.

### 4.2 Создать `RoleRepository`

**Файл:** `src/main/java/com/covenantcode/crm/repository/RoleRepository.java`

По аналогии с `UserRepository`. Нужен один метод — поиск роли по её имени (по enum `RoleName`). Возвращает `Optional<Role>`.

### 4.3 Исправить `UserDetailsServiceImpl`

**Файл:** `src/main/java/com/covenantcode/crm/security/UserDetailsServiceImpl.java`

Открой этот файл — там сейчас заглушка, которая выбрасывает исключение. Твоя задача — подключить `UserRepository` и реализовать метод `loadUserByUsername` так, чтобы он искал пользователя в БД по email. Если пользователь не найден — бросить `UsernameNotFoundException` (это стандартное исключение Spring Security, не наше кастомное).

Разберись, почему этот шаг нельзя пропустить: именно этот метод вызывает `JwtAuthenticationFilter` при каждом входящем запросе с токеном. Пока заглушка на месте — JWT-аутентификация не работает ни для одного эндпоинта.

### 4.4 Создать `ConflictException`

**Файл:** `src/main/java/com/covenantcode/crm/exception/ConflictException.java`

Создай новое исключение в пакете `exception`. Посмотри, как устроен уже существующий `ResourceNotFoundException` — сделай по такому же принципу. Исключение должно принимать сообщение в конструкторе.

### 4.5 Зарегистрировать `ConflictException` в `GlobalExceptionHandler`

**Файл:** `src/main/java/com/covenantcode/crm/exception/GlobalExceptionHandler.java`

Открой существующий обработчик и изучи, как там устроены уже реализованные методы — они используют `ProblemDetail` (RFC 7807). Добавь аналогичный метод для `ConflictException`: он должен возвращать HTTP-статус 409 и тип `"conflict"`.

### 4.6 Создать `RegisterRequest`

**Файл:** `src/main/java/com/covenantcode/crm/dto/auth/RegisterRequest.java`

Создай DTO с полями из раздела 2.2. Каждое поле должно быть покрыто соответствующей аннотацией валидации (`@NotBlank`, `@Email`, `@Size` и т.д.) с русскоязычным сообщением об ошибке. Обрати внимание: `@NotBlank` и `@NotNull` — это не одно и то же, разберись с разницей.

Используй Lombok для генерации геттеров и сеттеров — посмотри, какие аннотации для этого применяются в остальных DTO проекта.

### 4.7 Создать `AuthResponse`

**Файл:** `src/main/java/com/covenantcode/crm/dto/auth/AuthResponse.java`

Создай DTO ответа с полями из раздела 2.3. Здесь понадобится паттерн Builder — это позволит создавать объект удобно в сервисе: `AuthResponse.builder().token(...).userId(...).build()`. Посмотри, какие Lombok-аннотации включают поддержку Builder.

### 4.8 Создать интерфейс `AuthService`

**Файл:** `src/main/java/com/covenantcode/crm/service/AuthService.java`

Объяви интерфейс с одним методом: `register`, принимает `RegisterRequest`, возвращает `AuthResponse`. Посмотри на другие сервисы в проекте — здесь тот же принцип разделения интерфейса и реализации.

### 4.9 Реализовать `AuthServiceImpl`

**Файл:** `src/main/java/com/covenantcode/crm/service/impl/AuthServiceImpl.java`

Это основная часть задачи. Реализуй метод `register`, следуя потоку из раздела 3.4:

1. **Проверь уникальность email.** Используй метод репозитория из шага 4.1. Если email занят — брось `ConflictException` с понятным сообщением.

2. **Загрузи роль MANAGER из БД.** Не хардкоди `role_id = 1` — всегда ищи по имени через `RoleRepository`. Если роль не найдена — брось `ResourceNotFoundException`. Подумай: почему роль может не существовать в БД и как это предотвратить?

3. **Создай сущность `User`.** Заполни все поля из запроса. Пароль — **никогда не сохраняется в открытом виде**: используй `PasswordEncoder.encode(...)`. Это Spring Security бин, получи его через инъекцию зависимости.

4. **Сохрани пользователя** через `UserRepository.save(...)`. Обрати внимание: метод возвращает сохранённый объект с заполненным `id` — используй именно его для формирования ответа.

5. **Сгенерируй JWT-токен** через существующий `JwtService`. Он уже есть в проекте — изучи его публичные методы и выбери подходящий.

6. **Собери и верни `AuthResponse`** со всеми полями из раздела 2.3.

Метод должен быть помечен `@Transactional` — подумай, почему это важно именно здесь.

### 4.10 Создать `AuthController`

**Файл:** `src/main/java/com/covenantcode/crm/controller/AuthController.java`

Создай REST-контроллер с маппингом `/api/v1/auth`. Добавь метод для `POST /register`, который принимает `@RequestBody` с `@Valid` (без `@Valid` валидация из шага 4.6 не сработает!) и делегирует всю работу сервису.

Метод должен возвращать HTTP 201 — найди аннотацию, которая это задаёт.

Добавь Swagger-документацию через `@Operation` и `@ApiResponses` — опиши все три возможных ответа (201, 400, 409). Посмотри, как это сделано в `TestItemController` в проекте.

Убедись, что `/api/v1/auth/**` уже находится в списке `PUBLIC_ENDPOINTS` в `SecurityConfig` — если нет, добавь.

---

## 5. Примеры запросов и ответов

### 5.1 Успешная регистрация

**Request:**
```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "firstName": "Иван",
  "lastName": "Петров",
  "email": "ivan.petrov@company.ru",
  "password": "securePass123",
  "phone": "+79161234567"
}
```

**Response (201 Created):**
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

### 5.2 Email уже занят

**Request:**
```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "firstName": "Другой",
  "lastName": "Человек",
  "email": "ivan.petrov@company.ru",
  "password": "anotherPass456"
}
```

**Response (409 Conflict):**
```json
{
  "type": "conflict",
  "title": "Conflict",
  "status": 409,
  "detail": "Пользователь с email ivan.petrov@company.ru уже существует"
}
```

### 5.3 Ошибки валидации

**Request:**
```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "firstName": "",
  "email": "not-an-email",
  "password": "short"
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
    { "field": "firstName", "message": "Имя обязательно" },
    { "field": "lastName",  "message": "Фамилия обязательна" },
    { "field": "email",     "message": "Некорректный формат email" },
    { "field": "password",  "message": "Пароль должен содержать минимум 8 символов" }
  ]
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`AuthServiceImplTest`)

> Наследовать от ничего — это чистые unit-тесты с Mockito, без поднятия контекста Spring.

**Тест 1: успешная регистрация**
- `userRepository.existsByEmail(email)` → `false`
- `roleRepository.findByName(MANAGER)` → роль с именем `MANAGER`
- `userRepository.save(any())` → возвращает user с `id = 1`
- `jwtService.generateToken(any())` → `"mock.token"`
- Проверить: `response.getToken() = "mock.token"`
- Проверить: `response.getRole() = "MANAGER"`
- Проверить: `passwordEncoder.encode(...)` был вызван с паролем из запроса

**Тест 2: email уже существует**
- `userRepository.existsByEmail(email)` → `true`
- Проверить: выбрасывается `ConflictException`
- Проверить: `userRepository.save(...)` **не вызывался** — `verify(userRepository, never()).save(any())`

**Тест 3: роль MANAGER отсутствует в БД**
- `userRepository.existsByEmail(email)` → `false`
- `roleRepository.findByName(MANAGER)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`

### 6.2 Интеграционные тесты (`AuthControllerIntegrationTest`)

> Наследовать от `BaseIntegrationTest`. Использовать `MockMvc` для HTTP-запросов.

**Тест 1: успешная регистрация**
- Отправить POST с валидным телом
- Проверить: HTTP 201
- Проверить: `$.token` не пустой
- Проверить: `$.role = "MANAGER"`
- Проверить: запись в таблице `users` появилась
- Проверить: поле `password` в БД не равно исходному паролю (это хэш)

**Тест 2: повторная регистрация с тем же email**
- Создать пользователя в БД напрямую через `userRepository.save(...)`
- Отправить POST с тем же email
- Проверить: HTTP 409
- Проверить: `$.status = 409`, `$.type = "conflict"`

**Тест 3: невалидные данные**
- Отправить POST с пустым `firstName` и невалидным `email`
- Проверить: HTTP 400
- Проверить: `$.errors` — массив, содержащий поля `firstName` и `email`

---

## 7. Критерии успеха

- ✅ Созданы: `UserRepository`, `RoleRepository`, `RegisterRequest`, `AuthResponse`, `ConflictException`, `AuthService`, `AuthServiceImpl`, `AuthController`
- ✅ `UserDetailsServiceImpl` исправлен — загружает пользователя из БД, заглушка убрана
- ✅ `ConflictException` зарегистрирован в `GlobalExceptionHandler` (HTTP 409)
- ✅ Пароль в БД всегда BCrypt-хэш, никогда не открытый текст
- ✅ Успешный ответ — HTTP 201
- ✅ Повторный email — HTTP 409 с понятным сообщением
- ✅ Невалидные поля — HTTP 400 с перечислением нарушений
- ✅ Роль нового пользователя всегда `MANAGER`
- ✅ Swagger UI отображает эндпоинт с кодами ответов 201, 400, 409
- ✅ Unit-тесты: 3 сценария, все зелёные
- ✅ Интеграционные тесты: 3 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0006`, прошёл код-ревью

---