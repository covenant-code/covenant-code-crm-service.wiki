# Техническое задание: CRM | Backend | Список занятий (GET /api/v1/lessons)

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

Реализовать защищённый эндпоинт для получения постранично списка занятий с поддержкой динамической фильтрации. Администратор или менеджер должен иметь возможность фильтровать занятия по учебной группе, по преподавателю, а также по диапазону дат.

**Контекст:** это второй эндпоинт модуля `lessons`. Используй компоненты из задачи CCCRM-0037: `LessonRepository`, `LessonMapper`, `LessonService`, `LessonController`. Главная техническая сложность — правильно реализовать динамическую фильтрацию с произвольной комбинацией параметров, включая диапазон дат, через механизм JPA Specifications. Реализация аналогична CCCRM-0017 (список лидов) и CCCRM-0030 (список групп).

**Перед началом убедись, что задача CCCRM-0037 выполнена** — базовые компоненты модуля `lessons` должны существовать в проекте.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/lessons` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Роли `ADMIN`, `MANAGER` |

### 2.2 Параметры запроса (Query Parameters)

| Параметр | Тип | Обязательное | Описание |
|---------|-----|-------------|---------|
| `groupId` | Long | нет | Фильтр по ID учебной группы |
| `teacherId` | Long | нет | Фильтр по ID преподавателя |
| `dateFrom` | LocalDate | нет | Нижняя граница диапазона дат (включительно) |
| `dateTo` | LocalDate | нет | Верхняя граница диапазона дат (включительно) |
| `page` | Integer | нет | Номер страницы (начиная с 0), по умолчанию `0` |
| `size` | Integer | нет | Размер страницы, по умолчанию `20` |

### 2.3 Выходные данные — успех HTTP 200

**`Page<LessonResponse>`** — постраничный ответ Spring Data со стандартными полями: `content` (массив), `totalElements`, `totalPages`, `size`, `number`.

Каждый элемент `content` — объект `LessonResponse` из задачи CCCRM-0037.

### 2.4 Ошибочные ответы

| Ситуация | HTTP | Описание |
|---------|------|---------|
| Нет токена или токен недействителен | 401 | — |
| Роль не `ADMIN` и не `MANAGER` | 403 | — |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `LessonSpecifications` | `repository/LessonSpecifications.java` | Утилитный класс со статическими методами для построения JPA Specification |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что изменить |
|-----------|------|-------------|
| `LessonRepository` | `repository/LessonRepository.java` | Добавить расширение `JpaSpecificationExecutor<Lesson>` |
| `LessonService` | `service/LessonService.java` | Добавить метод `getAll(...)` |
| `LessonServiceImpl` | `service/impl/LessonServiceImpl.java` | Реализовать метод `getAll(...)` |
| `LessonController` | `controller/LessonController.java` | Добавить метод `getAll(...)` |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `LessonMapper` | `mapper/LessonMapper.java` | Маппинг `Lesson` → `LessonResponse` |
| `LessonResponse` | `dto/lesson/LessonResponse.java` | DTO ответа |

### 3.4 Поток данных

```
GET /api/v1/lessons?groupId=1&teacherId=3&dateFrom=2026-06-01&dateTo=2026-06-30&page=0&size=20
           │
           ▼
  LessonController.getAll(groupId, teacherId, dateFrom, dateTo, Pageable)
           │
           ▼
  LessonServiceImpl.getAll(groupId, teacherId, dateFrom, dateTo, pageable)
           │
           ├── Spec spec = Specification.where(null)
           ├── если groupId != null   → spec = spec.and(LessonSpecifications.byGroup(groupId))
           ├── если teacherId != null → spec = spec.and(LessonSpecifications.byTeacher(teacherId))
           ├── если dateFrom != null  → spec = spec.and(LessonSpecifications.fromDate(dateFrom))
           ├── если dateTo != null    → spec = spec.and(LessonSpecifications.toDate(dateTo))
           │
           ├── lessonRepository.findAll(spec, pageable) → Page<Lesson>
           │
           └── page.map(lessonMapper::toResponse) → Page<LessonResponse>
           │
           ▼
  HTTP 200 OK  {Page<LessonResponse>}
