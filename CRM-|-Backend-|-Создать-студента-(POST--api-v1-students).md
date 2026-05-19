# Техническое задание: CRM | Backend | Создать студента (POST /api/v1/students)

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

Реализовать эндпоинт для создания нового студента в CRM-системе образовательного центра. Студент — это отдельная доменная сущность, которая может существовать без учётной записи (например, до того как студент получит доступ к системе) или быть привязана к существующему пользователю.

**Контекст:** задача является основополагающей для всей доменной области студентов. В рамках этой задачи создаётся инфраструктура (репозиторий, маппер, DTO ответа), которую будут переиспользовать все последующие задачи по студентам (CCCRM-0025 — CCCRM-0028). Перед началом убедись, что выполнены задачи по JPA-сущностям (CCCRM-0005) и что сущность `Student` уже существует в коде.

**Роль по умолчанию:** студент создаётся без привязки к аккаунту, если `userId` не указан. Если `userId` указан — студент привязывается к существующему пользователю.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/students` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT |
| Доступные роли | `ADMIN`, `MANAGER` |

### 2.2 Входные данные — `StudentCreateRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `firstName` | String | да | `@NotBlank`, max 100 | Имя студента |
| `lastName` | String | да | `@NotBlank`, max 100 | Фамилия студента |
| `phone` | String | нет | `@Size(max=20)` | Телефон |
| `email` | String | нет | `@Email`, `@Size(max=255)` | Email студента |
| `birthDate` | LocalDate | нет | — | Дата рождения (формат `YYYY-MM-DD`) |
| `userId` | Long | нет | — | ID существующего пользователя для привязки |

### 2.3 Выходные данные — успех HTTP 201

**`StudentResponse`:**

| Поле | Тип | Описание |
|------|-----|---------|
| `id` | Long | ID студента |
| `firstName` | String | Имя |
| `lastName` | String | Фамилия |
| `phone` | String | Телефон (может быть null) |
| `email` | String | Email (может быть null) |
| `birthDate` | LocalDate | Дата рождения (может быть null) |
| `userId` | Long | ID привязанного пользователя (может быть null) |
| `createdAt` | LocalDateTime | Дата и время создания |
| `updatedAt` | LocalDateTime | Дата и время последнего обновления |

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Ошибки валидации | 400 | `validation-error` | Список полей с нарушениями |
| Пользователь с `userId` не найден | 404 | `resource-not-found` | `"User с id {userId} не найден"` |
| `userId` уже привязан к другому студенту | 409 | `conflict` | `"Пользователь с id {userId} уже привязан к другому студенту"` |
| Нет авторизации | 401 | — | — |
| Нет прав доступа | 403 | — | — |

> Формат ошибок уже реализован в `GlobalExceptionHandler`. Твоя задача — выбросить нужное исключение в сервисе, всё остальное сделает обработчик.

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `StudentCreateRequest` | `dto/student/StudentCreateRequest.java` | DTO запроса на создание |
| `StudentResponse` | `dto/student/StudentResponse.java` | DTO ответа (переиспользуется во всех студенческих задачах) |
| `StudentMapper` | `mapper/StudentMapper.java` | MapStruct маппер `Student` ↔ `StudentResponse` |
| `StudentRepository` | `repository/StudentRepository.java` | Доступ к таблице `students` |
| `StudentService` | `service/StudentService.java` | Интерфейс сервиса |
| `StudentServiceImpl` | `service/impl/StudentServiceImpl.java` | Реализация бизнес-логики |
| `StudentController` | `controller/StudentController.java` | REST-контроллер |

### 3.2 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `Student` | `entity/Student.java` | JPA-сущность студента |
| `User` | `entity/User.java` | JPA-сущность пользователя (для привязки) |
| `UserRepository` | `repository/UserRepository.java` | Поиск пользователя по `userId` |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Если `userId` не найден |
| `ConflictException` | `exception/ConflictException.java` | Если `userId` уже занят |
| `GlobalExceptionHandler` | `exception/GlobalExceptionHandler.java` | Обработка всех ошибок |

### 3.3 Поток данных

