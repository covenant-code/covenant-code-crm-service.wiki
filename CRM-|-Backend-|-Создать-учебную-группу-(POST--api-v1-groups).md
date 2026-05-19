# Техническое задание: CRM | Backend | Создать учебную группу (POST /api/v1/groups)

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

Реализовать первый эндпоинт модуля учебных групп — создание новой группы. Это фундаментальная задача для всего модуля: в её рамках создаётся полный набор компонентов слоя groups, которые будут переиспользоваться во всех последующих задачах CCCRM-0030 — CCCRM-0036.

**Контекст:** сущность `StudyGroup` уже существует в коде. Задача требует создания всей обвязки: репозитория, сервиса, контроллера, маппера и четырёх DTO. Особое внимание следует уделить валидации при создании: учитель обязан иметь роль `TEACHER`, а каждый идентификатор студента должен указывать на реально существующую запись.

**Начальный статус:** новая группа всегда создаётся со статусом `DRAFT` — это первый шаг жизненного цикла группы. Переход в `ACTIVE` выполняется отдельным эндпоинтом (CCCRM-0033).

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/groups` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT |
| Доступные роли | `ADMIN`, `MANAGER` |

### 2.2 Входные данные — `StudyGroupCreateRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `name` | String | да | `@NotBlank`, max 255 | Название группы |
| `courseId` | Long | да | `@NotNull` | ID курса |
| `teacherId` | Long | да | `@NotNull` | ID пользователя с ролью `TEACHER` |
| `startDate` | LocalDate | да | `@NotNull` | Дата начала занятий |
| `studentIds` | Set\<Long\> | нет | — | Множество ID студентов для первоначального зачисления |

### 2.3 Выходные данные — успех HTTP 201

**`StudyGroupResponse`:**

| Поле | Тип | Описание |
|------|-----|---------|
| `id` | Long | ID группы |
| `name` | String | Название группы |
| `course` | CourseShortResponse | Краткая информация о курсе: `id`, `name` |
| `teacher` | UserShortResponse | Краткая информация об учителе: `id`, `firstName`, `lastName` |
| `students` | List\<StudentShortResponse\> | Список студентов: `id`, `firstName`, `lastName` |
| `startDate` | LocalDate | Дата начала |
| `status` | GroupStatus | Статус группы (всегда `DRAFT` при создании) |
| `createdAt` | LocalDateTime | Дата и время создания |
| `updatedAt` | LocalDateTime | Дата и время последнего обновления |

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Ошибки валидации | 400 | `validation-error` | Список нарушений |
| Пользователь `teacherId` не имеет роли TEACHER | 400 | `bad-request` | `"Пользователь с id {teacherId} не является учителем"` |
| Курс не найден | 404 | `resource-not-found` | `"Course с id {courseId} не найден"` |
| Учитель не найден | 404 | `resource-not-found` | `"User с id {teacherId} не найден"` |
| Студент не найден | 404 | `resource-not-found` | `"Student с id {studentId} не найден"` |
| Нет авторизации | 401 | — | — |
| Нет прав доступа | 403 | — | — |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `StudyGroupCreateRequest` | `dto/group/StudyGroupCreateRequest.java` | DTO запроса на создание группы |
| `StudyGroupResponse` | `dto/group/StudyGroupResponse.java` | DTO ответа (переиспользуется во всём модуле groups) |
| `CourseShortResponse` | `dto/group/CourseShortResponse.java` | Краткая информация о курсе (id, name) |
| `UserShortResponse` | `dto/group/UserShortResponse.java` | Краткая информация о пользователе (id, firstName, lastName) |
| `StudentShortResponse` | `dto/group/StudentShortResponse.java` | Краткая информация о студенте (id, firstName, lastName) |
| `StudyGroupMapper` | `mapper/StudyGroupMapper.java` | MapStruct маппер `StudyGroup` ↔ `StudyGroupResponse` |
| `StudyGroupRepository` | `repository/StudyGroupRepository.java` | Доступ к таблице `study_groups` |
| `StudyGroupService` | `service/StudyGroupService.java` | Интерфейс сервиса |
| `StudyGroupServiceImpl` | `service/impl/StudyGroupServiceImpl.java` | Реализация бизнес-логики |
| `StudyGroupController` | `controller/StudyGroupController.java` | REST-контроллер `/api/v1/groups` |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что добавить |
|-----------|------|-------------|
| `StudyGroupRepository` | `repository/StudyGroupRepository.java` | Если создан в CCCRM-0028 — дополнить стандартным `JpaRepository` |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `StudyGroup` | `entity/StudyGroup.java` | JPA-сущность группы |
| `Course` | `entity/Course.java` | Сущность курса для проверки существования |
| `User` | `entity/User.java` | Сущность пользователя (учитель) |
| `Student` | `entity/Student.java` | Сущность студента |
| `CourseRepository` | `repository/CourseRepository.java` | Поиск курса по ID |
| `UserRepository` | `repository/UserRepository.java` | Поиск учителя по ID |
| `StudentRepository` | `repository/StudentRepository.java` | Поиск студентов по IDs |
| `GroupStatus` | `entity/enums/GroupStatus.java` | Константа `DRAFT` для начального статуса |
| `RoleName` | `entity/enums/RoleName.java` | Константа `TEACHER` для проверки роли |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Когда курс/учитель/студент не найден |
| `BadRequestException` | `exception/BadRequestException.java` | Когда учитель не имеет роли TEACHER |
| `GlobalExceptionHandler` | `exception/GlobalExceptionHandler.java` | Автоматическая обработка ошибок |

