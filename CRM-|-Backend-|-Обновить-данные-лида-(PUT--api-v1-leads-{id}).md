# Техническое задание: CRM | Backend | Обновить данные лида (PUT /api/v1/leads/{id})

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

Реализовать защищённый эндпоинт для полного обновления контактных данных лида. Менеджер может изменить имя, фамилию, телефон, email, источник, назначить другой курс или другого ответственного менеджера.

**Важное ограничение:** этот эндпоинт обновляет **только данные лида**, но не его статус. Изменение статуса выделено в отдельный эндпоинт `PATCH /api/v1/leads/{id}/status` (задача CCCRM-0020) — это принципиальное разделение ответственности: данные и переходы по статусной машине — разные операции. Кроме того, если лид уже был конвертирован в студента (`status = CONVERTED_TO_STUDENT`), его данные изменить нельзя — такой лид является завершённым.

**Перед началом убедись, что задача CCCRM-0018 выполнена** — `LeadService`, `LeadController` и связанные компоненты должны существовать.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `PUT` |
| URL | `/api/v1/leads/{id}` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Роли `ADMIN`, `MANAGER` |

### 2.2 Параметры пути

| Параметр | Тип | Описание |
|---------|-----|---------|
| `id` | Long | Идентификатор обновляемого лида |

### 2.3 Входные данные — `LeadUpdateRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `firstName` | String | да | `@NotBlank`, max 100 | Имя лида |
| `lastName` | String | нет | max 100 | Фамилия лида |
| `phone` | String | да | `@NotBlank`, max 20 | Телефон |
| `email` | String | нет | `@Email`, max 255 | Email |
| `source` | String | нет | max 255 | Источник обращения |
| `interestedCourseId` | Long | нет | — | ID интересующего курса (или `null` для сброса) |
| `comment` | String | нет | — | Комментарий к лиду |
| `assignedManagerId` | Long | нет | — | ID ответственного менеджера (или `null` для сброса) |

### 2.4 Выходные данные — успех HTTP 200

**`LeadResponse`** — обновлённый объект лида, тот же формат, что и при создании.

### 2.5 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Ошибки валидации полей | 400 | `validation-error` | Список полей с нарушениями |
| Лид конвертирован в студента | 400 | `bad-request` | `"Нельзя редактировать конвертированного лида"` |
| Нет токена или токен недействителен | 401 | — | — |
| Роль не `ADMIN` и не `MANAGER` | 403 | — | — |
| Лид с указанным `id` не найден | 404 | `resource-not-found` | `"Lead с id {id} не найден"` |
| Курс с `interestedCourseId` не найден | 404 | `resource-not-found` | `"Course с id {id} не найден"` |
| Менеджер с `assignedManagerId` не найден | 404 | `resource-not-found` | `"User с id {id} не найден"` |

> Для ответа 400 при попытке редактировать конвертированного лида используй `BadRequestException` — добавь его в `exception` по аналогии с уже существующими исключениями (`ResourceNotFoundException`, `ConflictException`), если он ещё не создан.

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `LeadUpdateRequest` | `dto/lead/LeadUpdateRequest.java` | DTO запроса обновления |
| `BadRequestException` | `exception/BadRequestException.java` | Исключение для HTTP 400 с произвольным сообщением |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что изменить |
|-----------|------|-------------|
| `LeadService` | `service/LeadService.java` | Добавить метод `update(Long id, LeadUpdateRequest request)` |
| `LeadServiceImpl` | `service/impl/LeadServiceImpl.java` | Реализовать метод `update(...)` |
| `LeadController` | `controller/LeadController.java` | Добавить метод `update(...)` |
| `GlobalExceptionHandler` | `exception/GlobalExceptionHandler.java` | Добавить обработчик `BadRequestException` → HTTP 400 |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `LeadRepository` | `repository/LeadRepository.java` | Загрузка и сохранение лида |
| `CourseRepository` | `repository/CourseRepository.java` | Поиск курса по новому ID |
| `UserRepository` | `repository/UserRepository.java` | Поиск менеджера по новому ID |
| `LeadMapper` | `mapper/LeadMapper.java` | Маппинг обновлённого `Lead` → `LeadResponse` |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Исключение при отсутствии лида, курса, менеджера |
| `LeadStatus` | `entity/LeadStatus.java` | Для проверки `CONVERTED_TO_STUDENT` |

