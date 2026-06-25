# Техническое задание: CRM | Backend | Soft Delete — Course, StudyGroup, каскады и политика хранения

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Soft Delete для Course и StudyGroup](#2-soft-delete-для-course-и-studygroup)
3. [Каскадные правила — главный вопрос](#3-каскадные-правила--главный-вопрос)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Политика хранения данных (Data Retention)](#5-политика-хранения-данных-data-retention)
6. [Итоговая картина: что удаляется как](#6-итоговая-картина-что-удаляется-как)
7. [Требования к тестам](#7-требования-к-тестам)
8. [Критерии успеха](#8-критерии-успеха)

---

## 1. Цель задачи

Применить soft delete к `Course` и `StudyGroup`, осмыслить каскадное поведение при удалении связанных сущностей и задокументировать политику хранения данных для проекта.

**Контекст:** задача выполняется после CCCRM-0080 (Lead/Student soft delete) и CCCRM-0081 (Restore API). Это финальная задача блока — кроме кода студенты принимают архитектурные решения и объясняют их.

---

## 2. Soft Delete для Course и StudyGroup

### 2.1 Миграция V18

**Файл:** `V18__add_soft_delete_course_group.sql`

```sql
ALTER TABLE courses      ADD COLUMN IF NOT EXISTS deleted_at TIMESTAMPTZ;
ALTER TABLE study_groups ADD COLUMN IF NOT EXISTS deleted_at TIMESTAMPTZ;

CREATE INDEX idx_courses_not_deleted     ON courses      (id) WHERE deleted_at IS NULL;
CREATE INDEX idx_study_groups_not_deleted ON study_groups (id) WHERE deleted_at IS NULL;

-- Проверить: в CCCRM-0015 (DELETE /courses) есть ли DELETE ON CASCADE на study_groups?
-- Если есть → убрать CASCADE, заменить на RESTRICT
-- (нельзя удалить курс если есть связанные группы — явная бизнес-логика)
```

### 2.2 Course entity

```java
@Entity
@Table(name = "courses")
@SQLDelete(sql = "UPDATE courses SET deleted_at = NOW() WHERE id = ?")
@SQLRestriction("deleted_at IS NULL")
public class Course {
    // ...
    @Column(name = "deleted_at")
    private Instant deletedAt;
}
```

**Поведение `DELETE /courses/{id}`:**

До soft delete (CCCRM-0015): если у курса есть активные группы → `409 Conflict` (уже реализовано). Эта проверка остаётся — теперь soft delete не меняет логику для групп.

### 2.3 StudyGroup entity

```java
@Entity
@Table(name = "study_groups")
@SQLDelete(sql = "UPDATE study_groups SET deleted_at = NOW() WHERE id = ?")
@SQLRestriction("deleted_at IS NULL")
public class StudyGroup {
    // ...
    @Column(name = "deleted_at")
    private Instant deletedAt;
}
```

---

## 3. Каскадные правила — главный вопрос

При удалении родительской сущности — что делать с дочерними?

### 3.1 Сценарий: Soft Delete Course

```
Course #3 "Python для начинающих"
  ├── StudyGroup #7 (ACTIVE, 12 студентов)
  └── StudyGroup #8 (COMPLETED, 8 студентов)

DELETE /courses/3 → soft delete course
```

**Вариант A — каскадный soft delete (удалить всё вместе):**
```
Course #3    → deleted_at = NOW()
StudyGroup #7 → deleted_at = NOW()
StudyGroup #8 → deleted_at = NOW()
```

Плюсы: консистентно, группы не висят "без курса".  
Минусы: группа #7 ACTIVE — 12 студентов теряют расписание без предупреждения. Опасно.

**Вариант B — запретить удаление при активных дочерних (рекомендуется):**
```
DELETE /courses/3 → проверить наличие живых групп
→ есть StudyGroup #7 (ACTIVE) → 409 Conflict
   "Нельзя удалить курс: есть активные группы (1). Сначала завершите или удалите их."
```

Плюсы: явное управление, нет скрытых каскадов.  
Минусы: больше шагов для удаления.

**Вариант C — только предупреждение, без блокировки:**
Запрос: `DELETE /courses/3?force=true` — удалить курс вместе со всеми группами.  
Без `force`: вернуть 409 с предупреждением.

**Решение для нашего проекта: Вариант B** — самый безопасный. Менеджер должен явно сначала разобраться с группами, потом удалить курс. Это предотвращает случайную потерю данных об активных занятиях.

### 3.2 Сценарий: Soft Delete StudyGroup

```
StudyGroup #7 "Python, группа А"
  ├── Lesson #101 (2026-07-01)
  ├── Lesson #102 (2026-07-08)
  └── Student #15, #23, #31 (group_students)

DELETE /groups/7 → soft delete group
```

**Вопрос: что делать с Lessons и group_students?**

| Связь | Решение | Обоснование |
|-------|---------|------------|
| `Lesson` | Soft delete каскадом | Занятия без группы — бессмысленны; их нужно убрать |
| `group_students` | Физически удалить запись в junction-таблице | Связь "студент-группа" — это не сущность, а ссылка; само участие студента завершается вместе с группой |

**Реализация каскадного soft delete Lessons в StudyGroupServiceImpl:**

```java
@Transactional
public void delete(Long id) {
    StudyGroup group = studyGroupRepository.findById(id)
        .orElseThrow(() -> new ResourceNotFoundException("StudyGroup", id));

    // 1. Soft delete всех занятий группы (если Lesson имеет soft delete)
    lessonRepository.softDeleteByGroupId(id);

    // 2. Soft delete самой группы (вызов repository.delete() → @SQLDelete)
    studyGroupRepository.delete(group);

    auditLogService.log(STUDY_GROUP, id, DELETE, "Группа удалена", toJson(group), null);
}
```

В `LessonRepository`:
```java
@Modifying
@Query(value = "UPDATE lessons SET deleted_at = NOW() WHERE group_id = :groupId AND deleted_at IS NULL",
       nativeQuery = true)
int softDeleteByGroupId(@Param("groupId") Long groupId);
```

> **Нужно ли Lesson soft delete?** Только если добавляли `@SQLDelete` + `deleted_at` к `Lesson`. Если не добавляли — реализовать физическое удаление занятий при удалении группы (это было в CCCRM-0041, существующая логика).

### 3.3 Восстановление группы — обратный каскад

```
POST /groups/{id}/restore → восстановить группу
  → Также восстановить связанные Lesson (если были мягко удалены вместе)
```

```java
studyGroupRepository.restoreById(id);
// Восстановить занятия, удалённые в момент удаления группы
lessonRepository.restoreByGroupIdAndDeletedAfter(id, groupDeletedAt);
```

**Важно:** восстанавливать только те Lesson, которые были удалены ОДНОВРЕМЕННО с группой (в тот же момент). Если Lesson был удалён раньше — его не трогаем.

```java
@Modifying
@Query(value = """
    UPDATE lessons
    SET deleted_at = NULL
    WHERE group_id = :groupId
      AND deleted_at BETWEEN :deletedAt - INTERVAL '1 second'
                         AND :deletedAt + INTERVAL '1 second'
    """, nativeQuery = true)
int restoreByGroupIdAndDeletedAt(@Param("groupId") Long groupId,
                                  @Param("deletedAt") Instant deletedAt);
```

---

## 4. Алгоритм выполнения

1. Создать `V18__add_soft_delete_course_group.sql`.
2. Добавить `@SQLDelete` + `@SQLRestriction` + поле `deletedAt` в `Course` и `StudyGroup`.
3. Принять решение о `Lesson` soft delete (добавить `deleted_at` в Lesson или нет — задокументировать решение в PR).
4. Обновить `CourseServiceImpl.delete()` — проверить наличие живых групп → 409 Conflict.
5. Обновить `StudyGroupServiceImpl.delete()` — каскадный soft delete занятий.
6. Добавить `POST /courses/{id}/restore` и `POST /groups/{id}/restore` (ADMIN only).
7. Добавить нативные методы в `CourseRepository` и `StudyGroupRepository`.

---

## 5. Политика хранения данных (Data Retention)

### Зачем нужна политика

Soft delete решает проблему "не удалять сейчас". Но без политики хранения БД будет расти неограниченно — через год soft-deleted записи займут 90% таблиц.

### Предлагаемая политика для CRM

Задокументировать в `docs/data-retention-policy.md`:

```markdown
## Политика хранения данных CRM

### Лиды (leads)
- Мягко удалённые хранятся: 1 год
- После 1 года: физическое удаление через batch job

### Студенты (students)
- Мягко удалённые хранятся: 5 лет (ФЗ-152: персональные данные после окончания обучения)
- Архивирование: перенос в cold-storage (отдельная таблица/БД)

### Курсы и группы (courses, study_groups)
- Мягко удалённые хранятся: бессрочно (аналитика, история)
- Архивирование: по решению администратора

### Занятия (lessons)
- Хранятся: бессрочно (история посещаемости)

### Audit Log (audit_log)
- Никогда не удаляются физически (юридические требования, безопасность)
```

### Как реализовать автоматическую очистку (обзор, не реализация)

```java
// Scheduled task для периодической очистки
@Scheduled(cron = "0 0 2 * * SUN")  // каждое воскресенье в 02:00
public void purgeExpiredDeletedLeads() {
    Instant oneYearAgo = Instant.now().minus(365, ChronoUnit.DAYS);
    int deleted = leadRepository.deletePhysicallyDeletedBefore(oneYearAgo);
    log.info("Purged {} expired soft-deleted leads", deleted);
}
```

> **Реализовывать scheduled очистку в рамках этой задачи не обязательно.** Достаточно задокументировать политику и создать метод в репозитории. Scheduled task — бонусная часть.

---

## 6. Итоговая картина: что удаляется как

После выполнения всего блока Soft Delete:

| Сущность | Тип удаления | Восстановление | Каскад при удалении |
|---------|-------------|---------------|-------------------|
| `Lead` | Soft (deleted_at) | ✅ POST /leads/{id}/restore | — (нет дочерних с soft delete) |
| `Student` | Soft (deleted_at) | ✅ POST /students/{id}/restore | — |
| `Course` | Soft (deleted_at) | ✅ POST /courses/{id}/restore | 409 если есть живые группы |
| `StudyGroup` | Soft (deleted_at) | ✅ POST /groups/{id}/restore | Cascade soft → Lesson |
| `Lesson` | Soft (deleted_at) | Только вместе с группой | — |
| `User` | Без soft delete | Через `enabled=true` | — |
| `AuditLog` | Никогда не удаляется | — | — |
| `FileEntity` (metadata) | Hard (+ MinIO) | Нет | — |
| `LeadComment` | Hard | Нет | При удалении Lead |

**Почему User без soft delete:** уже есть `enabled` флаг — логическое "отключение" без удаления. Добавлять второй механизм избыточно.

**Почему FileEntity без soft delete:** сам файл в MinIO уже физически удалён. Хранить "удалённые" метаданные без файла — бессмысленно и вводит в заблуждение.

---

## 7. Требования к тестам

### 7.1 Интеграционные тесты

**Тест 1:** `DELETE /courses/{id}` когда есть активные группы → **409 Conflict**  
**Тест 2:** `DELETE /courses/{id}` без активных групп → 204; курс мягко удалён; `GET /courses/{id}` → 404  
**Тест 3:** `DELETE /groups/{id}` → группа и её занятия мягко удалены; `GET /lessons?groupId={id}` → пустой список  
**Тест 4:** `POST /groups/{id}/restore` → группа восстановлена; занятия восстановлены; `GET /lessons?groupId={id}` → список занятий снова виден  

### 7.2 Документация

**Обязательно:** задокументировать принятые решения:
- Почему каскад "запрет" для Course, а не "каскадное удаление"
- Почему Lesson удаляются вместе с группой
- Политика хранения (хотя бы краткая) в PR description

---

## 8. Критерии успеха

- ✅ `Course` entity: `@SQLDelete`, `@SQLRestriction`, поле `deletedAt`
- ✅ `StudyGroup` entity: аналогично
- ✅ `DELETE /courses/{id}` при наличии живых групп → 409 Conflict
- ✅ `DELETE /groups/{id}` каскадно soft-deletes связанные Lesson
- ✅ `POST /courses/{id}/restore` и `POST /groups/{id}/restore` работают
- ✅ Интеграционные тесты: 4 сценария, зелёные
- ✅ Таблица "что удаляется как" включена в PR description или `docs/data-retention-policy.md`
- ✅ PR открыт на ветке `feature/CCCRM-0082`