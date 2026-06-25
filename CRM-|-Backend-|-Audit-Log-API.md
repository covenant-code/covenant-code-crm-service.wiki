# Техническое задание: CRM | Backend | Audit Log API

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура](#3-архитектура)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов](#5-примеры-запросов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Предоставить REST API для просмотра истории действий: кто что делал, с какими объектами, в какое время. ADMIN видит всё, MANAGER — только действия своей команды над лидами и студентами.

**После выполнения:**
- `GET /api/v1/audit-log` — полный журнал с фильтрами (ADMIN)
- `GET /api/v1/leads/{id}/audit` — история изменений конкретного лида
- `GET /api/v1/students/{id}/audit` — история изменений студента

**Контекст:** задача выполняется после CCCRM-0078 (данные пишутся). Для фильтрации использует JPA Specification — тот же паттерн что в лидах и студентах (CCCRM-0017, CCCRM-0025).

---

## 2. Контракт API

### 2.1 GET /api/v1/audit-log — полный журнал

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/audit-log` |
| Аутентификация | Bearer JWT |
| Авторизация | `ADMIN` только |

**Query параметры:**

| Параметр | Тип | Описание | Пример |
|---------|-----|---------|--------|
| `entityType` | String | Тип сущности | `LEAD`, `STUDENT`, `USER` |
| `entityId` | Long | ID конкретной сущности | `42` |
| `action` | String | Тип действия | `STATUS_CHANGE`, `LOGIN` |
| `performedById` | Long | ID пользователя | `3` |
| `dateFrom` | String (ISO 8601) | С какой даты | `2026-06-01T00:00:00Z` |
| `dateTo` | String (ISO 8601) | По какую дату | `2026-06-30T23:59:59Z` |
| `page` | Integer | Номер страницы (default 0) | `0` |
| `size` | Integer | Размер страницы (default 20) | `20` |
| `sort` | String | Сортировка | `performedAt,desc` |

**Response 200 OK (Page<AuditLogResponse>):**
```json
{
  "content": [
    {
      "id": 47,
      "entityType": "LEAD",
      "entityId": 42,
      "action": "STATUS_CHANGE",
      "details": "Статус изменён: NEW → IN_PROGRESS",
      "oldValue": "NEW",
      "newValue": "IN_PROGRESS",
      "performedBy": {
        "id": 3,
        "fullName": "Анна Менеджер",
        "email": "anna@example.com"
      },
      "performedAt": "2026-06-25T10:30:00Z"
    }
  ],
  "totalElements": 142,
  "totalPages": 8,
  "size": 20,
  "number": 0
}
```

### 2.2 GET /api/v1/leads/{id}/audit — история лида

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/leads/{id}/audit` |
| Авторизация | `ADMIN`, `MANAGER` |

**Response 200 OK:** список `AuditLogResponse[]` (без пагинации — история одного лида обычно < 50 записей), отсортированный по `performedAt DESC`.

**Response 404:** лид с `{id}` не найден.

### 2.3 GET /api/v1/students/{id}/audit — история студента

Аналогично `/leads/{id}/audit`. Авторизация: `ADMIN`, `MANAGER`.

---

## 3. Архитектура

### 3.1 Новые компоненты

| Компонент | Путь | Описание |
|-----------|------|---------|
| `AuditLogController` | `controller/AuditLogController.java` | REST endpoints |
| `AuditLogQueryService` | `service/AuditLogQueryService.java` | Интерфейс запросов (read-only) |
| `AuditLogQueryServiceImpl` | `service/impl/AuditLogQueryServiceImpl.java` | JPA Spec + pagination |
| `AuditLogSpecifications` | `audit/AuditLogSpecifications.java` | JPA Specification predicates |
| `AuditLogResponse` | `dto/audit/AuditLogResponse.java` | DTO ответа |
| `AuditLogFilter` | `dto/audit/AuditLogFilter.java` | Query параметры (через @ModelAttribute) |
| `AuditLogMapper` | `mapper/AuditLogMapper.java` | MapStruct: Entity → Response |

### 3.2 AuditLogFilter DTO

```java
@Data
public class AuditLogFilter {
    private AuditEntityType entityType;
    private Long            entityId;
    private AuditAction     action;
    private Long            performedById;
    private Instant         dateFrom;
    private Instant         dateTo;
}
```

Принимается в контроллере через `@ModelAttribute`:
```java
@GetMapping
public Page<AuditLogResponse> getAll(
    @ModelAttribute AuditLogFilter filter,
    @PageableDefault(size = 20, sort = "performedAt", direction = Sort.Direction.DESC) Pageable pageable
)
```

### 3.3 AuditLogSpecifications

```java
public class AuditLogSpecifications {

    public static Specification<AuditLogEntity> byFilter(AuditLogFilter filter) {
        return Specification
            .where(byEntityType(filter.getEntityType()))
            .and(byEntityId(filter.getEntityId()))
            .and(byAction(filter.getAction()))
            .and(byPerformedBy(filter.getPerformedById()))
            .and(afterDate(filter.getDateFrom()))
            .and(beforeDate(filter.getDateTo()));
    }

    static Specification<AuditLogEntity> byEntityType(AuditEntityType type) {
        return (root, query, cb) ->
            type == null ? null : cb.equal(root.get("entityType"), type);
    }

    static Specification<AuditLogEntity> afterDate(Instant from) {
        return (root, query, cb) ->
            from == null ? null : cb.greaterThanOrEqualTo(root.get("performedAt"), from);
    }

    // ... аналогично для остальных фильтров
}
```

### 3.4 Разделение обязанностей: AuditLogService vs AuditLogQueryService

| Сервис | Ответственность |
|--------|---------------|
| `AuditLogService` | Запись событий (async, write-only) |
| `AuditLogQueryService` | Чтение и фильтрация (sync, read-only) |

Разделение важно: `AuditLogService.log()` — async (`@Async`), его нельзя использовать для синхронных запросов. `AuditLogQueryService` — синхронный, транзакция `readOnly=true`.

### 3.5 Добавить эндпоинты в LeadController и StudentController

```java
// LeadController
@GetMapping("/{id}/audit")
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
public List<AuditLogResponse> getLeadAudit(@PathVariable Long id) {
    leadService.findById(id);   // убедиться что лид существует → 404 если нет
    return auditLogQueryService.findByEntity(AuditEntityType.LEAD, id);
}
```

Аналогично для `StudentController`.

---

## 4. Алгоритм выполнения

1. Создать `AuditLogResponse` DTO и `AuditLogFilter`.
2. Создать `AuditLogMapper` (MapStruct): `AuditLogEntity` → `AuditLogResponse`.
3. Создать `AuditLogSpecifications` с предикатами для каждого фильтра.
4. Создать `AuditLogQueryService` интерфейс + `AuditLogQueryServiceImpl`.
5. Создать `AuditLogController` с тремя эндпоинтами.
6. Добавить `GET /{id}/audit` в `LeadController` и `StudentController`.
7. Убедиться что `AuditLogController` закрыт для `ADMIN` (`@PreAuthorize("hasRole('ADMIN')")`).

---

## 5. Примеры запросов

### 5.1 История всех действий за июнь 2026

```http
GET /api/v1/audit-log?dateFrom=2026-06-01T00:00:00Z&dateTo=2026-06-30T23:59:59Z&size=50
Authorization: Bearer eyJhbGci...
```

### 5.2 Все смены статуса лидов

```http
GET /api/v1/audit-log?entityType=LEAD&action=STATUS_CHANGE&sort=performedAt,desc
```

### 5.3 Что делал пользователь #3 за последнюю неделю

```http
GET /api/v1/audit-log?performedById=3&dateFrom=2026-06-18T00:00:00Z
```

### 5.4 История конкретного лида

```http
GET /api/v1/leads/42/audit
```

**Ожидаемый ответ:**
```json
[
  {
    "id": 52, "action": "STATUS_CHANGE",
    "details": "Статус изменён: IN_PROGRESS → CONVERTED_TO_STUDENT",
    "performedAt": "2026-06-25T14:00:00Z",
    "performedBy": { "fullName": "Анна Менеджер" }
  },
  {
    "id": 48, "action": "STATUS_CHANGE",
    "details": "Статус изменён: NEW → IN_PROGRESS",
    "performedAt": "2026-06-25T10:30:00Z",
    "performedBy": { "fullName": "Анна Менеджер" }
  },
  {
    "id": 42, "action": "CREATE",
    "details": "create #42",
    "performedAt": "2026-06-25T09:00:00Z",
    "performedBy": { "fullName": "Анна Менеджер" }
  }
]
```

Читается как хронологическая история: создан → перешёл в работу → конвертирован.

---

## 6. Требования к тестам

### 6.1 Unit-тест (`AuditLogQueryServiceImplTest`)

**Тест 1:** `findAll(filter с entityType=LEAD)` → репозиторий получает Specification с предикатом entityType  
**Тест 2:** `findByEntity(LEAD, 42L)` → возвращает только записи с `entityType=LEAD` и `entityId=42`  
**Тест 3:** пустой filter → возвращает все записи (без условий WHERE)

### 6.2 Интеграционный тест (`AuditLogControllerIntegrationTest`)

**Тест 1:** создать несколько событий → `GET /audit-log` (ADMIN) → возвращает все события  
**Тест 2:** `GET /audit-log?entityType=LEAD` → возвращает только события по лидам  
**Тест 3:** `GET /audit-log?performedById={managerId}` → только действия этого менеджера  
**Тест 4:** `GET /audit-log` от имени MANAGER → **403 Forbidden**  
**Тест 5:** `GET /leads/{id}/audit` → возвращает только события этого лида

---

## 7. Критерии успеха

- ✅ `GET /api/v1/audit-log` возвращает пагинированный список с фильтрами
- ✅ Фильтры работают: `entityType`, `entityId`, `action`, `performedById`, `dateFrom`, `dateTo`
- ✅ `GET /api/v1/leads/{id}/audit` возвращает историю лида (список, не пагинация)
- ✅ `GET /api/v1/students/{id}/audit` работает аналогично
- ✅ `GET /audit-log` от MANAGER или TEACHER → 403
- ✅ `GET /leads/{id}/audit` доступен ADMIN и MANAGER
- ✅ Сортировка по умолчанию: `performedAt DESC` (последние события первыми)
- ✅ Unit-тесты: 3 сценария, зелёные
- ✅ Интеграционные тесты: 5 сценариев, зелёные
- ✅ PR открыт на ветке `feature/CCCRM-0079`ъ