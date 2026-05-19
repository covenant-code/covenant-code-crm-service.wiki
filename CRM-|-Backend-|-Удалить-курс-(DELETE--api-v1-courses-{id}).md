# Техническое задание: CRM | Backend | Удалить курс (DELETE /api/v1/courses/{id})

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

Реализовать эндпоинт удаления курса с защитой от нарушения целостности данных. Курс нельзя удалить, если у него есть активные учебные группы — это предотвращает появление «осиротевших» групп, которые ссылаются на несуществующий курс.

**Контекст:** задача вводит два важных паттерна. Первый — бизнес-правило на уровне приложения, не позволяющее удалить связанный ресурс. Второй — использование `ConflictException` для передачи клиенту понятной причины отказа. Эти паттерны будут повторяться во всех модулях CRM, где существуют зависимости между сущностями.

**Перед началом убедись, что задача CCCRM-0014 выполнена.** Также потребуется `ConflictException` из CCCRM-0006 и сущность `StudyGroup` с её статусами из CCCRM-0029. Если `StudyGroupRepository` ещё не создан — см. раздел 4.2.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `DELETE` |
| URL | `/api/v1/courses/{id}` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Только роль `ADMIN` |

### 2.2 Параметры пути

| Параметр | Тип | Описание |
|----------|-----|---------|
| `id` | Long | Идентификатор удаляемого курса |

### 2.3 Выходные данные — успех HTTP 204

Тело ответа **отсутствует**. HTTP 204 No Content означает, что операция выполнена успешно и возвращать нечего.

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Курс с таким `id` не найден | 404 | `resource-not-found` | `"Course with id {id} not found"` |
| У курса есть активные группы | 409 | `conflict` | `"Невозможно удалить курс: существуют активные учебные группы"` |
| Нет токена или токен недействителен | 401 | — | — |
| Роль не `ADMIN` | 403 | — | — |

---

## 3. Архитектура

### 3.1 Изменения в существующих компонентах

| Компонент | Путь | Что добавить |
|-----------|------|-------------|
| `CourseService` | `service/CourseService.java` | Метод `delete(Long id)` → `void` |
| `CourseServiceImpl` | `service/impl/CourseServiceImpl.java` | Реализация `delete`: проверка 404, проверка 409, удаление |
| `CourseController` | `controller/CourseController.java` | Метод `delete` с `@PathVariable` и `@ResponseStatus(NO_CONTENT)` |

### 3.2 Компонент для использования или создания

| Компонент | Путь | Статус |
|-----------|------|--------|
| `StudyGroupRepository` | `repository/StudyGroupRepository.java` | Создаётся в CCCRM-0029. Если ещё не существует — создай минимальную версию сейчас (см. 4.2) |
| `ConflictException` | `exception/ConflictException.java` | Уже создан в CCCRM-0006 |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Зачем нужен |
|-----------|-------------|
| `CourseRepository` | `findById` для проверки существования, `deleteById` для удаления |
| `ResourceNotFoundException` | Если курс не найден по `id` |
| `ConflictException` | Если у курса есть активные группы |

### 3.4 Поток данных

```
DELETE /api/v1/courses/1
           │
           ▼
  CourseController.delete(@PathVariable Long id)
           │
           ▼
  CourseServiceImpl.delete(id)
           │
           ├── courseRepository.findById(id)
           │       └── Optional.empty() → throw ResourceNotFoundException("Course", id)
           │
           ├── studyGroupRepository.existsByCourseIdAndStatus(id, GroupStatus.ACTIVE)
           │       └── true → throw ConflictException("Невозможно удалить курс: существуют активные учебные группы")
           │
           └── courseRepository.deleteById(id)
           │
           ▼
  HTTP 204 No Content  (тело отсутствует)
```

---

## 4. Алгоритм выполнения

### 4.1 Реализовать `delete` в `CourseServiceImpl`

**Файл:** `src/main/java/com/covenantcode/crm/service/impl/CourseServiceImpl.java`

