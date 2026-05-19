# Техническое задание: CRM | Backend | Изменить статус группы (PATCH /api/v1/groups/{id}/status)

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

Реализовать эндпоинт управления жизненным циклом учебной группы через изменение её статуса. Операция реализует паттерн "статусная машина" (State Machine): переходы между статусами строго регламентированы, и не каждый переход является допустимым. Задача контроллера — принять новый статус, задача сервиса — проверить, разрешён ли переход, и применить его.

**Контекст:** эндпоинт использует PATCH-метод, потому что изменяется только одно поле сущности — статус. Это принципиальное отличие от PUT, который перезаписывает весь объект. Задача опирается на инфраструктуру CCCRM-0029.

**Статусная машина:**
- `DRAFT` → `ACTIVE` — группа набрала студентов и готова к занятиям
- `ACTIVE` → `COMPLETED` — учёбный курс завершён успешно
- `ACTIVE` → `CANCELLED` — группа отменена по любой причине
- `COMPLETED` и `CANCELLED` — финальные статусы, из которых переходов нет

**Перед началом убедись, что задача CCCRM-0029 выполнена.**

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `PATCH` |
| URL | `/api/v1/groups/{id}/status` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT |
| Доступные роли | `ADMIN`, `MANAGER` |

### 2.2 Path-параметры

| Параметр | Тип | Описание |
|---------|-----|---------|
| `id` | Long | ID группы |

### 2.3 Входные данные — `GroupStatusUpdateRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `status` | GroupStatus | да | `@NotNull` | Новый целевой статус группы |

### 2.4 Выходные данные — успех HTTP 200

**`StudyGroupResponse`** — актуальное состояние группы с изменённым статусом.

### 2.5 Допустимые переходы

| Текущий статус | Допустимые переходы |
|---------------|---------------------|
| `DRAFT` | → `ACTIVE` |
| `ACTIVE` | → `COMPLETED`, → `CANCELLED` |
| `COMPLETED` | (нет переходов) |
| `CANCELLED` | (нет переходов) |

### 2.6 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Группа не найдена | 404 | `resource-not-found` | `"StudyGroup с id {id} не найдена"` |
| Переход недопустим | 400 | `bad-request` | `"Переход из {currentStatus} в {newStatus} недопустим"` |
| Ошибки валидации | 400 | `validation-error` | Список нарушений |
| Нет авторизации | 401 | — | — |
| Нет прав доступа | 403 | — | — |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `GroupStatusUpdateRequest` | `dto/group/GroupStatusUpdateRequest.java` | DTO запроса на изменение статуса |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что добавить |
|-----------|------|-------------|
| `StudyGroupService` | `service/StudyGroupService.java` | Объявить метод `updateStatus(Long id, GroupStatusUpdateRequest request)` |
| `StudyGroupServiceImpl` | `service/impl/StudyGroupServiceImpl.java` | Реализовать метод с логикой статусной машины |
| `StudyGroupController` | `controller/StudyGroupController.java` | Добавить обработчик `PATCH /{id}/status` |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `StudyGroupRepository` | `repository/StudyGroupRepository.java` | Поиск и сохранение группы |
| `StudyGroupMapper` | `mapper/StudyGroupMapper.java` | Маппинг обновлённой сущности в DTO |
| `GroupStatus` | `entity/enums/GroupStatus.java` | Перечисление статусов для реализации матрицы переходов |
| `ResourceNotFoundException` | `exception/ResourceNotFoundException.java` | Если группа не найдена |
| `BadRequestException` | `exception/BadRequestException.java` | Если переход недопустим |

### 3.4 Поток данных

```
PATCH /api/v1/groups/{id}/status  {"status": "ACTIVE"}
           │
           ▼
  StudyGroupController.updateStatus(id, @Valid @RequestBody request)
           │
           ▼
  StudyGroupServiceImpl.updateStatus(id, request)
           │
           ├── studyGroupRepository.findById(id)
           │       └── пусто → throw ResourceNotFoundException("StudyGroup", id)
           │
           ├── isTransitionAllowed(currentStatus, newStatus)?
           │       └── нет → throw BadRequestException("Переход недопустим")
           │
           ├── group.setStatus(newStatus)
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

### 4.1 Создать `GroupStatusUpdateRequest`

Создай простой DTO в пакете `dto/group` с единственным полем — новым целевым статусом типа `GroupStatus`. Поле обязательно: без него запрос не имеет смысла. Добавь аннотацию `@NotNull` с русскоязычным сообщением об ошибке. Используй Lombok.

### 4.2 Реализовать логику проверки переходов

Это центральная часть задачи. Необходимо реализовать функцию, которая принимает текущий статус и целевой статус, и возвращает признак допустимости перехода.

Подумай, как лучше выразить матрицу допустимых переходов в коде без громоздких условных конструкций. Один из хороших подходов — определить матрицу допустимых переходов в виде `Map<GroupStatus, Set<GroupStatus>>`, где ключ — это текущий статус, а значение — множество допустимых следующих статусов. Такую карту удобно определить как константу — один раз, в одном месте, чтобы при изменении бизнес-логики статусной машины достаточно было поправить только эту константу.

Разреши только следующие переходы: из `DRAFT` можно перейти только в `ACTIVE`; из `ACTIVE` можно перейти в `COMPLETED` или `CANCELLED`; для `COMPLETED` и `CANCELLED` множество допустимых переходов пустое.

Проверку помести в приватный вспомогательный метод класса, чтобы не загромождать основной бизнес-метод деталями реализации.

### 4.3 Объявить метод в `StudyGroupService`

Добавь в интерфейс объявление метода `updateStatus`, принимающего идентификатор группы и объект `GroupStatusUpdateRequest`. Метод возвращает `StudyGroupResponse`.

### 4.4 Реализовать метод `updateStatus` в `StudyGroupServiceImpl`

Логика реализации относительно проста, но порядок шагов важен.

Первый шаг — загрузить группу из базы данных. Если не найдена — `ResourceNotFoundException`.

Второй шаг — получить текущий статус группы и целевой статус из запроса. Вызвать приватный метод проверки допустимости перехода из шага 4.2. Если переход недопустим — выбросить `BadRequestException` с сообщением, в котором явно указаны оба статуса: текущий и запрошенный. Это поможет разработчику клиентского приложения понять, что именно пошло не так.

Третий шаг — установить новый статус в сущности группы.

Четвёртый шаг — сохранить через репозиторий и вернуть результат через маппер.

Пометь метод аннотацией `@Transactional`.

### 4.5 Добавить обработчик в `StudyGroupController`

Добавь метод для обработки PATCH-запросов к пути `/{id}/status`. Метод принимает идентификатор группы через `@PathVariable` и тело запроса через `@RequestBody @Valid`. Возвращает HTTP 200 с телом `StudyGroupResponse`.

Защити через `@PreAuthorize` для ролей `ADMIN` и `MANAGER`. Добавь Swagger-аннотации с кодами ответов: 200, 400, 401, 403, 404.

---

## 5. Примеры запросов и ответов

### 5.1 Успешный перевод в ACTIVE

**Request:**
```http
PATCH /api/v1/groups/1/status
Content-Type: application/json
Authorization: Bearer {token}

