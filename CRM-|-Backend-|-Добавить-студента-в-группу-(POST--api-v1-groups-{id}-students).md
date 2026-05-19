# Техническое задание: CRM | Backend | Добавить студента в группу (POST /api/v1/groups/{id}/students)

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

Реализовать эндпоинт добавления одного студента в состав учебной группы. Операция изменяет связь ManyToMany между сущностями `StudyGroup` и `Student` — добавляет запись в промежуточную таблицу.

**Контекст:** управление составом студентов группы намеренно вынесено в отдельные эндпоинты. Это позволяет добавлять и удалять студентов по одному без перезаписи всего состава группы (что произошло бы при использовании PUT). Задача опирается на инфраструктуру CCCRM-0029 и взаимодействует с компонентами студенческого модуля из CCCRM-0024.

**Бизнес-ограничения:**
1. Группа должна существовать
2. Студент должен существовать
3. Студент не должен уже состоять в этой группе
4. Нельзя добавить студента в группу со статусом `COMPLETED` или `CANCELLED`

**Перед началом убедись, что задачи CCCRM-0024 и CCCRM-0029 выполнены.**

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/groups/{id}/students` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT |
| Доступные роли | `ADMIN`, `MANAGER` |

### 2.2 Path-параметры

| Параметр | Тип | Описание |
|---------|-----|---------|
| `id` | Long | ID учебной группы |

### 2.3 Входные данные — `AddStudentToGroupRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `studentId` | Long | да | `@NotNull` | ID добавляемого студента |

### 2.4 Выходные данные — успех HTTP 200

**`StudyGroupResponse`** — обновлённое состояние группы, уже содержащее добавленного студента в списке `students`.

### 2.5 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Группа не найдена | 404 | `resource-not-found` | `"StudyGroup с id {id} не найдена"` |
| Студент не найден | 404 | `resource-not-found` | `"Student с id {studentId} не найден"` |
| Студент уже состоит в группе | 409 | `conflict` | `"Студент с id {studentId} уже состоит в этой группе"` |
| Группа завершена или отменена | 400 | `bad-request` | `"Нельзя добавить студента в группу в статусе {status}"` |
| Ошибки валидации | 400 | `validation-error` | Список нарушений |
| Нет авторизации | 401 | — | — |
| Нет прав доступа | 403 | — | — |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `AddStudentToGroupRequest` | `dto/group/AddStudentToGroupRequest.java` | DTO запроса с `studentId` |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что добавить |
|-----------|------|-------------|
| `StudyGroupService` | `service/StudyGroupService.java` | Объявить метод `addStudent(Long groupId, AddStudentToGroupRequest request)` |
| `StudyGroupServiceImpl` | `service/impl/StudyGroupServiceImpl.java` | Реализовать метод `addStudent` |
| `StudyGroupController` | `controller/StudyGroupController.java` | Добавить обработчик `POST /{id}/students` |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `StudyGroupRepository` | `repository/StudyGroupRepository.java` | Поиск группы и сохранение изменений |
| `StudentRepository` | `repository/StudentRepository.java` | Поиск студента по ID |
| `StudyGroupMapper` | `mapper/StudyGroupMapper.java` | Маппинг обновлённой сущности в DTO |
| `GroupStatus` | `entity/enums/GroupStatus.java` | Проверка допустимости статуса для добавления |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Если группа или студент не найдены |
| `ConflictException` | `exception/ConflictException.java` | Если студент уже состоит в группе |
| `BadRequestException` | `exception/BadRequestException.java` | Если статус группы не позволяет добавление |

### 3.4 Поток данных