Метод `delete` принимает `Long id` и возвращает `void`. Реализация состоит из трёх шагов, строго в указанном порядке.

Первый шаг — убедиться, что курс существует. Используй `courseRepository.findById(id)`: если курс не найден, выброси `ResourceNotFoundException`. Этот шаг важен, чтобы клиент получил 404, а не молчаливый «успех» при попытке удалить несуществующий ресурс.

Второй шаг — проверить бизнес-ограничение. Нельзя удалить курс, у которого есть активные учебные группы: студенты в таких группах продолжают обучение, и удаление курса сделает их записи бессмысленными. Это правило находится на уровне приложения поверх ограничений внешних ключей в БД — оно даёт клиенту понятное объяснение вместо ошибки базы данных. Если активные группы существуют, выброси `ConflictException` с понятным сообщением на русском языке.

Третий шаг — удалить курс через `courseRepository.deleteById(id)`.

Пометь метод аннотацией `@Transactional` (без `readOnly = true`) — здесь происходит изменение данных.

### 4.2 Работа со `StudyGroupRepository`

**Файл:** `src/main/java/com/covenantcode/crm/repository/StudyGroupRepository.java`

Для проверки активных групп нужен метод `existsByCourseIdAndStatus(Long courseId, GroupStatus status)`. Spring Data JPA сгенерирует его реализацию автоматически по имени: он вернёт `true`, если в таблице учебных групп найдена хотя бы одна запись с указанным `courseId` и статусом `ACTIVE`.

Если задача CCCRM-0029 ещё не выполнена и `StudyGroupRepository` не существует, создай его минимальную версию: интерфейс, расширяющий `JpaRepository<StudyGroup, Long>`, с объявлением только этого одного метода. Полноценная реализация репозитория будет дополнена в CCCRM-0029. Если `StudyGroupRepository` уже создан — просто добавь метод.

Как выбрать подход к проверке: метод `existsBy...` предпочтительнее `countBy...` или загрузки коллекции, потому что он прекращает поиск сразу при нахождении первой подходящей записи (`SELECT ... LIMIT 1`). Это эффективнее, когда нам важен лишь факт наличия.

Альтернативный вариант — написать запрос через аннотацию `@Query` с JPQL или SQL. Это уместно, когда имя метода становится слишком длинным или условие слишком сложным. Для нашего случая производного запроса достаточно.

### 4.3 Добавить метод в `CourseController`

**Файл:** `src/main/java/com/covenantcode/crm/controller/CourseController.java`

Добавь метод для обработки `DELETE /api/v1/courses/{id}`. Метод принимает `@PathVariable Long id` и ничего не возвращает (`void`). Код ответа HTTP 204 задаётся аннотацией `@ResponseStatus(HttpStatus.NO_CONTENT)` на методе — это корректный HTTP-код для DELETE: операция выполнена, тело ответа не требуется. Возврат 200 с пустым телом был бы семантически неточным.

Ограничение по ролям — только `ADMIN`. Используй `@PreAuthorize` с `hasRole()` (одна роль, не `hasAnyRole()`).

Добавь Swagger-документацию с кодами 204, 401, 403, 404, 409.

### 4.4 `deleteById` против `findById` + `delete`

Стандартный `courseRepository.deleteById(id)` выполняет удаление по первичному ключу. Если запись не найдена, он выбрасывает `EmptyResultDataAccessException`. Однако в нашем методе мы уже явно проверили существование через `findById` на первом шаге — поэтому `deleteById` выполнится без исключений.

Альтернативный подход — загрузить сущность через `findById`, а затем вызвать `delete(entity)`. Это удобно, когда перед удалением нужна сама сущность (например, для логирования или отправки события). В нашем случае подходит `deleteById`: объект уже был загружен для проверки, и повторная загрузка была бы избыточной, если хранить его в переменной после первого `findById`.

---

## 5. Примеры запросов и ответов

### 5.1 Успешное удаление — HTTP 204

**Request:**
```http
DELETE /api/v1/courses/3
Authorization: Bearer eyJhbGci...
```