### 3.4 Поток данных

```
PUT /api/v1/leads/{id}  {LeadUpdateRequest}
           │
           ▼
  LeadController.update(@PathVariable Long id, @Valid @RequestBody request)
           │
           ▼
  LeadServiceImpl.update(id, request)
           │
           ├── leadRepository.findById(id)
           │       └── пусто → throw ResourceNotFoundException("Lead", id)
           │
           ├── если lead.status == CONVERTED_TO_STUDENT
           │       └── throw BadRequestException("Нельзя редактировать конвертированного лида")
           │
           ├── если request.interestedCourseId != null
           │       └── courseRepository.findById(id)
           │               └── пусто → throw ResourceNotFoundException("Course", id)
           │
           ├── если request.assignedManagerId != null
           │       └── userRepository.findById(id)
           │               └── пусто → throw ResourceNotFoundException("User", id)
           │
           ├── обновить поля лида из запроса (кроме status и convertedStudent!)
           │
           ├── leadRepository.save(lead)
           │
           └── LeadMapper.toResponse(savedLead) → LeadResponse
           │
           ▼
  HTTP 200 OK  {LeadResponse}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать `LeadUpdateRequest`

Создай DTO `LeadUpdateRequest` с теми же полями и теми же аннотациями валидации, что и в `LeadCreateRequest` из задачи CCCRM-0016. Структура запросов на создание и обновление совпадает — это полное обновление (PUT-семантика), а не частичное (PATCH).

Может возникнуть вопрос: почему не использовать один класс для обоих запросов? На практике требования к ним могут разойтись: например, при обновлении может потребоваться другая валидация или новые поля. Поэтому держи их разделёнными — это упрощает будущие изменения.

### 4.2 Создать `BadRequestException` и зарегистрировать в обработчике

Если `BadRequestException` ещё не существует в проекте, создай его в пакете `exception`. Посмотри на структуру уже существующего `ConflictException` — принцип тот же: класс наследует от `RuntimeException` и принимает сообщение в конструкторе.

Затем открой `GlobalExceptionHandler` и добавь новый метод-обработчик для `BadRequestException`. Он должен возвращать `ProblemDetail` с HTTP-статусом 400 и типом `"bad-request"`. Изучи, как реализованы уже существующие обработчики в этом классе — используй тот же шаблон.

### 4.3 Реализовать метод `update` в сервисе с проверкой конвертации

Добавь в `LeadService` метод `update`, принимающий `Long id` и `LeadUpdateRequest`, возвращающий `LeadResponse`.

В реализации первым делом загрузи лид через `leadRepository.findById(id)` — брось `ResourceNotFoundException` если не найден. Затем проверь статус: если лид имеет статус `CONVERTED_TO_STUDENT`, немедленно брось `BadRequestException` с понятным сообщением. Эта проверка защищает данные: конвертированный лид стал студентом, и его исходные данные не должны меняться задним числом.

После проверок обнови поля лида из запроса. Обрати особое внимание: **не трогай поля `status` и `convertedStudent`** — у них есть свои выделенные эндпоинты. Если `interestedCourseId` равен `null`, установи `interestedCourse = null` в сущности (сброс связи). Аналогично для `assignedManagerId = null`.

Сохрани обновлённый лид и верни маппированный ответ.

### 4.4 Аннотация `@Transactional` на методе `update`

Метод обновления изменяет данные в базе и должен быть обёрнут в транзакцию. Если в процессе возникнет исключение (например, при поиске нового курса или менеджера), транзакция откатится, и база останется в исходном состоянии. Используй `@Transactional` без дополнительных параметров — режим по умолчанию для операций записи.

### 4.5 Добавить метод в `LeadController`

Добавь метод `update` с аннотацией `@PutMapping("/{id}")`. Параметры: `@PathVariable Long id` и `@Valid @RequestBody LeadUpdateRequest request`. Возвращаемый тип — `ResponseEntity<LeadResponse>` или просто `LeadResponse` с HTTP 200 (по умолчанию). Авторизация — `@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")`.

---

## 5. Примеры запросов и ответов