### 3.4 Поток данных

```
POST /api/v1/groups  {StudyGroupCreateRequest}
           │
           ▼
  StudyGroupController.create(@Valid @RequestBody request)
           │
           ▼
  StudyGroupServiceImpl.create(request)
           │
           ├── courseRepository.findById(courseId)
           │       └── пусто → throw ResourceNotFoundException("Course", courseId)
           │
           ├── userRepository.findById(teacherId)
           │       └── пусто → throw ResourceNotFoundException("User", teacherId)
           │
           ├── teacher.getRole().getName() == RoleName.TEACHER?
           │       └── нет → throw BadRequestException("Пользователь не является учителем")
           │
           ├── если studentIds не пусты:
           │       └── для каждого id: studentRepository.findById(id)
           │               └── пусто → throw ResourceNotFoundException("Student", id)
           │
           ├── new StudyGroup()
           │       .name, .course, .teacher, .startDate
           │       .students(загруженный Set<Student>)
           │       .status(GroupStatus.DRAFT)
           │
           ├── studyGroupRepository.save(group)
           │
           └── return studyGroupMapper.toResponse(savedGroup)
           │
           ▼
  HTTP 201 Created  {StudyGroupResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать DTO классы

Начни с создания всех необходимых DTO в пакете `dto/group`. Это хорошая практика — сначала определить контракты данных, а потом реализовывать логику.

Класс `StudyGroupCreateRequest` должен содержать поля из раздела 2.2 с соответствующими аннотациями валидации. Обрати внимание: `studentIds` — это `Set<Long>`, а не список, чтобы исключить дубликаты на уровне запроса. Поле может быть `null` или пустым множеством — оба варианта допустимы.

Класс `StudyGroupResponse` — это главный DTO ответа, который будет использоваться во всех эндпоинтах модуля groups. Вложенные объекты `course`, `teacher` и `students` представлены отдельными "короткими" DTO, а не полными сущностями — это уменьшает объём передаваемых данных и исключает циклические ссылки при сериализации.

Создай `CourseShortResponse` с полями `id` и `name`, `UserShortResponse` с полями `id`, `firstName` и `lastName`, `StudentShortResponse` с полями `id`, `firstName` и `lastName`. Все три класса — простые DTO только для чтения, используй Lombok для генерации шаблонного кода.

### 4.2 Создать `StudyGroupRepository`

Создай интерфейс репозитория, наследующий `JpaRepository<StudyGroup, Long>`. Если репозиторий уже был создан в рамках CCCRM-0028 с минимальным набором методов, убедись, что он правильно наследует `JpaRepository` и содержит метод `existsByStudents_IdAndStatus`, добавленный ранее.

На данном этапе больше никаких дополнительных методов не требуется — стандартного `save` и `findById` достаточно для операции создания.

### 4.3 Создать `StudyGroupMapper`

Создай MapStruct-маппер с аннотацией `@Mapper`. Основная сложность — маппинг вложенных объектов.

Поле `course` в сущности `StudyGroup` — это объект `Course`, а в `StudyGroupResponse` — `CourseShortResponse`. MapStruct умеет маппить вложенные объекты автоматически, если типы совместимы, однако для ясности можно объявить отдельный метод преобразования `Course` в `CourseShortResponse` в теле маппера — тогда основной метод будет использовать его автоматически.

Аналогично поступи с `teacher` (`User` → `UserShortResponse`) и элементами коллекции `students` (`Student` → `StudentShortResponse`).

Поскольку `defaultComponentModel = "spring"` уже настроен глобально, никаких дополнительных параметров в `@Mapper` указывать не нужно — маппер автоматически станет Spring-бином.

### 4.4 Создать интерфейс `StudyGroupService`

Объяви интерфейс с одним методом — создание группы. Метод принимает `StudyGroupCreateRequest` и возвращает `StudyGroupResponse`. Впоследствии в этот интерфейс будут добавлены методы для задач CCCRM-0030 — CCCRM-0036.

### 4.5 Реализовать `StudyGroupServiceImpl`

Реализуй метод создания группы. Порядок проверок имеет значение — следуй потоку из раздела 3.4.

Первая проверка — существование курса. Если курс не найден, немедленно выбрось `ResourceNotFoundException` с указанием типа `"Course"` и переданного идентификатора.

Вторая проверка — существование учителя. Если пользователь с `teacherId` не найден в базе, выбрось `ResourceNotFoundException` с типом `"User"`.

Третья проверка — роль учителя. Получи роль найденного пользователя и сравни её с константой `RoleName.TEACHER`. Если роль не совпадает, выбрось `BadRequestException` с понятным сообщением. Это бизнес-ограничение, а не ошибка клиентского ввода в классическом смысле, но HTTP 400 здесь корректен: клиент передал неверный идентификатор с точки зрения бизнес-логики.

Четвёртая проверка — загрузка студентов. Если `studentIds` не равен `null` и не пустой, загрузи каждого студента по идентификатору. Для каждого идентификатора, по которому студент не найден, выброси `ResourceNotFoundException`. Собери загруженных студентов в коллекцию `Set<Student>`.

После всех проверок создай новый объект `StudyGroup`, заполни его поля, установи статус `GroupStatus.DRAFT` и сохрани через репозиторий. Верни результат через маппер.

Пометь метод аннотацией `@Transactional`.

### 4.6 Создать `StudyGroupController`

Создай REST-контроллер с базовым маппингом `/api/v1/groups`. Добавь метод для обработки POST-запросов: он принимает тело запроса с аннотацией `@Valid` и делегирует работу сервису. Метод должен возвращать HTTP 201.

Защити метод через `@PreAuthorize` для ролей `ADMIN` и `MANAGER`.

Добавь Swagger-документацию с кодами ответов: 201, 400, 401, 403, 404.

---

## 5. Примеры запросов и ответов

### 5.1 Создание группы с начальным составом студентов

**Request:**
```http
POST /api/v1/groups
Content-Type: application/json
Authorization: Bearer {token}

