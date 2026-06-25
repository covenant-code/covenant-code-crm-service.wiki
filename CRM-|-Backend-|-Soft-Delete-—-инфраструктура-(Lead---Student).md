# Техническое задание: CRM | Backend | Soft Delete — инфраструктура (Lead + Student)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Зачем Soft Delete](#2-зачем-soft-delete)
3. [Как работает Soft Delete в Hibernate](#3-как-работает-soft-delete-в-hibernate)
4. [Реализация для Lead и Student](#4-реализация-для-lead-и-student)
5. [Алгоритм выполнения](#5-алгоритм-выполнения)
6. [Подводные камни](#6-подводные-камни)
7. [Требования к тестам](#7-требования-к-тестам)
8. [Критерии успеха](#8-критерии-успеха)

---

## 1. Цель задачи

Реализовать механизм мягкого удаления для сущностей `Lead` и `Student`: вместо физического `DELETE FROM leads WHERE id = ?` Hibernate выполняет `UPDATE leads SET deleted_at = NOW() WHERE id = ?`. Удалённые записи остаются в базе, но не видны через обычные запросы.

**Контекст:** это независимая задача, не требует Redis, RabbitMQ, MinIO. Предпочтительно выполнять после CCCRM-0016 (Lead CRUD) и CCCRM-0024 (Student CRUD). При наличии Audit Log (CCCRM-0076) — удаление должно логироваться как `DELETE`, восстановление (CCCRM-0081) — как `RESTORE`.

---

## 2. Зачем Soft Delete

### Почему данные нельзя просто удалять

**Ситуация 1: менеджер случайно удалил лид**
- Hard delete → данные потеряны навсегда, клиент потерян
- Soft delete → `DELETE /leads/42` → статус 204 (как ожидалось) → через 5 минут: `POST /leads/42/restore` → данные восстановлены

**Ситуация 2: финансовые расчёты**
- Студент оплатил курс в январе → в марте его удалили из системы
- Hard delete → история оплат без студента (inconsistent FK), отчёты ломаются
- Soft delete → студент помечен как удалённый, история оплат сохраняется и связи целы

**Ситуация 3: юридические требования**
- ФЗ-152, GDPR: персональные данные нужно хранить X лет после завершения отношений
- Hard delete → нарушение закона
- Soft delete → данные хранятся, но не обрабатываются в бизнес-процессах

**Ситуация 4: аналитика**
- «Сколько лидов потеряли за год?» — нужны данные об отклонённых и удалённых лидах
- Hard delete → эти данные недоступны для анализа

### Компромисс Soft Delete

| | Hard Delete | Soft Delete |
|---|---|---|
| Данные | Теряются | Сохраняются |
| Восстановление | Невозможно | `UPDATE deleted_at = NULL` |
| Размер БД | Уменьшается | Растёт (нужен архив/TTL) |
| Уникальные индексы | Работают сразу | Требуют partial index |
| Сложность кода | Нет | Нужны фильтры везде |
| Запросы | Просты | Всегда нужен `WHERE deleted_at IS NULL` |

---

## 3. Как работает Soft Delete в Hibernate

### 3.1 @SQLDelete — переопределить DELETE запрос

```java
@SQLDelete(sql = "UPDATE leads SET deleted_at = NOW() WHERE id = ?")
```

Когда Spring Data вызывает `leadRepository.delete(lead)` или `leadRepository.deleteById(id)`:
- **Без** `@SQLDelete`: Hibernate выполняет `DELETE FROM leads WHERE id = ?`
- **С** `@SQLDelete`: Hibernate выполняет `UPDATE leads SET deleted_at = NOW() WHERE id = ?`

Один атрибут — полностью меняет поведение удаления. Сервис, контроллер, тесты — ничего не меняется.

### 3.2 @SQLRestriction — фильтр по умолчанию (Hibernate 6.x)

```java
@SQLRestriction("deleted_at IS NULL")
```

Hibernate автоматически добавляет это условие ко **всем** запросам через этот entity:
- `findById(42)` → `SELECT * FROM leads WHERE id = 42 AND deleted_at IS NULL`
- `findAll()` → `SELECT * FROM leads WHERE deleted_at IS NULL`
- `findByStatus(NEW)` → `SELECT * FROM leads WHERE status = 'NEW' AND deleted_at IS NULL`

> **Версионное замечание:** `@Where` (старый вариант) помечен устаревшим в Hibernate 6.x. Используй `@SQLRestriction` — он входит в Spring Boot 3.x / Hibernate 6.x без дополнительных зависимостей.

### 3.3 Что происходит с findById после soft delete

```
DELETE /leads/42
  → leadRepository.deleteById(42)
  → Hibernate: UPDATE leads SET deleted_at = NOW() WHERE id = 42
  → 204 No Content ✅

GET /leads/42
  → leadRepository.findById(42)
  → Hibernate: SELECT * FROM leads WHERE id = 42 AND deleted_at IS NULL
  → Optional.empty() (запись есть в БД, но deleted_at заполнен!)
  → LeadService: throw ResourceNotFoundException("Lead", 42)
  → 404 Not Found ✅
```

Это корректное поведение: клиент не должен видеть удалённый ресурс через обычный API. Для восстановления — отдельный endpoint (CCCRM-0081).

---

## 4. Реализация для Lead и Student

### 4.1 Миграция V17

**Файл:** `V17__add_soft_delete.sql`

```sql
-- Lead
ALTER TABLE leads
    ADD COLUMN IF NOT EXISTS deleted_at TIMESTAMPTZ;

-- Student
ALTER TABLE students
    ADD COLUMN IF NOT EXISTS deleted_at TIMESTAMPTZ;

-- Частичный индекс: индексирует только НЕудалённые записи
-- Запросы с WHERE deleted_at IS NULL используют этот индекс
-- Размер индекса не растёт по мере накопления удалённых записей
CREATE INDEX idx_leads_not_deleted     ON leads    (id) WHERE deleted_at IS NULL;
CREATE INDEX idx_students_not_deleted  ON students (id) WHERE deleted_at IS NULL;

-- Индекс для admin-запросов по удалённым записям
CREATE INDEX idx_leads_deleted_at     ON leads    (deleted_at) WHERE deleted_at IS NOT NULL;
CREATE INDEX idx_students_deleted_at  ON students (deleted_at) WHERE deleted_at IS NOT NULL;
```

**Почему частичный индекс (Partial Index):** обычный индекс на `deleted_at` включает все строки, в том числе `NULL`. Частичный индекс `WHERE deleted_at IS NULL` содержит только живые записи — он меньше, быстрее и не деградирует при накоплении удалённых данных.

### 4.2 Lead entity — добавить аннотации и поле

```java
@Entity
@Table(name = "leads")
@SQLDelete(sql = "UPDATE leads SET deleted_at = NOW() WHERE id = ?")
@SQLRestriction("deleted_at IS NULL")
@Data
public class Lead {

    // ... существующие поля ...

    @Column(name = "deleted_at")
    private Instant deletedAt;   // null = живой, NOT NULL = удалён
}
```

**Всего два атрибута класса меняют поведение всего CRUD.** Контроллер, сервис, остальные тесты — ничего не трогаем.

### 4.3 Student entity — аналогично

```java
@Entity
@Table(name = "students")
@SQLDelete(sql = "UPDATE students SET deleted_at = NOW() WHERE id = ?")
@SQLRestriction("deleted_at IS NULL")
@Data
public class Student {
    // ...
    @Column(name = "deleted_at")
    private Instant deletedAt;
}
```

### 4.4 LeadResponse / StudentResponse — добавить поле

```java
@Data
public class LeadResponse {
    // ... существующие поля ...
    private Instant deletedAt;   // null для живых записей; не null только в admin-ответах
}
```

Для обычного API `deletedAt` всегда будет `null` (благодаря `@SQLRestriction`). Поле нужно для admin-ответов (CCCRM-0081).

### 4.5 LeadRepository — добавить методы для работы с удалёнными

```java
public interface LeadRepository extends JpaRepository<Lead, Long>,
                                        JpaSpecificationExecutor<Lead> {

    // Найти УДАЛЁННУЮ запись (обходит @SQLRestriction через нативный SQL)
    @Query(value = "SELECT * FROM leads WHERE id = :id AND deleted_at IS NOT NULL",
           nativeQuery = true)
    Optional<Lead> findDeletedById(@Param("id") Long id);

    // Все удалённые записи (для admin)
    @Query(value = "SELECT * FROM leads WHERE deleted_at IS NOT NULL ORDER BY deleted_at DESC",
           nativeQuery = true)
    List<Lead> findAllDeleted();

    // Восстановить (обнулить deleted_at)
    @Modifying
    @Query(value = "UPDATE leads SET deleted_at = NULL WHERE id = :id",
           nativeQuery = true)
    int restoreById(@Param("id") Long id);
}
```

**Почему `nativeQuery = true`:** JPQL (`SELECT l FROM Lead l WHERE l.id = :id`) по-прежнему применяет `@SQLRestriction`. Нативный SQL работает напрямую с таблицей, минуя Hibernate-фильтры.

---

## 5. Алгоритм выполнения

1. Создать `V17__add_soft_delete.sql` — поля `deleted_at` и индексы.
2. Добавить в `Lead`: `@SQLDelete`, `@SQLRestriction`, поле `deletedAt`.
3. Добавить в `Student`: аналогично.
4. Добавить в `LeadRepository` нативные методы.
5. Добавить в `StudentRepository` нативные методы.
6. Добавить `deletedAt` в `LeadResponse` и `StudentResponse` (nullable).
7. Запустить интеграционные тесты — убедиться что существующие тесты проходят.
8. Проверить: `DELETE /leads/{id}` → 204; `GET /leads/{id}` → 404; запись в БД сохранилась с заполненным `deleted_at`.

---

## 6. Подводные камни

### Уникальные индексы конфликтуют с Soft Delete

**Проблема:**
```sql
CREATE UNIQUE INDEX ON leads (email);
-- email a@b.com → удалён (deleted_at = NOW())
-- попытка создать нового лида с email a@b.com → UNIQUE VIOLATION!
-- хотя старый лид "удалён"
```

**Решение — Partial Unique Index:**
```sql
-- Вместо обычного уникального индекса:
CREATE UNIQUE INDEX ON leads (email);

-- Использовать частичный: уникальность только среди живых записей
CREATE UNIQUE INDEX idx_leads_email_unique ON leads (email) WHERE deleted_at IS NULL;
```

Проверить все уникальные индексы в текущей схеме (из CCCRM-0004) и добавить `WHERE deleted_at IS NULL` к тем, что на полях `Lead` и `Student`. Как минимум: `email` у пользователей/студентов.

### Cascade delete vs Soft Delete

**Проблема:** если `Lead` и `Student` связаны внешним ключом (после конвертации), CASCADE DELETE на уровне БД выполнит физический DELETE, игнорируя Hibernate-мягкое удаление.

**Проверить миграции:** есть ли `ON DELETE CASCADE` на FK между leads и students? Если да — убрать (заменить на `ON DELETE SET NULL` или `ON DELETE RESTRICT`).

### @SQLRestriction и JOIN-запросы

Если есть JPQL с JOIN (`SELECT l FROM Lead l JOIN l.comments c WHERE ...`) — `@SQLRestriction` применяется к `Lead`, но не обязательно к `LeadComment`. Убедиться, что связанные сущности тоже фильтруются корректно.

---

## 7. Требования к тестам

### 7.1 Интеграционный тест (`LeadSoftDeleteIntegrationTest`)

**Тест 1: soft delete не удаляет физически**
1. Создать лид
2. `DELETE /leads/{id}` → 204
3. Прямым SQL (`JdbcTemplate` или `@Query nativeQuery`) проверить: запись в БД существует, `deleted_at IS NOT NULL`

**Тест 2: soft-deleted не виден через обычный API**
1. Создать лид → удалить
2. `GET /leads/{id}` → **404** (не 200!)
3. `GET /leads` → список не содержит удалённый лид

**Тест 3: повторное удаление идемпотентно**
1. Удалить лид дважды
2. Второй `DELETE` → 404 (лид уже "не существует" с точки зрения API)

### 7.2 Unit-тест

**Тест 4:** `leadRepository.findDeletedById(id)` после soft delete → возвращает `Optional.isPresent() = true`  
**Тест 5:** `leadRepository.findById(id)` после soft delete → `Optional.empty()`

---

## 8. Критерии успеха

- ✅ Миграция `V17__add_soft_delete.sql` применена без ошибок
- ✅ `Lead` entity: `@SQLDelete`, `@SQLRestriction`, поле `deletedAt`
- ✅ `Student` entity: аналогично
- ✅ `DELETE /leads/{id}` возвращает 204; запись в БД остаётся с `deleted_at = NOW()`
- ✅ `GET /leads/{id}` после удаления возвращает 404
- ✅ `GET /leads` не содержит удалённых лидов
- ✅ Уникальные индексы обновлены до частичных (`WHERE deleted_at IS NULL`)
- ✅ Существующие интеграционные тесты CRUD проходят без изменений
- ✅ Новые интеграционные тесты: 3 сценария, зелёные
- ✅ PR открыт на ветке `feature/CCCRM-0080`