```
POST /api/v1/students  {StudentCreateRequest}
           │
           ▼
  StudentController.create(@Valid @RequestBody request)
           │
           ▼
  StudentServiceImpl.create(request)
           │
           ├── если userId != null:
           │       ├── userRepository.findById(userId)
           │       │       └── пусто → throw ResourceNotFoundException("User", userId)
           │       └── studentRepository.existsByUserId(userId)
           │               └── true → throw ConflictException(...)
           │
           ├── Student student = new Student()
           │       .firstName(request.firstName)
           │       ...
           │       .user(user или null)
           │
           ├── studentRepository.save(student)
           │
           └── return studentMapper.toResponse(savedStudent)
           │
           ▼
  HTTP 201 Created  {StudentResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать `StudentRepository`

**Файл:** `src/main/java/com/covenantcode/crm/repository/StudentRepository.java`

Создай интерфейс, наследующий `JpaRepository<Student, Long>`. Помимо стандартных методов, объяви метод проверки существования студента по привязанному пользователю — он понадобится для проверки уникальности связи. Изучи соглашения Spring Data JPA по именованию методов: префикс `existsBy` в сочетании с именем поля сущности (в данном случае — вложенный объект `user`, а у него поле `id`) позволяет автоматически генерировать запрос. Подумай, как правильно назвать такой метод, чтобы Spring Data понял, что проверяется поле `user.id`.

### 4.2 Создать `StudentResponse`

**Файл:** `src/main/java/com/covenantcode/crm/dto/student/StudentResponse.java`

Создай DTO ответа с полями из раздела 2.3. Используй Lombok для автоматической генерации геттеров, сеттеров и конструктора — посмотри, какие аннотации применяются в других DTO проекта. Обрати внимание: `userId` — это не вложенный объект `User`, а просто `Long`, вытащенный из `student.getUser().getId()`. Маппер позаботится об этом в следующем шаге.

### 4.3 Создать `StudentMapper`

**Файл:** `src/main/java/com/covenantcode/crm/mapper/StudentMapper.java`

Создай интерфейс с аннотацией `@Mapper`. Благодаря глобальной настройке `componentModel = "spring"` в `pom.xml` указывать это явно не нужно — маппер автоматически станет Spring-бином.

Основная сложность — поле `userId` в `StudentResponse`. Сущность `Student` содержит объект `User`, а не отдельное поле `userId`. Изучи механизм `@Mapping` в MapStruct, который позволяет задать явный путь к вложенному полю через точечную нотацию: укажи, что `target = "userId"` берётся из `source = "user.id"`. Также продумай, что должно произойти, если `user` равен `null` — MapStruct должен корректно проставить `null` в поле `userId`, не выбрасывая `NullPointerException`.

### 4.4 Создать `StudentCreateRequest`

**Файл:** `src/main/java/com/covenantcode/crm/dto/student/StudentCreateRequest.java`

Создай DTO запроса с полями из раздела 2.2. Расставь аннотации валидации с русскоязычными сообщениями об ошибках. Обрати внимание: `email` здесь не обязателен (в отличие от регистрации пользователя), поэтому сочетание аннотаций немного другое — `@Email` без `@NotBlank` означает, что если поле заполнено, оно должно быть корректным email-адресом, но пустое значение допустимо.

### 4.5 Создать интерфейс `StudentService`

**Файл:** `src/main/java/com/covenantcode/crm/service/StudentService.java`

Объяви интерфейс с одним методом для создания студента. Метод принимает `StudentCreateRequest` и возвращает `StudentResponse`. Придерживайся соглашения об именовании методов, принятого в проекте.

### 4.6 Реализовать `StudentServiceImpl`

**Файл:** `src/main/java/com/covenantcode/crm/service/impl/StudentServiceImpl.java`

Это основная бизнес-логика задачи. Реализуй метод создания студента, следуя потоку из раздела 3.3:

Первое — обработай опциональную привязку к пользователю. Если `userId` в запросе не равен `null`, нужно выполнить два последовательных шага: найти пользователя в БД (если не найден — выброси `ResourceNotFoundException`) и проверить, что этот пользователь ещё не привязан к другому студенту (если привязан — выброси `ConflictException`). Задумайся, почему проверка выполняется именно в таком порядке: сначала существование, потом уникальность.

Второе — создай сущность `Student` и заполни её поля из запроса. Если пользователь был найден, установи его в поле `user` студента. Если `userId` не передан — поле `user` остаётся `null`.

Третье — сохрани студента через репозиторий. Метод `save` возвращает сохранённый объект с проставленными `id`, `createdAt` и `updatedAt` — используй именно его.

Четвёртое — преобразуй сущность в DTO с помощью маппера и верни результат.

Весь метод должен быть обёрнут в `@Transactional`. Подумай, почему это важно: что произойдёт, если сохранение прошло успешно, но при формировании ответа возникло исключение?

### 4.7 Создать `StudentController`

**Файл:** `src/main/java/com/covenantcode/crm/controller/StudentController.java`

Создай REST-контроллер с маппингом `/api/v1/students`. Добавь метод для `POST /`, который принимает `@RequestBody` с `@Valid` и делегирует работу сервису. Метод должен возвращать HTTP 201.

Защити эндпоинт с помощью `@PreAuthorize` — используй механизм, описанный в `CLAUDE.md`: в проекте активен `@EnableMethodSecurity`, что позволяет использовать выражения `hasAnyRole(...)` прямо на методе контроллера. Разрешённые роли указаны в разделе 2.1.

Добавь Swagger-документацию через `@Operation` и `@ApiResponses` с описанием кодов 201, 400, 404, 409.

---

## 5. Примеры запросов и ответов

### 5.1 Создание студента без привязки к аккаунту

**Request:**
```http
POST /api/v1/students
Content-Type: application/json
Authorization: Bearer {token}

