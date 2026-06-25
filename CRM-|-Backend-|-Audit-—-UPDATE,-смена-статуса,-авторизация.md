# Техническое задание: CRM | Backend | Audit — UPDATE, смена статуса, авторизация

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Почему явные вызовы, а не AOP](#2-почему-явные-вызовы-а-не-aop)
3. [Операции для аудита](#3-операции-для-аудита)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Паттерн фиксации изменений](#5-паттерн-фиксации-изменений)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Добавить явные вызовы `auditLogService.log(...)` для операций, требующих контекста — что именно изменилось: UPDATE, смена статуса лида, конвертация лида в студента, DELETE, события авторизации (LOGIN/LOGOUT).

**После выполнения:** система фиксирует полную историю изменений по лидам и студентам, включая кто и когда изменил данные, что именно было до и что стало после.

**Контекст:** задача выполняется после CCCRM-0077 (AOP аспект для CREATE). Явные вызовы дополняют AOP там, где автоматический перехват недостаточен.

---

## 2. Почему явные вызовы, а не AOP

AOP с `@AfterReturning` не знает:
- Какое было состояние объекта **до** операции
- Какое конкретное поле изменилось (статус, имя, телефон?)
- Какой был старый статус при смене статуса

Сервис знает всё это — именно он читает объект из БД перед изменением. Поэтому:

```java
// В LeadServiceImpl.updateStatus():
Lead lead = leadRepository.findById(id).orElseThrow(...);

LeadStatus oldStatus = lead.getStatus();   // ← знаем старое значение
lead.setStatus(request.getStatus());
leadRepository.save(lead);
LeadStatus newStatus = lead.getStatus();   // ← знаем новое значение

// Явный вызов с контекстом, который AOP не мог бы получить:
auditLogService.log(LEAD, id, STATUS_CHANGE,
    "Статус: " + oldStatus + " → " + newStatus,
    oldStatus.name(), newStatus.name());
```

Это честное инженерное решение: использовать правильный инструмент для каждой задачи.

---

## 3. Операции для аудита

### 3.1 Полная матрица событий

| Сервис | Метод | AuditAction | old_value | new_value | details |
|--------|-------|-------------|-----------|-----------|---------|
| `LeadServiceImpl` | `create()` | CREATE | null | JSON лида | AOP (CCCRM-0077) |
| `LeadServiceImpl` | `update()` | UPDATE | JSON лида до | JSON лида после | «Данные обновлены» |
| `LeadServiceImpl` | `updateStatus()` | STATUS_CHANGE | старый статус | новый статус | «Статус: NEW → IN_PROGRESS» |
| `LeadServiceImpl` | `convert()` | CONVERT | null | studentId | «Конвертирован в студента #123» |
| `LeadServiceImpl` | `delete()` | DELETE | JSON лида | null | «Лид удалён» |
| `StudentServiceImpl` | `create()` | CREATE | null | JSON студента | AOP (CCCRM-0077) |
| `StudentServiceImpl` | `update()` | UPDATE | JSON студента до | JSON студента после | «Данные обновлены» |
| `StudentServiceImpl` | `delete()` | DELETE | JSON студента | null | «Студент удалён» |
| `AuthServiceImpl` | `login()` | LOGIN | null | null | «Вход: {email}» |
| `AuthServiceImpl` | `logout()` | LOGOUT | null | null | «Выход» |

### 3.2 Приоритет: что аудировать в первую очередь

Начать с наиболее критичных событий для CRM:
1. Смена статуса лида (`STATUS_CHANGE`) — менеджеры спорят: «я не менял!»
2. Конвертация лида в студента (`CONVERT`) — финансово значимое событие
3. Удаление лидов и студентов (`DELETE`) — необратимые операции
4. Авторизация (`LOGIN`/`LOGOUT`) — безопасность

Далее по важности:
5. UPDATE лидов и студентов
6. CREATE курсов и групп — уже покрыто AOP

---

## 4. Алгоритм выполнения

### 4.1 LeadServiceImpl — смена статуса

```java
@Transactional
public LeadResponse updateStatus(Long id, LeadStatusUpdateRequest request) {
    Lead lead = leadRepository.findById(id)
        .orElseThrow(() -> new ResourceNotFoundException("Lead", id));

    LeadStatus oldStatus = lead.getStatus();   // ← до изменения
    lead.setStatus(request.getStatus());
    Lead saved = leadRepository.save(lead);

    // Явный вызов аудита — мы знаем old и new
    auditLogService.log(
        AuditEntityType.LEAD,
        id,
        AuditAction.STATUS_CHANGE,
        "Статус изменён: " + oldStatus + " → " + request.getStatus(),
        oldStatus.name(),
        request.getStatus().name()
    );

    return leadMapper.toResponse(saved);
}
```

### 4.2 LeadServiceImpl — обновление данных

```java
@Transactional
public LeadResponse update(Long id, LeadUpdateRequest request) {
    Lead lead = leadRepository.findById(id)
        .orElseThrow(() -> new ResourceNotFoundException("Lead", id));

    // Сериализовать состояние ДО изменения
    String oldSnapshot = toJson(lead);

    // Применить изменения
    leadMapper.updateFromRequest(request, lead);
    Lead saved = leadRepository.save(lead);

    // Сериализовать состояние ПОСЛЕ изменения
    String newSnapshot = toJson(saved);

    auditLogService.log(
        AuditEntityType.LEAD, id, AuditAction.UPDATE,
        "Данные лида обновлены",
        oldSnapshot, newSnapshot
    );

    return leadMapper.toResponse(saved);
}
```

### 4.3 LeadServiceImpl — удаление

```java
@Transactional
public void delete(Long id) {
    Lead lead = leadRepository.findById(id)
        .orElseThrow(() -> new ResourceNotFoundException("Lead", id));

    // Сериализовать ДО удаления
    String snapshot = toJson(lead);

    leadRepository.delete(lead);

    auditLogService.log(
        AuditEntityType.LEAD, id, AuditAction.DELETE,
        "Лид удалён: " + lead.getFirstName() + " " + lead.getLastName(),
        snapshot, null
    );
}
```

### 4.4 LeadServiceImpl — конвертация в студента

```java
@Transactional
public StudentResponse convert(Long id, LeadConvertRequest request) {
    // ... существующая логика конвертации ...

    auditLogService.log(
        AuditEntityType.LEAD, id, AuditAction.CONVERT,
        "Конвертирован в студента #" + student.getId(),
        null,
        String.valueOf(student.getId())
    );

    // Также записать создание студента
    auditLogService.log(
        AuditEntityType.STUDENT, student.getId(), AuditAction.CREATE,
        "Создан при конвертации лида #" + id,
        null, toJson(studentResponse)
    );

    return studentResponse;
}
```

### 4.5 StudentServiceImpl — delete

По аналогии с `LeadServiceImpl.delete()`.

### 4.6 AuthServiceImpl — login и logout

```java
public AuthResponse login(AuthRequest request) {
    // ... существующая логика ...

    // Аудит LOGIN (entityId = userId, entityType = USER)
    auditLogService.log(
        AuditEntityType.USER, user.getId(), AuditAction.LOGIN,
        "Вход в систему: " + request.getEmail(),
        null, null
    );

    return authResponse;
}

public void logout(LogoutRequest request, Long userId) {
    // ... удалить refresh-токен из Redis (CCCRM-0065) ...

    auditLogService.log(
        AuditEntityType.USER, userId, AuditAction.LOGOUT,
        "Выход из системы",
        null, null
    );
}
```

### 4.7 Вспомогательный метод toJson в сервисах

```java
// Добавить в каждый сервис, где нужна сериализация снапшота
private final ObjectMapper objectMapper; // инжектировать

private String toJson(Object obj) {
    try {
        return objectMapper.writeValueAsString(obj);
    } catch (JsonProcessingException e) {
        log.warn("Failed to serialize for audit: {}", e.getMessage());
        return null;
    }
}
```

**Что сериализовать — Entity или DTO?**
- Если сериализовать Entity: могут быть циклические зависимости (`@OneToMany` → `@ManyToOne` → ...) → `StackOverflowError`
- Если сериализовать Response DTO: безопасно, уже нет циклов, данные как видит клиент

**Рекомендация: сериализовать DTO** (Response объект), а не Entity. Для DELETE — сначала смапировать в DTO, потом удалить.

---

## 5. Паттерн фиксации изменений

### Паттерн «снапшот до и после»

```
Операция UPDATE:
  1. Загрузить сущность из БД (old state)
  2. Сериализовать в JSON → old_value
  3. Применить изменения
  4. Сохранить
  5. Сериализовать в JSON → new_value
  6. auditLogService.log(..., old_value, new_value)
```

**Плюсы:**
- Полная история — можно восстановить любое состояние
- Не нужен diff-алгоритм

**Минусы:**
- Каждая запись содержит полный JSON объекта — может быть большой
- Нет быстрого ответа на «только поле X изменилось»

**Для поиска изменений по полю** (если потребуется в будущем):
```sql
-- Найти все изменения где менялось поле phone:
SELECT * FROM audit_log
WHERE entity_type = 'LEAD'
  AND action = 'UPDATE'
  AND old_value::jsonb ->> 'phone' != new_value::jsonb ->> 'phone';
```

PostgreSQL умеет работать с JSON — поле `old_value TEXT` можно привести к `jsonb` прямо в запросе.

---

## 6. Требования к тестам

### 6.1 Unit-тест (`LeadServiceAuditTest`)

**Тест 1:** `updateStatus(id, NEW→IN_PROGRESS)` → `auditLogService.log(LEAD, id, STATUS_CHANGE, "Статус изменён: NEW → IN_PROGRESS", "NEW", "IN_PROGRESS")`  
**Тест 2:** `delete(id)` → `auditLogService.log(LEAD, id, DELETE, ...)` вызван с ненулевым `old_value`  
**Тест 3:** `convert(id, ...)` → записывает ДВА события: `CONVERT` для Lead + `CREATE` для Student  

### 6.2 Unit-тест (`AuthServiceAuditTest`)

**Тест 4:** `login(request)` → `auditLogService.log(USER, userId, LOGIN, ...)` вызван  
**Тест 5:** `logout(request, userId)` → `auditLogService.log(USER, userId, LOGOUT, ...)` вызван

### 6.3 Интеграционный тест

**Тест 1:** `PATCH /leads/{id}/status` → в `audit_log` появляется запись `STATUS_CHANGE` с корректными `old_value` и `new_value`  
**Тест 2:** `POST /auth/login` → в `audit_log` появляется запись `LOGIN` с `entity_type=USER`

---

## 7. Критерии успеха

- ✅ `LeadServiceImpl.updateStatus()` пишет `STATUS_CHANGE` запись с `old_value` и `new_value`
- ✅ `LeadServiceImpl.update()` пишет `UPDATE` запись с JSON-снапшотами до и после
- ✅ `LeadServiceImpl.delete()` пишет `DELETE` запись с `old_value` (снапшот удалённого лида)
- ✅ `LeadServiceImpl.convert()` пишет два события: `CONVERT` (Lead) + `CREATE` (Student)
- ✅ `StudentServiceImpl.update()` и `delete()` аудируются аналогично
- ✅ `AuthServiceImpl.login()` пишет `LOGIN` событие
- ✅ `AuthServiceImpl.logout()` пишет `LOGOUT` событие
- ✅ Unit-тесты: 5 сценариев, зелёные
- ✅ Интеграционные тесты: 2 сценария, зелёные
- ✅ PR открыт на ветке `feature/CCCRM-0078`