{
  "status": "ACTIVE"
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "Java Backend — весна 2026",
  "course": {"id": 1, "name": "Java Backend Developer"},
  "teacher": {"id": 3, "firstName": "Игорь", "lastName": "Соколов"},
  "students": [],
  "startDate": "2026-06-01",
  "status": "ACTIVE",
  "createdAt": "2026-05-19T10:00:00",
  "updatedAt": "2026-05-19T11:00:00"
}
```

### 5.2 Недопустимый переход из DRAFT в COMPLETED

**Request:**
```http
PATCH /api/v1/groups/1/status
Content-Type: application/json
Authorization: Bearer {token}

{
  "status": "COMPLETED"
}
```

**Response (400 Bad Request):**
```json
{
  "type": "bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Переход из DRAFT в COMPLETED недопустим"
}
```

### 5.3 Попытка изменить статус финальной группы

**Response (400 Bad Request):**
```json
{
  "type": "bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Переход из COMPLETED в ACTIVE недопустим"
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`StudyGroupServiceImplTest`)

**Тест 1: DRAFT → ACTIVE (допустимый переход)**
- Группа со статусом `DRAFT`
- Запрос с новым статусом `ACTIVE`
- Проверить: статус группы изменился, возвращается ответ

**Тест 2: ACTIVE → COMPLETED (допустимый переход)**
- Проверить: переход применён

**Тест 3: ACTIVE → CANCELLED (допустимый переход)**
- Проверить: переход применён

**Тест 4: DRAFT → COMPLETED (недопустимый переход)**
- Проверить: выбрасывается `BadRequestException`
- Проверить: сообщение содержит оба статуса — DRAFT и COMPLETED

**Тест 5: COMPLETED → ACTIVE (переход из финального статуса)**
- Проверить: выбрасывается `BadRequestException`

**Тест 6: CANCELLED → любой статус (переход из финального статуса)**
- Проверить: выбрасывается `BadRequestException`

**Тест 7: группа не найдена (404)**
- `studyGroupRepository.findById(99L)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`

### 6.2 Интеграционные тесты (`StudyGroupControllerIntegrationTest`)

**Тест 1: DRAFT → ACTIVE (200)**
- Создать группу в статусе DRAFT
- Отправить PATCH с `status = ACTIVE`
- Проверить: HTTP 200, `$.status = "ACTIVE"`

**Тест 2: DRAFT → COMPLETED (400)**
- Отправить PATCH с `status = COMPLETED`
- Проверить: HTTP 400, `$.type = "bad-request"`

**Тест 3: перевод завершённой группы (400)**
- Создать группу в статусе COMPLETED
- Отправить PATCH с любым новым статусом
- Проверить: HTTP 400

**Тест 4: TEACHER не может изменить статус (403)**
- Отправить PATCH с токеном роли `TEACHER`
- Проверить: HTTP 403

**Тест 5: группа не найдена (404)**
- Проверить: HTTP 404, `$.type = "resource-not-found"`

---

## 7. Критерии успеха

- ✅ Создан `GroupStatusUpdateRequest` с аннотацией `@NotNull` на поле `status`
- ✅ Метод `updateStatus` добавлен в сервис и реализован
- ✅ Матрица допустимых переходов реализована в виде константы (Map или аналог)
- ✅ Допустимые переходы: DRAFT→ACTIVE, ACTIVE→COMPLETED, ACTIVE→CANCELLED
- ✅ Все остальные переходы → HTTP 400 с описанием текущего и целевого статуса
- ✅ Несуществующая группа → HTTP 404
- ✅ Эндпоинт доступен только `ADMIN` и `MANAGER`
- ✅ Метод помечен `@Transactional`
- ✅ Swagger UI отображает эндпоинт с кодами 200, 400, 401, 403, 404
- ✅ Unit-тесты: 7 сценариев, все зелёные
- ✅ Интеграционные тесты: 5 сценариев, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0033`, прошёл код-ревью

---