{
  "name": "Java Backend — весна 2026",
  "courseId": 1,
  "teacherId": 3,
  "startDate": "2026-06-01",
  "studentIds": [1, 2, 5]
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "name": "Java Backend — весна 2026",
  "course": {
    "id": 1,
    "name": "Java Backend Developer"
  },
  "teacher": {
    "id": 3,
    "firstName": "Игорь",
    "lastName": "Соколов"
  },
  "students": [
    {"id": 1, "firstName": "Алиса", "lastName": "Смирнова"},
    {"id": 2, "firstName": "Борис", "lastName": "Иванов"},
    {"id": 5, "firstName": "Вера", "lastName": "Кузнецова"}
  ],
  "startDate": "2026-06-01",
  "status": "DRAFT",
  "createdAt": "2026-05-19T10:00:00",
  "updatedAt": "2026-05-19T10:00:00"
}
```

### 5.2 Создание без студентов

**Request:** тело без поля `studentIds`

**Response (201 Created):** аналогично, но `"students": []`

### 5.3 Учитель не имеет нужной роли

**Response (400 Bad Request):**
```json
{
  "type": "bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Пользователь с id 7 не является учителем"
}
```

### 5.4 Курс не найден

**Response (404 Not Found):**
```json
{
  "type": "resource-not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "Course с id 99 не найден"
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`StudyGroupServiceImplTest`)

