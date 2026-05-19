# Техническое задание: CRM | Backend | Создать занятие (POST /api/v1/lessons)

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

Реализовать защищённый эндпоинт для создания нового занятия в расписании учебной группы. Занятие привязывается к конкретной учебной группе и преподавателю, имеет дату, время начала и окончания, тему и описание.

**Контекст:** это первый эндпоинт модуля `lessons`. В рамках этой задачи создаётся полный слой компонентов: от DTO до контроллера. Все последующие задачи модуля (`list`, `get by id`, `update`, `delete`, эндпоинты расписания по группе/преподавателю/студенту) будут опираться на `LessonRepository`, `LessonMapper`, `LessonService`, `LessonController`, создаваемые здесь.

**Перед началом убедись, что выполнены:**
- CCCRM-0029 — сущность `StudyGroup` и `StudyGroupRepository` должны существовать.
- CCCRM-0037b — `LessonOverlapService` должен быть реализован (проверка конфликтов расписания).

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/lessons` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Роли `ADMIN`, `MANAGER` |

### 2.2 Входные данные — `LessonCreateRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `groupId` | Long | да | `@NotNull` | ID учебной группы |
| `teacherId` | Long | да | `@NotNull` | ID преподавателя |
| `topic` | String | да | `@NotBlank`, max 255 | Тема занятия |
| `description` | String | нет | max 1000 | Описание занятия |
| `lessonDate` | LocalDate | да | `@NotNull` | Дата занятия |
| `startTime` | LocalTime | да | `@NotNull` | Время начала |
| `endTime` | LocalTime | да | `@NotNull` | Время окончания |

### 2.3 Выходные данные — успех HTTP 201

**`LessonResponse`:**

| Поле | Тип | Описание |
|------|-----|---------|
| `id` | Long | Идентификатор занятия |
| `studyGroup` | GroupShortResponse | Вложенный объект: `id`, `name` группы |
| `teacher` | UserShortResponse | Вложенный объект: `id`, `firstName`, `lastName` преподавателя |
| `topic` | String | Тема занятия |
| `description` | String | Описание занятия |
| `lessonDate` | LocalDate | Дата занятия |
| `startTime` | LocalTime | Время начала |
| `endTime` | LocalTime | Время окончания |
| `createdAt` | LocalDateTime | Дата и время создания записи |
| `updatedAt` | LocalDateTime | Дата и время последнего изменения |

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Ошибки валидации полей | 400 | `validation-error` | Список полей с нарушениями |
| `endTime` не позже `startTime` | 400 | `bad-request` | `"Время окончания должно быть позже времени начала"` |
| Группа не в статусе `ACTIVE` | 400 | `bad-request` | `"Занятия можно создавать только для активных групп"` |
| Нет токена или токен недействителен | 401 | — | — |
| Роль не `ADMIN` и не `MANAGER` | 403 | — | — |
| Группа с `groupId` не найдена | 404 | `resource-not-found` | `"StudyGroup с id {id} не найдена"` |
| Преподаватель с `teacherId` не найден | 404 | `resource-not-found` | `"User с id {id} не найден"` |
| Пересечение занятий у преподавателя | 409 | `conflict` | `"У преподавателя уже есть занятие в это время"` |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `LessonCreateRequest` | `dto/lesson/LessonCreateRequest.java` | DTO запроса создания занятия |
| `LessonResponse` | `dto/lesson/LessonResponse.java` | DTO ответа с вложенными объектами |
| `GroupShortResponse` | `dto/lesson/GroupShortResponse.java` | Вложенный DTO: `id` + `name` группы |
| `LessonMapper` | `mapper/LessonMapper.java` | MapStruct-маппер Lesson ↔ DTO |
| `LessonService` | `service/LessonService.java` | Интерфейс сервиса занятий |
| `LessonServiceImpl` | `service/impl/LessonServiceImpl.java` | Реализация бизнес-логики |
| `LessonRepository` | `repository/LessonRepository.java` | Доступ к таблице `lessons` |
| `LessonController` | `controller/LessonController.java` | REST-контроллер модуля |