```

---

## 4. Алгоритм выполнения

### 4.1 Проблема динамической фильтрации с диапазоном дат

Прежде чем начать реализацию, осознай специфику этой задачи по сравнению с предыдущими задачами на фильтрацию. Помимо фильтров по идентификаторам группы и преподавателя, здесь добавляется диапазон дат — два параметра `dateFrom` и `dateTo`, каждый из которых может быть указан независимо. Это означает, что пользователь может запросить занятия начиная с определённой даты без ограничения сверху, или наоборот — все занятия до определённой даты, или занятия строго в рамках диапазона. Жёстко кодировать все комбинации в виде отдельных методов репозитория было бы нецелесообразно, поэтому JPA Specifications является здесь правильным решением.

### 4.2 Создать `LessonSpecifications`

Создай утилитный класс `LessonSpecifications` в пакете `repository`. Он содержит только статические фабричные методы, каждый из которых возвращает `Specification<Lesson>`.

Первый метод принимает `Long groupId` и строит условие равенства по полю `studyGroup.id`. Второй принимает `Long teacherId` и строит условие равенства по `teacher.id`. Третий принимает `LocalDate dateFrom` и строит условие «поле `lessonDate` >= dateFrom» — это нижняя граница диапазона включительно. Четвёртый принимает `LocalDate dateTo` и строит условие «поле `lessonDate` <= dateTo» — верхняя граница включительно.

При работе с полями связанных сущностей (`studyGroup.id`, `teacher.id`) используй метод `root.join()` или `root.get("studyGroup").get("id")` через JPA Criteria API, чтобы корректно сформировать условие по вложенному полю. Изучи, как именно `CriteriaBuilder` предоставляет методы `greaterThanOrEqualTo` и `lessThanOrEqualTo` для сравнения значений типа `Comparable` — они пригодятся для фильтрации по датам.

### 4.3 Расширить `LessonRepository`

Чтобы репозиторий поддерживал метод `findAll(Specification<Lesson>, Pageable)`, интерфейс `LessonRepository` должен дополнительно расширять `JpaSpecificationExecutor<Lesson>`. Это второй интерфейс помимо `JpaRepository<Lesson, Long>` — Java позволяет реализовывать несколько интерфейсов. После этого Spring Data JPA автоматически предоставит реализацию метода `findAll(spec, pageable)` без написания какого-либо дополнительного кода.

### 4.4 Реализовать метод `getAll` в сервисе

В методе `getAll` сервиса последовательно составь итоговую спецификацию. Начни с `Specification.where(null)` — это нейтральная отправная точка, не добавляющая никаких ограничений в запрос. Затем для каждого параметра, который не является `null`, добавляй соответствующую спецификацию через метод `and()`. Такой подход позволяет поддерживать любую комбинацию из четырёх параметров: все могут быть `null` (запрос вернёт все занятия), все могут быть заданы одновременно (максимально узкий результат), или любой промежуточный вариант.

Передай итоговую спецификацию и объект `Pageable` в `lessonRepository.findAll(spec, pageable)`. Полученную `Page<Lesson>` преобразуй в `Page<LessonResponse>` с помощью метода `page.map(lessonMapper::toResponse)` — этот способ конвертации сохраняет все метаданные пагинации (`totalElements`, `totalPages`, `size`, `number`).

Пометь метод аннотацией `@Transactional(readOnly = true)` — это оптимизация для операций чтения: Hibernate не будет отслеживать изменения загруженных сущностей, что снижает нагрузку на память и уменьшает количество лишних SQL-операций.

### 4.5 Добавить метод `getAll` в контроллер

В `LessonController` добавь метод, принимающий параметры запроса через аннотацию `@RequestParam(required = false)` для каждого фильтра и параметр `Pageable` — Spring MVC автоматически создаёт объект `Pageable` из параметров `page`, `size` и `sort` запроса. Ответ возвращается с кодом HTTP 200 (по умолчанию для GET-методов). Ограничение по ролям — `@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")`.