```
POST /api/v1/groups/{id}/students  {"studentId": 5}
           │
           ▼
  StudyGroupController.addStudent(id, @Valid @RequestBody request)
           │
           ▼
  StudyGroupServiceImpl.addStudent(groupId, request)
           │
           ├── studyGroupRepository.findById(groupId)
           │       └── пусто → throw ResourceNotFoundException("StudyGroup", groupId)
           │
           ├── group.getStatus() == COMPLETED или CANCELLED?
           │       └── да → throw BadRequestException
           │
           ├── studentRepository.findById(studentId)
           │       └── пусто → throw ResourceNotFoundException("Student", studentId)
           │
           ├── group.getStudents().contains(student)?
           │       └── да → throw ConflictException
           │
           ├── group.getStudents().add(student)
           │
           ├── studyGroupRepository.save(group)
           │
           └── return studyGroupMapper.toResponse(savedGroup)
           │
           ▼
  HTTP 200 OK  {StudyGroupResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать `AddStudentToGroupRequest`

Создай простой DTO в пакете `dto/group`. Класс содержит единственное поле — идентификатор студента типа `Long`. Поле обязательно, добавь аннотацию `@NotNull` с русскоязычным сообщением. Используй Lombok для сокращения кода.

### 4.2 Объявить метод в `StudyGroupService`

Добавь в интерфейс объявление метода `addStudent`, принимающего идентификатор группы и объект `AddStudentToGroupRequest`. Метод возвращает `StudyGroupResponse` — обновлённое состояние группы.

### 4.3 Реализовать метод `addStudent` в `StudyGroupServiceImpl`

Реализация выполняется в строго определённом порядке шагов.

Первый шаг — загрузить группу из базы данных по идентификатору из path-параметра. Если группа не найдена — выбросить `ResourceNotFoundException` с типом `"StudyGroup"`.

Второй шаг — проверить статус группы. Добавлять студентов можно только в группы со статусами `DRAFT` и `ACTIVE`. Если статус равен `COMPLETED` или `CANCELLED`, нужно выбросить `BadRequestException` с сообщением, в котором указан текущий статус. Логика простая: в завершённую или отменённую группу некого добавлять — учёба уже окончена.

Третий шаг — загрузить студента по идентификатору из тела запроса. Если студент не найден — `ResourceNotFoundException` с типом `"Student"`.

Четвёртый шаг — проверить, не состоит ли уже данный студент в этой группе. Для этого проверь, содержит ли коллекция `group.getStudents()` найденного студента. Если содержит — выбросить `ConflictException`: повторное добавление не имеет смысла и, скорее всего, является ошибкой клиента. Убедись, что у сущности `Student` корректно реализованы методы `equals` и `hashCode` для работы проверки `contains` — они должны сравнивать студентов по идентификатору.

Пятый шаг — добавить студента в коллекцию. Вызов `group.getStudents().add(student)` изменит состояние объекта группы в памяти. Поскольку сущность управляется Hibernate (она находится в Persistence Context в рамках транзакции), это изменение будет зафиксировано в базе данных при следующем вызове `save` или при завершении транзакции.

Шестой шаг — явно вызвать `studyGroupRepository.save(group)`, чтобы изменения были немедленно зафиксированы. Не полагайся только на механизм автоматического фиксирования изменений Hibernate — явный `save` делает намерение очевидным для читателя кода.

Седьмой шаг — вернуть результат через маппер.

Пометь метод аннотацией `@Transactional`.

### 4.4 Добавить обработчик в `StudyGroupController`

Добавь в контроллер метод для обработки POST-запросов к пути `/{id}/students`. Параметр пути принимается через `@PathVariable`, тело запроса — через `@RequestBody @Valid`. Метод возвращает HTTP 200 с телом `StudyGroupResponse`.

Защити через `@PreAuthorize` для ролей `ADMIN` и `MANAGER`. Добавь Swagger-аннотации с кодами ответов: 200, 400, 401, 403, 404, 409.

---

## 5. Примеры запросов и ответов

### 5.1 Успешное добавление студента

**Request:**
```http
POST /api/v1/groups/1/students
Content-Type: application/json
Authorization: Bearer {token}

{
  "studentId": 5
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "Java Backend — весна 2026",
  "course": {"id": 1, "name": "Java Backend Developer"},
  "teacher": {"id": 3, "firstName": "Игорь", "lastName": "Соколов"},
  "students": [
    {"id": 1, "firstName": "Алиса", "lastName": "Смирнова"},
    {"id": 5, "firstName": "Вера", "lastName": "Кузнецова"}
  ],
  "startDate": "2026-06-01",
  "status": "DRAFT",
  "createdAt": "2026-05-19T10:00:00",
  "updatedAt": "2026-05-19T12:00:00"
}
```

### 5.2 Студент уже состоит в группе

**Response (409 Conflict):**
```json
{
  "type": "conflict",
  "title": "Conflict",
  "status": 409,
  "detail": "Студент с id 5 уже состоит в этой группе"
}
```

### 5.3 Попытка добавить в завершённую группу

**Response (400 Bad Request):**
```json
{
  "type": "bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Нельзя добавить студента в группу в статусе COMPLETED"
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`StudyGroupServiceImplTest`)

**Тест 1: успешное добавление в DRAFT-группу**
- Группа найдена, статус DRAFT
- Студент найден, не состоит в группе
- Проверить: студент добавлен в коллекцию, `save` вызван, возвращается ответ

**Тест 2: успешное добавление в ACTIVE-группу**
- Статус группы ACTIVE
- Проверить: операция выполнена успешно

**Тест 3: группа не найдена (404)**
- Проверить: `ResourceNotFoundException` с типом "StudyGroup"

**Тест 4: студент не найден (404)**
- Проверить: `ResourceNotFoundException` с типом "Student"

**Тест 5: студент уже в группе (409)**
- Группа содержит студента в коллекции
- Проверить: `ConflictException`

**Тест 6: группа в статусе COMPLETED (400)**
- Проверить: `BadRequestException`

**Тест 7: группа в статусе CANCELLED (400)**
- Проверить: `BadRequestException`

### 6.2 Интеграционные тесты (`StudyGroupControllerIntegrationTest`)

**Тест 1: успешное добавление (200)**
- Создать группу и студента в БД
- Отправить POST
- Проверить: HTTP 200, студент присутствует в `$.students`

**Тест 2: студент уже в группе (409)**
- Студент уже добавлен в группу
- Проверить: HTTP 409, `$.type = "conflict"`

**Тест 3: группа в финальном статусе (400)**
- Проверить: HTTP 400, `$.type = "bad-request"`

**Тест 4: TEACHER не может добавить студента (403)**
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ Создан `AddStudentToGroupRequest` с аннотацией `@NotNull` на поле `studentId`
- ✅ Метод `addStudent` добавлен в сервис и реализован
- ✅ Студент, состоящий в группе, не может быть добавлен повторно → HTTP 409
- ✅ Добавление в COMPLETED или CANCELLED группу → HTTP 400
- ✅ Несуществующая группа или студент → HTTP 404
- ✅ После добавления в ответе присутствует обновлённый список студентов
- ✅ Эндпоинт доступен только `ADMIN` и `MANAGER`
- ✅ Метод помечен `@Transactional`
- ✅ Swagger UI отображает эндпоинт с кодами 200, 400, 401, 403, 404, 409
- ✅ Unit-тесты: 7 сценариев, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0034`, прошёл код-ревью

---