### 3.2 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `Lesson` | `entity/Lesson.java` | JPA-сущность занятия |
| `StudyGroup` | `entity/StudyGroup.java` | Связанная сущность группы |
| `GroupStatus` | `entity/GroupStatus.java` | Enum статусов группы |
| `User` | `entity/User.java` | Связанная сущность пользователя |
| `StudyGroupRepository` | `repository/StudyGroupRepository.java` | Поиск группы по ID |
| `UserRepository` | `repository/UserRepository.java` | Поиск преподавателя по ID |
| `LessonOverlapService` | `service/LessonOverlapService.java` | Проверка пересечений расписания |
| `UserShortResponse` | `dto/lesson/UserShortResponse.java` | Вложенный DTO пользователя (создан в CCCRM-0016 в пакете `lead`; при необходимости создай аналог в `dto/lesson/`) |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Исключение 404 |
| `BadRequestException` | `exception/BadRequestException.java` | Исключение 400 |
| `GlobalExceptionHandler` | `exception/GlobalExceptionHandler.java` | Обработка ошибок |

### 3.3 Поток данных

```
POST /api/v1/lessons  {LessonCreateRequest}
           │
           ▼
  LessonController.create(@Valid @RequestBody request)
           │
           ▼
  LessonServiceImpl.create(request)
           │
           ├── studyGroupRepository.findById(groupId)
           │       └── пусто → throw ResourceNotFoundException("StudyGroup", groupId)
           │
           ├── если group.getStatus() != ACTIVE
           │       └── throw BadRequestException("Занятия можно создавать только для активных групп")
           │
           ├── userRepository.findById(teacherId)
           │       └── пусто → throw ResourceNotFoundException("User", teacherId)
           │
           ├── если endTime <= startTime
           │       └── throw BadRequestException("Время окончания должно быть позже времени начала")
           │
           ├── lessonOverlapService.checkTeacherOverlap(
           │       teacherId, lessonDate, startTime, endTime, null
           │   )  → ConflictException при пересечении
           │
           ├── Lesson lesson = new Lesson(...)
           ├── lessonRepository.save(lesson)
           │
           └── lessonMapper.toResponse(savedLesson) → LessonResponse
           │
           ▼
  HTTP 201 Created  {LessonResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать вложенные DTO и `LessonCreateRequest`

Начни с самых простых компонентов — вложенных DTO для ответа. Класс `GroupShortResponse` содержит только два поля: идентификатор группы и её название. Если в проекте уже существует `UserShortResponse` в пакете `dto/lead` — проверь, можно ли использовать его в ответе занятия, или нужно создать аналог в пакете `dto/lesson`, чтобы не создавать нежелательных зависимостей между пакетами разных модулей.

Создай `LessonCreateRequest` с полями из раздела 2.2. Поля `groupId`, `teacherId`, `lessonDate`, `startTime`, `endTime` являются обязательными и помечаются `@NotNull`. Поле `topic` является обязательной строкой и помечается `@NotBlank` с ограничением максимальной длины. Поле `description` является необязательным, но также имеет ограничение длины.

Затем создай `LessonResponse` с полями из раздела 2.3, используя созданные вложенные DTO.

### 4.2 Создать `LessonMapper`

Создай интерфейс с аннотацией `@Mapper`. В проекте настроен `defaultComponentModel = "spring"`, поэтому маппер автоматически становится Spring-бином без дополнительных параметров.

Маппинг `Lesson` в `LessonResponse` нетривиален из-за вложенных объектов. Поле `studyGroup` в `Lesson` — это объект `StudyGroup`, из которого нужно взять `id` и `name` и поместить в `GroupShortResponse`. Поле `teacher` — это `User`, из которого нужно взять `id`, `firstName`, `lastName`. Объяви в том же интерфейсе отдельные методы маппинга `StudyGroup → GroupShortResponse` и `User → UserShortResponse` — MapStruct использует их автоматически при маппинге `Lesson → LessonResponse`.

### 4.3 Создать `LessonRepository`

Создай интерфейс, расширяющий `JpaRepository<Lesson, Long>`. Стандартного метода `save()` достаточно для текущей задачи. Дополнительные методы (для фильтрации, поиска по группе, преподавателю, студенту) будут добавлены в последующих задачах.

### 4.4 Реализовать бизнес-логику в `LessonServiceImpl`

Метод `create` должен выполнять следующую последовательность проверок и действий.

Первым шагом загрузи группу из репозитория. Если группа не найдена, выброси `ResourceNotFoundException`. Если группа найдена, но её статус не является `ACTIVE`, выброси `BadRequestException` с понятным сообщением. Это бизнес-правило отражает реальную практику учебного центра: нельзя планировать занятия для группы, которая ещё не запущена, уже завершена или отменена.

Вторым шагом загрузи преподавателя из репозитория. Если пользователь не найден, выброси `ResourceNotFoundException`.

Третьим шагом выполни проверку корректности временного интервала. Время окончания должно строго следовать за временем начала. Эта проверка выполняется в сервисе (не через Bean Validation), потому что она сравнивает два поля запроса между собой — такую кросс-полевую проверку удобнее делать в явном виде в логике сервиса, чтобы код оставался читаемым.

Четвёртым шагом вызови `LessonOverlapService.checkTeacherOverlap`, передав идентификатор преподавателя, дату, время начала и окончания, и `null` в качестве `excludeLessonId` (поскольку занятие создаётся, а не обновляется). Если метод выбрасывает `ConflictException`, она автоматически будет обработана `GlobalExceptionHandler` и вернёт HTTP 409.

После прохождения всех проверок создай объект `Lesson`, заполни все поля, сохрани через репозиторий и верни маппированный ответ.

### 4.5 Пометить метод `create` аннотацией `@Transactional`

Операция записи в базу данных должна выполняться в рамках транзакции. Если в процессе выполнения метода произойдёт непредвиденное исключение после вызова `save()`, транзакция будет автоматически откатана, и данные не окажутся в противоречивом состоянии. Размести аннотацию `@Transactional` на методе `create` в `LessonServiceImpl`.

### 4.6 Создать `LessonController`

Создай REST-контроллер с базовым маппингом `/api/v1/lessons`. Метод создания принимает `@RequestBody` с аннотацией `@Valid` — без неё аннотации валидации в DTO не активируются, и ни одна проверка полей работать не будет. Ограничение по ролям задаётся через `@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")`. Код ответа HTTP 201 задаётся аннотацией `@ResponseStatus(HttpStatus.CREATED)`.

