# Техническое задание: CRM | Backend | Список учебных групп (GET /api/v1/groups)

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

Реализовать защищённый эндпоинт для получения постраничного списка учебных групп с поддержкой динамической фильтрации. Администратор и менеджер должны иметь возможность фильтровать группы по курсу, учителю и статусу в любой их комбинации, а также получать большой список постранично.

**Контекст:** задача является вторым эндпоинтом модуля `groups` и опирается на инфраструктуру, созданную в CCCRM-0029. Компоненты `StudyGroupController`, `StudyGroupService`, `StudyGroupServiceImpl`, `StudyGroupRepository`, `StudyGroupMapper` и все DTO должны уже существовать. Главная техническая задача этого эндпоинта — правильно реализовать динамическую фильтрацию, аналогично тому, как это сделано в CCCRM-0017 для лидов: через механизм JPA Specification.

**Перед началом убедись, что задача CCCRM-0029 выполнена.**

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/groups` |
| Аутентификация | Bearer JWT |
| Доступные роли | `ADMIN`, `MANAGER` |

### 2.2 Query-параметры

| Параметр | Тип | Обязательное | Описание |
|---------|-----|-------------|---------|
| `courseId` | Long | нет | Фильтр по ID курса |
| `teacherId` | Long | нет | Фильтр по ID учителя |
| `status` | GroupStatus | нет | Фильтр по статусу: `DRAFT`, `ACTIVE`, `COMPLETED`, `CANCELLED` |
| `page` | Integer | нет | Номер страницы (начиная с 0), по умолчанию `0` |
| `size` | Integer | нет | Размер страницы, по умолчанию `20` |

### 2.3 Выходные данные — успех HTTP 200

**`Page<StudyGroupResponse>`** — постраничный ответ Spring Data со стандартными полями: `content`, `totalElements`, `totalPages`, `size`, `number`.

Каждый элемент `content` — объект `StudyGroupResponse` из CCCRM-0029.

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `detail` |
|---------|------|---------|
| Нет авторизации | 401 | — |
| Нет прав доступа | 403 | — |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `StudyGroupSpecifications` | `repository/specification/StudyGroupSpecifications.java` | Утилитный класс со статическими методами построения Specification |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что добавить |
|-----------|------|-------------|
| `StudyGroupRepository` | `repository/StudyGroupRepository.java` | Расширить `JpaSpecificationExecutor<StudyGroup>` |
| `StudyGroupService` | `service/StudyGroupService.java` | Объявить метод `getAll(Long courseId, Long teacherId, GroupStatus status, Pageable pageable)` |
| `StudyGroupServiceImpl` | `service/impl/StudyGroupServiceImpl.java` | Реализовать метод `getAll` |
| `StudyGroupController` | `controller/StudyGroupController.java` | Добавить обработчик `GET /` с параметрами фильтрации |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `StudyGroupMapper` | `mapper/StudyGroupMapper.java` | Маппинг страницы сущностей в страницу DTO |
| `StudyGroupResponse` | `dto/group/StudyGroupResponse.java` | DTO элементов постраничного ответа |
| `GroupStatus` | `entity/enums/GroupStatus.java` | Тип параметра фильтрации по статусу |

### 3.4 Поток данных

```
GET /api/v1/groups?courseId=1&status=ACTIVE&page=0&size=20
           │
           ▼
  StudyGroupController.getAll(courseId, teacherId, status, pageable)
           │
           ▼
  StudyGroupServiceImpl.getAll(courseId, teacherId, status, pageable)
           │
           ├── StudyGroupSpecifications.byCourseId(courseId)    — если != null
           ├── StudyGroupSpecifications.byTeacherId(teacherId)  — если != null
           ├── StudyGroupSpecifications.byStatus(status)        — если != null
           │
           ├── объединить все Specification через and()
           │
           ├── studyGroupRepository.findAll(spec, pageable)
           │
           └── mapper.toResponse(page)
           │
           ▼
  HTTP 200 OK  Page<StudyGroupResponse>
