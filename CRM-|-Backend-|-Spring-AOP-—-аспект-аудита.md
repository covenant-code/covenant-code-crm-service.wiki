# Техническое задание: CRM | Backend | Spring AOP — аспект аудита

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Что такое AOP и зачем он нужен](#2-что-такое-aop-и-зачем-он-нужен)
3. [Архитектура аспекта](#3-архитектура-аспекта)
4. [Почему AOP не для всего](#4-почему-aop-не-для-всего)
5. [Алгоритм выполнения](#5-алгоритм-выполнения)
6. [Примеры поведения](#6-примеры-поведения)
7. [Требования к тестам](#7-требования-к-тестам)
8. [Критерии успеха](#8-критерии-успеха)

---

## 1. Цель задачи

Реализовать Spring AOP аспект, который автоматически записывает в audit_log события **CREATE** операций — без изменения бизнес-логики сервисов. Разработчик только добавляет аннотацию `@AuditLog` на метод — весь код аудита живёт в одном месте.

**Контекст:** задача выполняется после CCCRM-0076 (infrastructure готова). Требует добавить `spring-boot-starter-aop` в pom.xml.

---

## 2. Что такое AOP и зачем он нужен

### Проблема: cross-cutting concerns

В большой системе есть функциональность, которая нужна везде, но не является частью бизнес-логики:
- Логирование (`log.info("Lead created: {}", id)`)
- Аудит (`auditLogService.log(CREATE, LEAD, id, ...)`)
- Трассировка производительности (`Timer.start()` ... `Timer.stop()`)
- Проверка прав доступа

**Без AOP:** эти вызовы разбросаны по всем 15 сервисам в 60 методах. Изменить поведение = изменить 60 мест.

**С AOP:** весь код логирования/аудита в одном классе. Изменить поведение = изменить один класс.

### Ключевые термины AOP

```
Бизнес-метод (Target)
   LeadServiceImpl.create()
         │
         │  ← Joinpoint: точка, где можно встроить дополнительное поведение
         │
   ┌─────▼─────┐
   │  Aspect   │  ← класс с @Aspect: содержит дополнительную логику
   │  ┌───────┐│
   │  │Advice ││  ← что делать: @Before, @After, @Around, @AfterReturning
   │  └───────┘│
   │  Pointcut  │  ← где применять: @annotation(AuditLog) = на методах с этой аннотацией
   └───────────┘
```

| Термин | Значение | Аналогия |
|--------|---------|---------|
| `Aspect` | Класс с дополнительной логикой | Охранник на входе |
| `Advice` | Что делать (`@Before`, `@Around`, `@AfterReturning`) | Инструкция охранника |
| `Pointcut` | Где применять (выражение) | Какие двери охранять |
| `Joinpoint` | Конкретный вызов метода | Конкретный человек у двери |

### Типы Advice

| Тип | Когда выполняется | Доступ к результату |
|-----|-----------------|-------------------|
| `@Before` | До вызова метода | Нет |
| `@After` | После вызова (всегда, даже при ошибке) | Нет |
| `@AfterReturning` | После успешного возврата | Да (returnValue) |
| `@AfterThrowing` | После исключения | Да (exception) |
| `@Around` | Оборачивает вызов полностью | Да, полный контроль |

**В нашем аспекте используем `@AfterReturning`** для CREATE: нам нужен ID созданной сущности, который возвращается из метода. При исключении (например, валидация не прошла) — аудит не нужен: сущность не создана.

---

## 3. Архитектура аспекта

### 3.1 Зависимость — pom.xml

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

### 3.2 Аннотация @AuditLog

**Путь:** `src/main/java/com/covenantcode/crm/audit/AuditLog.java`

```java
@Target(ElementType.METHOD)         // применяется к методам
@Retention(RetentionPolicy.RUNTIME) // доступна во время выполнения (не только при компиляции)
public @interface AuditLog {
    AuditAction action();
    AuditEntityType entityType();
    String details() default "";     // шаблон описания (необязательно)
}
```

**Пример использования:**
```java
@AuditLog(action = AuditAction.CREATE, entityType = AuditEntityType.LEAD)
public LeadResponse create(LeadCreateRequest request) { ... }
```

### 3.3 AuditAspect — `@AfterReturning` для CREATE

**Путь:** `src/main/java/com/covenantcode/crm/audit/AuditAspect.java`

```java
@Aspect
@Component
@RequiredArgsConstructor
@Slf4j
public class AuditAspect {

    private final AuditLogService auditLogService;
    private final ObjectMapper    objectMapper;

    // Срабатывает ПОСЛЕ успешного возврата из метода с @AuditLog
    @AfterReturning(
        pointcut  = "@annotation(auditLog)",
        returning = "returnValue"
    )
    public void afterCreate(JoinPoint joinPoint, AuditLog auditLog, Object returnValue) {

        if (auditLog.action() != AuditAction.CREATE) return; // только для CREATE

        try {
            Long entityId  = extractEntityId(returnValue);
            String newJson = serializeToJson(returnValue);
            String details = buildDetails(auditLog, joinPoint, entityId);

            auditLogService.log(
                auditLog.entityType(),
                entityId,
                AuditAction.CREATE,
                details,
                null,      // old_value для CREATE всегда null
                newJson    // new_value = JSON созданной сущности
            );
        } catch (Exception e) {
            log.warn("Audit logging failed for CREATE {}: {}",
                     auditLog.entityType(), e.getMessage());
            // НЕ пробрасываем — audit не должен ломать бизнес-логику
        }
    }

    // Извлечь ID из возвращаемого значения (все response DTO имеют getId())
    private Long extractEntityId(Object returnValue) {
        if (returnValue == null) return null;
        try {
            return (Long) returnValue.getClass()
                                     .getMethod("getId")
                                     .invoke(returnValue);
        } catch (Exception e) {
            log.debug("Could not extract entity ID from {}", returnValue.getClass().getSimpleName());
            return null;
        }
    }

    // Сериализовать объект в JSON
    private String serializeToJson(Object obj) {
        if (obj == null) return null;
        try {
            return objectMapper.writeValueAsString(obj);
        } catch (JsonProcessingException e) {
            return obj.toString();
        }
    }

    private String buildDetails(AuditLog annotation, JoinPoint joinPoint, Long entityId) {
        if (!annotation.details().isEmpty()) {
            return annotation.details();
        }
        String methodName = joinPoint.getSignature().getName();
        return String.format("%s #%d", methodName, entityId);
    }
}
```

### 3.4 Как работает AspectJ Weaving

```
1. Spring Boot запускается
2. Spring видит @Aspect на AuditAspect
3. Spring оборачивает каждый бин, содержащий методы с @AuditLog, в прокси
4. Вызов: controller → прокси (аспект) → реальный метод сервиса

Без @Aspect:
  LeadController → LeadServiceImpl.create()

С @Aspect:
  LeadController → [AuditAspect прокси] → LeadServiceImpl.create()
                          ↓ (AfterReturning)
                    auditLogService.log(...)
```

**Ограничение: self-invocation.** Если внутри `LeadServiceImpl` один метод вызывает другой метод того же класса через `this` — прокси не перехватит вызов. `@AuditLog` не сработает. Решение: вызовы между методами одного сервиса не аннотировать — только точки входа из контроллера.

---

## 4. Почему AOP не для всего

### AOP хорошо работает для:
- **CREATE** — метод возвращает созданный объект с ID → легко захватить new_value
- События без контекста до операции (не нужно знать "что было до")

### AOP плохо работает для:
- **UPDATE** — нужно знать old_value (состояние до изменения). AOP не знает как получить старый объект из БД — он не знает о репозиториях конкретных сущностей
- **STATUS_CHANGE** — важно записать старый и новый статус конкретного поля
- **DELETE** — можно реализовать через `@Before` + запрос к репозиторию, но это создаёт N+1 запрос в аспекте

### Решение: AOP + явные вызовы

```
AOP (@AfterReturning) → для CREATE операций
Явные вызовы          → для UPDATE, STATUS_CHANGE, DELETE, LOGIN, LOGOUT
```

Это честное разделение: AOP решает задачу сокращения повторяющегося кода там, где это работает хорошо. Там где AOP создаёт сложность — явные вызовы лучше. CCCRM-0078 реализует явные вызовы.

---

## 5. Алгоритм выполнения

### 5.1 Добавить зависимость AOP в pom.xml

### 5.2 Создать аннотацию @AuditLog

### 5.3 Создать AuditAspect

Реализовать `@AfterReturning` для методов с `@AuditLog(action = CREATE)`.

### 5.4 Применить @AuditLog к CREATE методам сервисов

```java
// LeadServiceImpl
@AuditLog(action = AuditAction.CREATE, entityType = AuditEntityType.LEAD)
public LeadResponse create(LeadCreateRequest request) { ... }

// StudentServiceImpl
@AuditLog(action = AuditAction.CREATE, entityType = AuditEntityType.STUDENT)
public StudentResponse create(StudentCreateRequest request) { ... }

// CourseServiceImpl
@AuditLog(action = AuditAction.CREATE, entityType = AuditEntityType.COURSE)
public CourseResponse create(CourseCreateRequest request) { ... }

// StudyGroupServiceImpl
@AuditLog(action = AuditAction.CREATE, entityType = AuditEntityType.STUDY_GROUP)
public StudyGroupResponse create(StudyGroupCreateRequest request) { ... }
```

---

## 6. Примеры поведения

### 6.1 Создание лида — трассировка вызовов

```
1. POST /api/v1/leads
   → LeadController.create(request)
   → [AuditAspect прокси].create(request)
     → LeadServiceImpl.create(request)     ← реальный метод
       → INSERT INTO leads ...
       ← LeadResponse { id: 42, name: "Иван Петров", ... }
     ← LeadResponse (возвращается в прокси)
     → AuditAspect.afterCreate() [AfterReturning]
       → extractEntityId(LeadResponse) → 42
       → serializeToJson(LeadResponse) → '{"id":42,"name":"Иван Петров",...}'
       → auditLogService.log(LEAD, 42, CREATE, ..., null, json)
         → @Async → отдельный поток
           → INSERT INTO audit_log ...
   ← LeadResponse (возвращается клиенту, не ждёт audit)
```

### 6.2 Запись в audit_log после POST /leads

```sql
SELECT * FROM audit_log ORDER BY id DESC LIMIT 1;
```

```
id              | 1
entity_type     | LEAD
entity_id       | 42
action          | CREATE
details         | create #42
old_value       | null
new_value       | {"id":42,"firstName":"Иван","lastName":"Петров",...}
performed_by_id | 3
performed_at    | 2026-06-25 10:30:00.000+00
```

---

## 7. Требования к тестам

### 7.1 Unit-тест (`AuditAspectTest`)

Тест аспекта требует `@SpringBootTest` с включённым AOP. Мок `AuditLogService`.

**Тест 1:** вызов метода с `@AuditLog(action=CREATE)` → `auditLogService.log(...)` вызван с `action=CREATE` и ненулевым `entityId`
- Создать тестовый сервис с `@AuditLog`-методом
- Вызвать метод
- Verify: `auditLogService.log(entityType, notNull(), CREATE, any(), null, notNull())`

**Тест 2:** метод бросает исключение → `auditLogService.log` НЕ вызывается (`@AfterReturning` не срабатывает при exception)

**Тест 3:** метод возвращает объект без `getId()` → аспект не падает (exception съедается), основной результат возвращается

### 7.2 Интеграционный тест

**Тест 1:** `POST /api/v1/leads` → в БД появляется запись `audit_log` с `entity_type=LEAD`, `action=CREATE`, `performed_by_id` = ID текущего пользователя

---

## 8. Критерии успеха

- ✅ `spring-boot-starter-aop` добавлен в `pom.xml`
- ✅ Аннотация `@AuditLog` с полями `action` и `entityType` создана
- ✅ `AuditAspect` реализован: `@Aspect`, `@AfterReturning`, извлечение ID через рефлексию
- ✅ При ошибке в аспекте — основная бизнес-операция НЕ прерывается
- ✅ `@AuditLog(CREATE)` добавлен на методы `create()` в: Lead, Student, Course, StudyGroup сервисах
- ✅ После `POST /leads` в таблице `audit_log` появляется запись
- ✅ Unit-тесты: 3 сценария, зелёные
- ✅ Интеграционный тест: зелёный
- ✅ PR открыт на ветке `feature/CCCRM-0077`