Добавь Swagger-документацию через `@Operation` и `@ApiResponses` с описанием кодов 201, 400, 401, 403, 404, 409.

---

## 5. Примеры запросов и ответов

### 5.1 Создание занятия с полным набором полей

**Request:**
```http
POST /api/v1/lessons
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "groupId": 1,
  "teacherId": 3,
  "topic": "Введение в Java. Переменные и типы данных",
  "description": "Разбираем примитивные типы, объявление переменных, оператор присваивания",
  "lessonDate": "2026-06-02",
  "startTime": "18:00",
  "endTime": "19:30"
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "studyGroup": {
    "id": 1,
    "name": "Java-группа июнь 2026"
  },
  "teacher": {
    "id": 3,
    "firstName": "Сергей",
    "lastName": "Иванов"
  },
  "topic": "Введение в Java. Переменные и типы данных",
  "description": "Разбираем примитивные типы, объявление переменных, оператор присваивания",
  "lessonDate": "2026-06-02",
  "startTime": "18:00",
  "endTime": "19:30",
  "createdAt": "2026-05-19T12:00:00",
  "updatedAt": "2026-05-19T12:00:00"
}
```

### 5.2 Ошибка — группа не в статусе ACTIVE

**Response (400 Bad Request):**
```json
{
  "type": "bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Занятия можно создавать только для активных групп"
}
```

### 5.3 Ошибка — пересечение занятий у преподавателя

**Response (409 Conflict):**
```json
{
  "type": "conflict",
  "title": "Conflict",
  "status": 409,
  "detail": "У преподавателя уже есть занятие 2026-06-02 с 17:30 до 18:30"
}
```