### 5.1 Успешное обновление данных лида

**Request:**
```http
PUT /api/v1/leads/1
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "firstName": "Алексей",
  "lastName": "Смирнов",
  "phone": "+79161111111",
  "email": "new.email@gmail.com",
  "source": "Реклама",
  "interestedCourseId": 2,
  "comment": "Перезвонить в пятницу",
  "assignedManagerId": 3
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "firstName": "Алексей",
  "lastName": "Смирнов",
  "phone": "+79161111111",
  "email": "new.email@gmail.com",
  "source": "Реклама",
  "interestedCourse": { "id": 2, "title": "Курс английского" },
  "status": "IN_PROGRESS",
  "comment": "Перезвонить в пятницу",
  "assignedManager": { "id": 3, "firstName": "Анна", "lastName": "Кузнецова" },
  "convertedStudentId": null,
  "createdAt": "2026-05-19T10:00:00",
  "updatedAt": "2026-05-19T15:00:00"
}
```

### 5.2 Попытка обновить конвертированного лида

**Request:**
```http
PUT /api/v1/leads/5
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "firstName": "Новое",
  "phone": "+79000000000"
}
```

**Response (400 Bad Request):**
```json
{
  "type": "bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Нельзя редактировать конвертированного лида"
}
```

### 5.3 Лид не найден

**Request:**
```http
PUT /api/v1/leads/9999
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "firstName": "Тест",
  "phone": "+70000000000"
}
```

**Response (404 Not Found):**
```json
{
  "type": "resource-not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "Lead с id 9999 не найден"
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`LeadServiceImplTest`)

> Чистые unit-тесты с Mockito, без поднятия контекста Spring.

**Тест 1: успешное обновление данных лида**
- `leadRepository.findById(1L)` → лид со статусом `IN_PROGRESS`
- `leadRepository.save(any())` → возвращает обновлённый лид
- Проверить: `leadRepository.save(...)` вызван ровно один раз
- Проверить: статус в сохранённом лиде не изменился

**Тест 2: попытка обновить конвертированного лида → `BadRequestException`**
- `leadRepository.findById(1L)` → лид со статусом `CONVERTED_TO_STUDENT`
- Проверить: выбрасывается `BadRequestException`
- Проверить: `leadRepository.save(...)` **не вызывался**

**Тест 3: лид не найден → `ResourceNotFoundException`**
- `leadRepository.findById(99L)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`

### 6.2 Интеграционные тесты (`LeadControllerIntegrationTest`)

**Тест 1: обновление данных работает → HTTP 200**
- Создать лида в БД со статусом `NEW`
- Отправить PUT с новыми данными
- Проверить: HTTP 200, `$.phone` совпадает с новым значением
- Проверить: `$.status` не изменился

**Тест 2: конвертированный лид — обновление заблокировано → HTTP 400**
- Создать лида в БД со статусом `CONVERTED_TO_STUDENT`
- Отправить PUT
- Проверить: HTTP 400, `$.type = "bad-request"`

**Тест 3: лид не найден → HTTP 404**
- Отправить PUT для несуществующего ID
- Проверить: HTTP 404

**Тест 4: пользователь с ролью `TEACHER` → HTTP 403**
- Аутентифицироваться с токеном `TEACHER`
- Отправить PUT
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ Создан `LeadUpdateRequest` с валидацией полей
- ✅ Создан `BadRequestException`, зарегистрирован в `GlobalExceptionHandler` (HTTP 400)
- ✅ Метод `update` в сервисе: первым делом проверяет `CONVERTED_TO_STUDENT`
- ✅ Поля `status` и `convertedStudent` при обновлении не изменяются
- ✅ При изменении `interestedCourseId` или `assignedManagerId` — проверяется существование сущности (404 если не найдена)
- ✅ `null` в `interestedCourseId` сбрасывает связь с курсом
- ✅ `null` в `assignedManagerId` сбрасывает связь с менеджером
- ✅ Метод `update` помечен `@Transactional`
- ✅ Ответ — HTTP 200 с обновлённым `LeadResponse`
- ✅ Доступ только для `ADMIN` и `MANAGER`
- ✅ Unit-тесты: 3 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0019`, прошёл код-ревью

---