{
  "firstName": "Алиса",
  "lastName": "Смирнова",
  "phone": "+79161234567",
  "email": "alice@example.com",
  "birthDate": "2005-03-15"
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "firstName": "Алиса",
  "lastName": "Смирнова",
  "phone": "+79161234567",
  "email": "alice@example.com",
  "birthDate": "2005-03-15",
  "userId": null,
  "createdAt": "2026-05-19T10:00:00",
  "updatedAt": "2026-05-19T10:00:00"
}
```

### 5.2 Создание студента с привязкой к аккаунту

**Request:**
```http
POST /api/v1/students
Content-Type: application/json
Authorization: Bearer {token}

{
  "firstName": "Борис",
  "lastName": "Иванов",
  "userId": 5
}
```

**Response (201 Created):**
```json
{
  "id": 2,
  "firstName": "Борис",
  "lastName": "Иванов",
  "phone": null,
  "email": null,
  "birthDate": null,
  "userId": 5,
  "createdAt": "2026-05-19T10:05:00",
  "updatedAt": "2026-05-19T10:05:00"
}
```

### 5.3 Конфликт — userId уже привязан к другому студенту

**Response (409 Conflict):**
```json
{
  "type": "conflict",
  "title": "Conflict",
  "status": 409,
  "detail": "Пользователь с id 5 уже привязан к другому студенту"
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`StudentServiceImplTest`)

> Чистые unit-тесты с Mockito, без поднятия контекста Spring.

**Тест 1: успешное создание без userId**
- Входные данные: запрос без `userId`
- `studentRepository.save(any())` → возвращает студента с `id = 1`
- Проверить: `response.getId() = 1`
- Проверить: `response.getUserId() = null`
- Проверить: `userRepository.findById(...)` **не вызывался** — `verify(userRepository, never()).findById(any())`

**Тест 2: успешное создание с userId**
- `userRepository.findById(5L)` → пользователь существует
- `studentRepository.existsByUserId(5L)` → `false`
- `studentRepository.save(any())` → студент с привязанным пользователем
- Проверить: `response.getUserId() = 5`

**Тест 3: userId не найден**
- `userRepository.findById(99L)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`
- Проверить: `studentRepository.save(...)` **не вызывался**

**Тест 4: userId уже занят**
- `userRepository.findById(5L)` → пользователь существует
- `studentRepository.existsByUserId(5L)` → `true`
- Проверить: выбрасывается `ConflictException`
- Проверить: `studentRepository.save(...)` **не вызывался**

### 6.2 Интеграционные тесты (`StudentControllerIntegrationTest`)

> Наследовать от `BaseIntegrationTest`. Использовать `MockMvc`.

**Тест 1: успешное создание (201)**
- Отправить POST с валидным телом без `userId`
- Проверить: HTTP 201
- Проверить: `$.id` не пустой
- Проверить: `$.userId = null`
- Проверить: запись появилась в таблице `students`

**Тест 2: userId не найден (404)**
- Отправить POST с несуществующим `userId`
- Проверить: HTTP 404
- Проверить: `$.type = "resource-not-found"`

**Тест 3: userId уже привязан (409)**
- Создать студента с `userId = X` напрямую через репозиторий
- Отправить POST с тем же `userId`
- Проверить: HTTP 409
- Проверить: `$.type = "conflict"`

**Тест 4: TEACHER пытается создать студента (403)**
- Отправить POST с токеном пользователя роли `TEACHER`
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ Созданы: `StudentCreateRequest`, `StudentResponse`, `StudentMapper`, `StudentRepository`, `StudentService`, `StudentServiceImpl`, `StudentController`
- ✅ Эндпоинт доступен только ролям `ADMIN` и `MANAGER`
- ✅ Создание без `userId` — поле `userId` в ответе `null`
- ✅ Создание с корректным `userId` — студент привязан к пользователю
- ✅ Несуществующий `userId` → HTTP 404
- ✅ Уже занятый `userId` → HTTP 409
- ✅ Невалидные поля → HTTP 400 с перечислением нарушений
- ✅ Ответ содержит все поля `StudentResponse`
- ✅ Swagger UI отображает эндпоинт с кодами 201, 400, 404, 409
- ✅ Unit-тесты: 4 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0024`, прошёл код-ревью

---