### 5.4 Ошибка — `endTime` не позже `startTime`

**Response (400 Bad Request):**
```json
{
  "type": "bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Время окончания должно быть позже времени начала"
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`LessonServiceImplTest`)

> Чистые unit-тесты с Mockito, без поднятия контекста Spring.

**Тест 1: успешное создание занятия**
- `studyGroupRepository.findById(1L)` → `StudyGroup` со статусом `ACTIVE`
- `userRepository.findById(3L)` → `User`
- `lessonOverlapService.checkTeacherOverlap(...)` → ничего не делает
- `lessonRepository.save(any())` → возвращает сохранённый `Lesson` с id=1
- Проверить: `response.getId() = 1`, `response.getTopic()` совпадает с запросом

**Тест 2: группа не в статусе ACTIVE — выбрасывается `BadRequestException`**
- `studyGroupRepository.findById(1L)` → `StudyGroup` со статусом `DRAFT`
- Проверить: выбрасывается `BadRequestException`
- Проверить: `lessonRepository.save(...)` не вызывался

**Тест 3: группа не найдена — выбрасывается `ResourceNotFoundException`**
- `studyGroupRepository.findById(99L)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`

**Тест 4: `endTime` <= `startTime` — выбрасывается `BadRequestException`**
- `startTime = 18:00`, `endTime = 17:00`
- Проверить: выбрасывается `BadRequestException`
- Проверить: `lessonOverlapService.checkTeacherOverlap(...)` не вызывался

**Тест 5: пересечение занятий — выбрасывается `ConflictException`**
- `lessonOverlapService.checkTeacherOverlap(...)` → выбрасывает `ConflictException`
- Проверить: исключение пробрасывается контроллеру

### 6.2 Интеграционные тесты (`LessonControllerIntegrationTest`)

> Наследовать от `BaseIntegrationTest`. Использовать `MockMvc`.

**Тест 1: успешное создание занятия → HTTP 201**
- Создать в БД активную группу, преподавателя
- Отправить POST с корректным телом
- Проверить: HTTP 201, `$.topic` совпадает, `$.studyGroup.id` совпадает

**Тест 2: группа в статусе DRAFT → HTTP 400**
- Создать группу со статусом `DRAFT`
- Отправить POST
- Проверить: HTTP 400

**Тест 3: `endTime` раньше `startTime` → HTTP 400**
- Отправить POST с `startTime: "18:00"`, `endTime: "17:00"`
- Проверить: HTTP 400

**Тест 4: группа не найдена → HTTP 404**
- Отправить POST с несуществующим `groupId`
- Проверить: HTTP 404, `$.type = "resource-not-found"`

**Тест 5: пересечение занятий → HTTP 409**
- Создать занятие 09:00–11:00 для преподавателя в БД
- Отправить POST для того же преподавателя на 10:00–12:00 в тот же день
- Проверить: HTTP 409

---

## 7. Критерии успеха

- ✅ Созданы: `LessonCreateRequest`, `LessonResponse`, `GroupShortResponse`, `LessonMapper`, `LessonService`, `LessonServiceImpl`, `LessonRepository`, `LessonController`
- ✅ Группа в статусе, отличном от `ACTIVE`, приводит к HTTP 400
- ✅ `endTime` <= `startTime` приводит к HTTP 400
- ✅ Несуществующая группа или преподаватель приводят к HTTP 404
- ✅ Пересечение занятий у преподавателя приводит к HTTP 409 (через `LessonOverlapService`)
- ✅ `LessonResponse` содержит вложенные объекты `studyGroup` и `teacher`
- ✅ Метод `create` в сервисе помечен `@Transactional`
- ✅ Ответ — HTTP 201
- ✅ Доступ только для ролей `ADMIN` и `MANAGER`
- ✅ Swagger UI отображает эндпоинт с кодами 201, 400, 401, 403, 404, 409
- ✅ Unit-тесты: 5 сценариев, все зелёные
- ✅ Интеграционные тесты: 5 сценариев, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0037`, прошёл код-ревью

---