Добавь Swagger-документацию через `@Operation` с описанием всех параметров фильтрации и `@ApiResponses` с кодами 200, 401, 403.

---

## 5. Примеры запросов и ответов

### 5.1 Занятия конкретной группы за июнь

**Request:**
```http
GET /api/v1/lessons?groupId=1&dateFrom=2026-06-01&dateTo=2026-06-30&page=0&size=20
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 1,
      "studyGroup": { "id": 1, "name": "Java-группа июнь 2026" },
      "teacher": { "id": 3, "firstName": "Сергей", "lastName": "Иванов" },
      "topic": "Введение в Java",
      "description": null,
      "lessonDate": "2026-06-02",
      "startTime": "18:00",
      "endTime": "19:30",
      "createdAt": "2026-05-19T12:00:00",
      "updatedAt": "2026-05-19T12:00:00"
    }
  ],
  "totalElements": 1,
  "totalPages": 1,
  "size": 20,
  "number": 0
}
```

### 5.2 Все занятия без фильтров

**Request:**
```http
GET /api/v1/lessons?page=0&size=20
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):** аналогичная структура с `content` из всех занятий.

### 5.3 Занятия преподавателя начиная с определённой даты

**Request:**
```http
GET /api/v1/lessons?teacherId=3&dateFrom=2026-06-01
Authorization: Bearer eyJhbGci...
```

### 5.4 Нет совпадений — пустой список

**Response (200 OK):**
```json
{
  "content": [],
  "totalElements": 0,
  "totalPages": 0,
  "size": 20,
  "number": 0
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`LessonServiceImplTest`)

**Тест 1: без фильтров — возвращает все занятия постранично**
- `lessonRepository.findAll(any(Specification.class), any(Pageable.class))` → `Page` из двух занятий
- Проверить: метод вернул `Page` с двумя элементами

**Тест 2: с фильтрами `groupId` и `teacherId`**
- Убедиться, что `findAll(spec, pageable)` вызван один раз с ненулевой спецификацией

### 6.2 Интеграционные тесты (`LessonControllerIntegrationTest`)

**Тест 1: без фильтров — все занятия**
- Создать 3 занятия для разных групп
- GET без фильтров
- Проверить: HTTP 200, `$.totalElements = 3`

**Тест 2: фильтр по `groupId` — только занятия нужной группы**
- Создать 2 занятия для группы 1, 1 занятие для группы 2
- GET с `groupId=1`
- Проверить: HTTP 200, `$.totalElements = 2`

**Тест 3: фильтр по диапазону дат**
- Создать занятия на 2026-06-01, 2026-06-15, 2026-07-01
- GET с `dateFrom=2026-06-01&dateTo=2026-06-30`
- Проверить: `$.totalElements = 2`

**Тест 4: пользователь с ролью `TEACHER` → HTTP 403**
- Аутентифицироваться с токеном `TEACHER`
- GET `/api/v1/lessons`
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ Создан `LessonSpecifications` с методами `byGroup()`, `byTeacher()`, `fromDate()`, `toDate()`
- ✅ `LessonRepository` расширяет `JpaSpecificationExecutor<Lesson>`
- ✅ Все 4 фильтра работают независимо и в любых комбинациях
- ✅ `dateFrom` и `dateTo` являются включительными границами
- ✅ При отсутствии совпадений — пустой `content`, HTTP 200 (не 404)
- ✅ Метод `getAll` помечен `@Transactional(readOnly = true)`
- ✅ Пагинация работает корректно
- ✅ Доступ только для `ADMIN` и `MANAGER`
- ✅ Unit-тесты: 2 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0038`, прошёл код-ревью

---