**Response (204 No Content):**
```
(тело отсутствует)
```

### 5.2 Курс с активными группами — HTTP 409

**Request:**
```http
DELETE /api/v1/courses/1
Authorization: Bearer eyJhbGci...
```

**Response (409 Conflict):**
```json
{
  "type": "conflict",
  "title": "Conflict",
  "status": 409,
  "detail": "Невозможно удалить курс: существуют активные учебные группы"
}
```

### 5.3 Курс не найден — HTTP 404

**Request:**
```http
DELETE /api/v1/courses/999
Authorization: Bearer eyJhbGci...
```

**Response (404 Not Found):**
```json
{
  "type": "resource-not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "Course with id 999 not found"
}
```

### 5.4 Запрос от `MANAGER` — HTTP 403

**Request:**
```http
DELETE /api/v1/courses/1
Authorization: Bearer eyJhbGci...  (токен пользователя MANAGER)
```

**Response (403 Forbidden):**
```
(тело зависит от конфигурации Security)
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`CourseServiceImplTest`)

> Чистые unit-тесты с Mockito.

**Тест 1: успешное удаление — метод завершается без исключений**
- `courseRepository.findById(1L)` → существующий курс
- `studyGroupRepository.existsByCourseIdAndStatus(1L, ACTIVE)` → `false`
- Проверить: `courseRepository.deleteById(1L)` был вызван ровно один раз
- Проверить: метод завершился без исключений

**Тест 2: курс не найден — выбрасывается `ResourceNotFoundException`**
- `courseRepository.findById(999L)` → `Optional.empty()`
- Проверить: выбрасывается `ResourceNotFoundException`
- Проверить: `studyGroupRepository.existsByCourseIdAndStatus(...)` **не вызывался**
- Проверить: `courseRepository.deleteById(...)` **не вызывался**

**Тест 3: активные группы — выбрасывается `ConflictException`**
- `courseRepository.findById(1L)` → существующий курс
- `studyGroupRepository.existsByCourseIdAndStatus(1L, ACTIVE)` → `true`
- Проверить: выбрасывается `ConflictException`
- Проверить: `courseRepository.deleteById(...)` **не вызывался**

### 6.2 Интеграционные тесты (`CourseControllerIntegrationTest`)

> Наследовать от `BaseIntegrationTest`. Использовать `MockMvc`.

**Тест 1: успешное удаление — HTTP 204, курс больше не существует**
- Создать курс в БД без связанных активных групп
- Отправить DELETE с токеном `ADMIN`
- Проверить: HTTP 204
- Проверить: `courseRepository.findById(id)` возвращает `Optional.empty()` — запись удалена

**Тест 2: курс с активными группами — HTTP 409**
- Создать курс и связанную с ним активную группу в БД
- Отправить DELETE
- Проверить: HTTP 409
- Проверить: `$.type = "conflict"`
- Проверить: курс по-прежнему существует в БД

**Тест 3: курс не найден — HTTP 404**
- Отправить DELETE `/api/v1/courses/99999`
- Проверить: HTTP 404, `$.type = "resource-not-found"`

**Тест 4: запрос от `MANAGER` — HTTP 403**
- Отправить DELETE с токеном пользователя роли `MANAGER`
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ Метод `delete(Long id)` реализован в `CourseServiceImpl` с тремя шагами: 404-проверка, 409-проверка, удаление
- ✅ При успехе возвращается HTTP 204 без тела
- ✅ Если у курса есть активные учебные группы — выбрасывается `ConflictException`, клиент получает HTTP 409
- ✅ При несуществующем `id` — HTTP 404
- ✅ Доступ разрешён только для роли `ADMIN` — остальные получают 403
- ✅ `StudyGroupRepository` содержит метод `existsByCourseIdAndStatus(Long courseId, GroupStatus status)`
- ✅ Swagger UI отображает эндпоинт с кодами 204, 401, 403, 404, 409
- ✅ Unit-тесты: 3 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0015`, прошёл код-ревью

---