**Тест 1: успешное создание без студентов**
- Курс найден, учитель найден с ролью `TEACHER`, `studentIds` пустой
- `studyGroupRepository.save(any())` → возвращает группу с `id = 1`
- Проверить: статус `DRAFT`, `students` пустой

**Тест 2: успешное создание со студентами**
- Все studentIds соответствуют существующим студентам
- Проверить: в сохранённой группе студенты присутствуют

**Тест 3: курс не найден (404)**
- `courseRepository.findById(99L)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`

**Тест 4: учитель не найден (404)**
- `userRepository.findById(99L)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`

**Тест 5: учитель не имеет роли TEACHER (400)**
- Пользователь найден, но его роль — `MANAGER`
- Проверить: выбрасывается `BadRequestException`

**Тест 6: один из студентов не найден (404)**
- `studentRepository.findById(50L)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`

### 6.2 Интеграционные тесты (`StudyGroupControllerIntegrationTest`)

**Тест 1: успешное создание (201)**
- Создать курс, пользователя с ролью `TEACHER`, студентов в БД
- Отправить POST с валидным телом и токеном ADMIN
- Проверить: HTTP 201, `$.status = "DRAFT"`, `$.id` не null

**Тест 2: курс не найден (404)**
- Отправить POST с несуществующим `courseId`
- Проверить: HTTP 404, `$.type = "resource-not-found"`

**Тест 3: teacherId указывает на MANAGER (400)**
- Создать пользователя с ролью MANAGER
- Отправить POST с его ID в поле `teacherId`
- Проверить: HTTP 400, `$.type = "bad-request"`

**Тест 4: TEACHER не может создать группу (403)**
- Отправить POST с токеном роли `TEACHER`
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ Созданы: `StudyGroupCreateRequest`, `StudyGroupResponse`, `CourseShortResponse`, `UserShortResponse`, `StudentShortResponse`
- ✅ Созданы: `StudyGroupMapper`, `StudyGroupRepository`, `StudyGroupService`, `StudyGroupServiceImpl`, `StudyGroupController`
- ✅ Новая группа всегда имеет статус `DRAFT`
- ✅ Учитель проверяется на наличие роли `TEACHER` → иначе HTTP 400
- ✅ Несуществующий курс/учитель/студент → HTTP 404
- ✅ Эндпоинт доступен только ролям `ADMIN` и `MANAGER`
- ✅ `StudyGroupResponse` содержит вложенные `CourseShortResponse`, `UserShortResponse`, `StudentShortResponse`
- ✅ Метод `create` помечен `@Transactional`
- ✅ Swagger UI отображает эндпоинт с кодами 201, 400, 401, 403, 404
- ✅ Unit-тесты: 6 сценариев, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0029`, прошёл код-ревью

---