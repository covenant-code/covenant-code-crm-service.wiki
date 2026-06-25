# Техническое задание: CRM | Backend | Restore API и просмотр удалённых записей

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура Restore](#3-архитектура-restore)
4. [Интеграция с Audit Log](#4-интеграция-с-audit-log)
5. [Алгоритм выполнения](#5-алгоритм-выполнения)
6. [Примеры запросов](#6-примеры-запросов)
7. [Требования к тестам](#7-требования-к-тестам)
8. [Критерии успеха](#8-критерии-успеха)

---

## 1. Цель задачи

Реализовать API для восстановления мягко удалённых лидов и студентов, а также дать администратору возможность просматривать удалённые записи. Это второй шаг после CCCRM-0080 — теперь soft delete становится настоящим инструментом, а не просто «скрыть и забыть».

**После выполнения:**
- `POST /api/v1/leads/{id}/restore` — восстановить удалённый лид (ADMIN только)
- `GET /api/v1/leads?deleted=true` — список удалённых лидов (ADMIN только)
- `POST /api/v1/students/{id}/restore` — восстановить студента
- `GET /api/v1/students?deleted=true` — список удалённых студентов

---

## 2. Контракт API

### 2.1 POST /api/v1/leads/{id}/restore

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/leads/{id}/restore` |
| Аутентификация | Bearer JWT |
| Авторизация | `ADMIN` только |

**Response 200 OK:** восстановленный `LeadResponse` (поле `deletedAt` = null).

**Response 404:** лид не найден или не является мягко удалённым (уже живой).  
**Response 409 Conflict:** лид нельзя восстановить — email уже занят другим активным лидом.

### 2.2 GET /api/v1/leads?deleted=true — удалённые лиды (admin)

**Query:** добавить параметр `deleted` к существующему `GET /leads`:

| Параметр | Тип | Описание |
|---------|-----|---------|
| `deleted` | Boolean | `true` — только удалённые; `false` (default) — только живые |

**Response 200 OK:** `Page<LeadResponse>` с заполненным `deletedAt` у каждого элемента.

> **Важно:** `deleted=true` доступен только `ADMIN`. MANAGER получает 403, даже если передаёт этот параметр.

### 2.3 POST /api/v1/students/{id}/restore

Аналогично `/leads/{id}/restore`.

### 2.4 GET /api/v1/students?deleted=true

Аналогично `/leads?deleted=true`.

---

## 3. Архитектура Restore

### 3.1 Алгоритм восстановления

```
LeadService.restore(id):

1. Найти УДАЛЁННЫЙ лид:
   Optional<Lead> deleted = leadRepository.findDeletedById(id)
   → если empty: throw ResourceNotFoundException("Удалённый лид", id)

2. Проверить конфликт уникальных полей:
   → Если у лида есть email: проверить что нет живого лида с таким email
   → если есть: throw ConflictException("Email уже занят активным лидом")

3. Восстановить: leadRepository.restoreById(id)

4. Записать в Audit Log (если CCCRM-0078 реализован):
   auditLogService.log(LEAD, id, AuditAction.RESTORE, "Лид восстановлен", null, null)

5. Вернуть LeadResponse (загрузить свежую запись: findById(id))
```

### 3.2 Почему `restoreById` — native query

`@SQLRestriction("deleted_at IS NULL")` фильтрует сущность на уровне Hibernate. Чтобы обновить запись, которая не видна через Hibernate, нужен нативный SQL:

```java
@Modifying
@Transactional
@Query(value = "UPDATE leads SET deleted_at = NULL WHERE id = :id AND deleted_at IS NOT NULL",
       nativeQuery = true)
int restoreById(@Param("id") Long id);
// возвращает количество обновлённых строк: 1 = успех, 0 = уже живой или не существует
```

### 3.3 Отображение удалённых записей в GET /leads

**Текущее поведение:** `@SQLRestriction` фильтрует удалённые записи во всех запросах.

**Для `deleted=true`:** нужно обойти `@SQLRestriction`. Два подхода:

**Подход A — отдельный нативный query (рекомендуется):**
```java
// В LeadRepository:
@Query(value = "SELECT * FROM leads WHERE deleted_at IS NOT NULL ORDER BY deleted_at DESC",
       nativeQuery = true)
List<Lead> findAllDeleted();

// Для пагинации с нативным SQL:
@Query(value = "SELECT * FROM leads WHERE deleted_at IS NOT NULL",
       countQuery = "SELECT COUNT(*) FROM leads WHERE deleted_at IS NOT NULL",
       nativeQuery = true)
Page<Lead> findAllDeleted(Pageable pageable);
```

**Подход B — Hibernate `@Filter` вместо `@SQLRestriction`:**
```java
// На entity:
@FilterDef(name = "softDeleteFilter",
           defaultCondition = "deleted_at IS NULL")
@Filter(name = "softDeleteFilter")

// В сервисе для admin-запроса: временно отключить фильтр
EntityManager em;

Session session = em.unwrap(Session.class);
session.disableFilter("softDeleteFilter");
// ... выполнить запрос ...
session.enableFilter("softDeleteFilter");
```

Подход A — проще, не требует переписывать entity. Использовать его.

### 3.4 Изменения в контроллерах

```java
// LeadController:
@GetMapping
public Page<LeadResponse> getAll(
    @ModelAttribute LeadFilter filter,
    @RequestParam(defaultValue = "false") boolean deleted,  // ← новый параметр
    Pageable pageable,
    Authentication auth
) {
    // deleted=true доступен только ADMIN
    if (deleted) {
        if (!hasRole(auth, "ADMIN")) throw new ForbiddenException("Только ADMIN может просматривать удалённые записи");
        return leadService.findAllDeleted(pageable);
    }
    return leadService.findAll(filter, pageable);
}

@PostMapping("/{id}/restore")
@PreAuthorize("hasRole('ADMIN')")
public LeadResponse restore(@PathVariable Long id) {
    return leadService.restore(id);
}
```

---

## 4. Интеграция с Audit Log

### 4.1 Добавить RESTORE в AuditAction enum

```java
public enum AuditAction {
    CREATE, UPDATE, DELETE, STATUS_CHANGE, CONVERT,
    RESTORE,            // ← добавить
    LOGIN, LOGOUT, ACCESS_DENIED
}
```

### 4.2 Логирование в LeadServiceImpl

```java
// В методе delete():
// БЫЛО: auditLogService.log(LEAD, id, DELETE, ...)
// Ничего не менять — soft delete = логируется как DELETE, это правильно

// Новый метод restore():
public LeadResponse restore(Long id) {
    Lead deleted = leadRepository.findDeletedById(id)
        .orElseThrow(() -> new ResourceNotFoundException("Удалённый лид", id));

    // Проверить конфликты
    checkUniqueConstraintsForRestore(deleted);

    leadRepository.restoreById(id);

    auditLogService.log(
        AuditEntityType.LEAD, id, AuditAction.RESTORE,
        "Лид восстановлен",
        null, null
    );

    return leadMapper.toResponse(leadRepository.findById(id).orElseThrow());
}
```

### 4.3 Полная история лида с Restore

```sql
SELECT action, details, performed_at, performed_by_id
FROM audit_log
WHERE entity_type = 'LEAD' AND entity_id = 42
ORDER BY performed_at;
```

```
CREATE  | create #42                              | 2026-06-01 09:00
UPDATE  | Данные обновлены                        | 2026-06-05 11:30
STATUS_CHANGE | Статус: NEW → IN_PROGRESS          | 2026-06-10 14:00
DELETE  | Лид удалён: Иван Петров                 | 2026-06-20 16:30 ← soft delete
RESTORE | Лид восстановлен                        | 2026-06-21 09:15 ← восстановлен
```

Полная, честная история — даже факт удаления и восстановления зафиксирован.

---

## 5. Алгоритм выполнения

1. Добавить `RESTORE` в `AuditAction` enum (только если CCCRM-0076 реализован).
2. Добавить в `LeadRepository`:
   - `findDeletedById(id)` — нативный SELECT
   - `findAllDeleted(pageable)` — нативный SELECT с пагинацией
   - `restoreById(id)` — нативный UPDATE
3. Реализовать `LeadService.restore(id)` и `LeadService.findAllDeleted(pageable)`.
4. Обновить `LeadController`:
   - Добавить параметр `deleted` в `GET /leads`
   - Добавить `POST /{id}/restore`
5. Повторить для `StudentRepository`, `StudentService`, `StudentController`.
6. Убедиться что `deleted=true` без `ADMIN` роли → 403.

---

## 6. Примеры запросов

### 6.1 Восстановить случайно удалённый лид

```http
POST /api/v1/leads/42/restore
Authorization: Bearer eyJhbGci...
```

```json
HTTP 200 OK
{
  "id": 42,
  "firstName": "Иван",
  "lastName": "Петров",
  "status": "IN_PROGRESS",
  "deletedAt": null,
  ...
}
```

### 6.2 Просмотр корзины — все удалённые лиды

```http
GET /api/v1/leads?deleted=true&page=0&size=20&sort=deletedAt,desc
Authorization: Bearer eyJhbGci... (ADMIN)
```

```json
HTTP 200 OK
{
  "content": [
    {
      "id": 42,
      "firstName": "Иван",
      "lastName": "Петров",
      "deletedAt": "2026-06-20T16:30:00Z",
      ...
    }
  ],
  "totalElements": 7,
  "totalPages": 1
}
```

### 6.3 Попытка восстановить от MANAGER

```http
POST /api/v1/leads/42/restore
Authorization: Bearer eyJhbGci... (MANAGER token)
```

```json
HTTP 403 Forbidden
{ "type": "forbidden", "detail": "Доступ запрещён" }
```

---

## 7. Требования к тестам

### 7.1 Интеграционный тест (`LeadRestoreIntegrationTest`)

**Тест 1: полный цикл soft delete + restore**
1. Создать лид
2. `DELETE /leads/{id}` → 204
3. `GET /leads/{id}` → 404
4. `POST /leads/{id}/restore` → 200, `deletedAt: null`
5. `GET /leads/{id}` → 200 (лид снова доступен)

**Тест 2: restore несуществующего или живого лида → 404**

**Тест 3: `GET /leads?deleted=true` (ADMIN) → содержит удалённые записи**

**Тест 4: `GET /leads?deleted=true` (MANAGER) → 403 Forbidden**

**Тест 5: restore при конфликте email (если применимо) → 409 Conflict**

---

## 8. Критерии успеха

- ✅ `POST /leads/{id}/restore` восстанавливает мягко удалённый лид (только ADMIN)
- ✅ После restore `GET /leads/{id}` → 200 (не 404)
- ✅ `GET /leads?deleted=true` → список с `deletedAt` заполненным (только ADMIN)
- ✅ `GET /leads?deleted=true` от MANAGER/TEACHER → 403
- ✅ Restore несуществующего или уже живого лида → 404
- ✅ Audit Log пишет `RESTORE` событие при восстановлении (если CCCRM-0076–0078 выполнены)
- ✅ Аналогично реализовано для Student
- ✅ Интеграционные тесты: 5 сценариев, зелёные
- ✅ PR открыт на ветке `feature/CCCRM-0081`