```

---

## 4. Алгоритм выполнения

### 4.1 Расширить `StudyGroupRepository`

Открой `StudyGroupRepository` и добавь к нему второй родительский интерфейс — `JpaSpecificationExecutor<StudyGroup>`. Это стандартный интерфейс Spring Data JPA, который добавляет в репозиторий перегруженные методы `findAll`, принимающие объект `Specification`. После этого изменения репозиторий будет поддерживать как обычные запросы, так и динамические запросы на основе спецификаций.

Важно: добавление `JpaSpecificationExecutor` не конфликтует с существующим `JpaRepository` — оба интерфейса могут присутствовать одновременно.

### 4.2 Создать `StudyGroupSpecifications`

Создай утилитный класс в пакете `repository/specification`. Класс должен содержать набор статических методов, каждый из которых возвращает объект `Specification<StudyGroup>`. Подход полностью аналогичен тому, что реализован для лидов в CCCRM-0017 — изучи этот класс как образец.

Первый метод фильтрует группы по идентификатору курса. Внутри спецификации нужно сформировать условие, сравнивающее поле `course.id` сущности `StudyGroup` с переданным значением. Используй механизм Join через корень запроса (Root) для обращения к вложенной сущности, либо простое обращение к атрибуту через точечный путь — в зависимости от того, как настроена схема связи.

Второй метод фильтрует по идентификатору учителя аналогичным образом — поле `teacher.id`.

Третий метод фильтрует по статусу группы — поле `status` сущности напрямую сравнивается с переданным значением перечисления.

Каждый метод должен корректно обрабатывать `null`: если переданное значение равно `null`, спецификация должна возвращать условие "всегда истина" (так называемый `conjunction`), чтобы она не влияла на итоговый запрос при объединении через `and`.

### 4.3 Объявить метод в `StudyGroupService`

Добавь в интерфейс объявление метода для получения постраничного списка групп. Метод принимает параметры фильтрации (`courseId`, `teacherId`, `status`) и объект `Pageable` для управления пагинацией. Возвращает `Page<StudyGroupResponse>`.

### 4.4 Реализовать метод `getAll` в `StudyGroupServiceImpl`

Реализация метода должна выполнить следующее: собрать все переданные параметры в единую составную спецификацию через метод `and`, после чего вызвать `studyGroupRepository.findAll(spec, pageable)`. Результат — страница сущностей `StudyGroup` — необходимо преобразовать в страницу `StudyGroupResponse`. Для трансформации страницы используй метод `map` объекта `Page`, передав ссылку на метод маппера — это удобный функциональный способ применить преобразование к каждому элементу страницы без явного цикла.

### 4.5 Добавить обработчик в `StudyGroupController`

Добавь метод в контроллер для обработки GET-запросов к корню маппинга. Параметры фильтрации принимаются через `@RequestParam` с атрибутом `required = false`. Параметры пагинации (`page`, `size`) принимаются через объект `Pageable`, который Spring автоматически собирает из query-параметров, если в контроллере правильно настроена поддержка пагинации через `@PageableDefault` или аналог.

Защити метод через `@PreAuthorize` для ролей `ADMIN` и `MANAGER`.

Добавь Swagger-документацию с описанием параметров и кодов ответов: 200, 401, 403.

---

## 5. Примеры запросов и ответов

### 5.1 Запрос без фильтров (все группы)

**Request:**
```http
GET /api/v1/groups?page=0&size=5
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 1,
      "name": "Java Backend — весна 2026",
      "course": {"id": 1, "name": "Java Backend Developer"},
      "teacher": {"id": 3, "firstName": "Игорь", "lastName": "Соколов"},
      "students": [],
      "startDate": "2026-06-01",
      "status": "DRAFT",
      "createdAt": "2026-05-19T10:00:00",
      "updatedAt": "2026-05-19T10:00:00"
    }
  ],
  "totalElements": 1,
  "totalPages": 1,
  "size": 5,
  "number": 0
}
```

### 5.2 Запрос с фильтром по статусу

**Request:**
```http
GET /api/v1/groups?status=ACTIVE&page=0&size=20
Authorization: Bearer {token}
```

### 5.3 Комбинация фильтров

**Request:**
```http
GET /api/v1/groups?courseId=1&teacherId=3&status=DRAFT
Authorization: Bearer {token}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`StudyGroupServiceImplTest`)

**Тест 1: список без фильтров**
- `studyGroupRepository.findAll(any(Specification.class), any(Pageable.class))` → страница с одной группой
- Проверить: возвращается `Page<StudyGroupResponse>` с одним элементом

**Тест 2: фильтрация по статусу**
- Передать `status = ACTIVE`
- Проверить: репозиторий вызван с ненулевой спецификацией

**Тест 3: пустой результат**
- Репозиторий возвращает пустую страницу
- Проверить: возвращается `Page.empty()`, исключений нет

### 6.2 Интеграционные тесты (`StudyGroupControllerIntegrationTest`)

**Тест 1: список без фильтров (200)**
- Создать в БД 3 группы с разными статусами
- Отправить GET без параметров с токеном ADMIN
- Проверить: HTTP 200, `$.totalElements = 3`

**Тест 2: фильтр по courseId**
- Создать группы с разными курсами
- Отправить GET с `courseId=X`
- Проверить: в `$.content` только группы нужного курса

**Тест 3: фильтр по status**
- Создать группы со статусами DRAFT и ACTIVE
- Отправить GET с `status=ACTIVE`
- Проверить: только ACTIVE группы в ответе

**Тест 4: пагинация**
- Создать 5 групп
- Отправить GET с `page=0&size=2`
- Проверить: `$.content` содержит 2 элемента, `$.totalElements = 5`

**Тест 5: TEACHER не может видеть список групп (403)**
- Отправить GET с токеном роли `TEACHER`
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ `StudyGroupRepository` расширяет `JpaSpecificationExecutor<StudyGroup>`
- ✅ Создан `StudyGroupSpecifications` с методами для фильтрации по `courseId`, `teacherId`, `status`
- ✅ Каждый метод спецификации корректно обрабатывает `null` (не применяет фильтр)
- ✅ Метод `getAll` добавлен в `StudyGroupService` и реализован в `StudyGroupServiceImpl`
- ✅ Эндпоинт `GET /api/v1/groups` доступен только ролям `ADMIN` и `MANAGER`
- ✅ Ответ — `Page<StudyGroupResponse>` с корректными полями пагинации
- ✅ Все комбинации фильтров работают корректно
- ✅ Swagger UI отображает эндпоинт с кодами 200, 401, 403
- ✅ Unit-тесты: 3 сценария, все зелёные
- ✅ Интеграционные тесты: 5 сценариев, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0030`, прошёл код-ревью

---