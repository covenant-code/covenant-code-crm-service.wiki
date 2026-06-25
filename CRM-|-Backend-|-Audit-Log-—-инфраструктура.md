# Техническое задание: CRM | Backend | Audit Log — инфраструктура

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Зачем Audit Log](#2-зачем-audit-log)
3. [Модель данных](#3-модель-данных)
4. [Компоненты сервисного слоя](#4-компоненты-сервисного-слоя)
5. [Алгоритм выполнения](#5-алгоритм-выполнения)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Создать инфраструктурный фундамент для системы аудита: таблицу `audit_log`, JPA entity, сервис записи событий. Это фундамент для трёх последующих задач:
- **CCCRM-0077** — Spring AOP для автоматического перехвата CREATE/DELETE операций
- **CCCRM-0078** — ручные вызовы для сложных операций (UPDATE, смена статуса, авторизация)
- **CCCRM-0079** — API для просмотра истории событий

**Контекст:** задача выполняется независимо от Redis, RabbitMQ и MinIO. Требует: CCCRM-0005 (User entity), CCCRM-0016 (Lead entity), CCCRM-0024 (Student entity).

---

## 2. Зачем Audit Log

### Требование реального бизнеса

CRM хранит персональные данные клиентов и финансовую информацию. Руководство и служба безопасности регулярно задаёт вопросы:

- «Кто изменил статус лида #42 с `CONTACTED` на `REJECTED` в 11:37?»
- «Почему в системе исчез студент Иванов? Кто его удалил?»
- «Менеджер Петрова говорит, что создала договор — когда именно?»
- «Покажите все действия пользователя #5 за последнюю неделю»

Без Audit Log: ответить невозможно. Разработчики смотрят в PostgreSQL-логи — там нет информации о пользователях. Данных нет.

С Audit Log: каждый ответ — один SQL-запрос с фильтром по `entity_id` или `performed_by_id`.

### Когда Audit Log обязателен

| Ситуация | Почему требуется |
|---------|-----------------|
| Обработка персональных данных (GDPR/ФЗ-152) | Закон: нужно знать кто и когда получал доступ |
| Финансовые операции | Требование аудиторов |
| Медицинские данные | Специальные нормы |
| Корпоративные CRM | Разрешение конфликтов ("я этого не делал") |
| Multi-user системы | Контроль прав и ролей |

---

## 3. Модель данных

### 3.1 Миграция V16 — таблица `audit_log`

**Файл:** `V16__create_audit_log.sql`

```sql
CREATE TYPE audit_action AS ENUM (
    'CREATE', 'UPDATE', 'DELETE',
    'STATUS_CHANGE', 'CONVERT',
    'LOGIN', 'LOGOUT', 'ACCESS_DENIED'
);

CREATE TYPE audit_entity_type AS ENUM (
    'LEAD', 'STUDENT', 'COURSE',
    'STUDY_GROUP', 'LESSON', 'USER', 'FILE'
);

CREATE TABLE audit_log (
    id               BIGSERIAL       PRIMARY KEY,
    entity_type      audit_entity_type NOT NULL,
    entity_id        BIGINT,                           -- nullable: для LOGIN/LOGOUT нет entity_id
    action           audit_action    NOT NULL,
    details          VARCHAR(1000),                    -- человекочитаемое описание изменения
    old_value        TEXT,                             -- JSON-снапшот до изменения (nullable)
    new_value        TEXT,                             -- JSON-снапшот после изменения (nullable)
    performed_by_id  BIGINT          REFERENCES users(id) ON DELETE SET NULL,
    performed_at     TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

-- Основные индексы для API-запросов
CREATE INDEX idx_audit_log_entity  ON audit_log (entity_type, entity_id);
CREATE INDEX idx_audit_log_user    ON audit_log (performed_by_id, performed_at DESC);
CREATE INDEX idx_audit_log_time    ON audit_log (performed_at DESC);
CREATE INDEX idx_audit_log_action  ON audit_log (action);
```

**Пояснения:**

| Поле | Назначение |
|------|-----------|
| `entity_type` | Тип объекта: `LEAD`, `STUDENT`, `COURSE` и т.д. |
| `entity_id` | ID конкретного объекта (nullable — при LOGIN не относится к сущности) |
| `action` | Тип действия: создание, обновление, удаление и спец. операции |
| `details` | «Статус изменён: NEW → IN_PROGRESS» — для быстрого чтения без парсинга JSON |
| `old_value` | JSON объекта до изменения (только для UPDATE/DELETE) |
| `new_value` | JSON объекта после изменения (только для CREATE/UPDATE) |
| `performed_by_id` | FK на users. `ON DELETE SET NULL` — запись остаётся, даже если пользователь удалён |
| `performed_at` | Время события — всегда UTC |

**Почему `ON DELETE SET NULL`, а не `ON DELETE CASCADE`:** если пользователя удаляют из системы, история его действий должна остаться. Это требование безопасности — нельзя замести следы, просто удалив учётную запись.

### 3.2 Java Enums

**AuditAction.java:**
```java
public enum AuditAction {
    CREATE,
    UPDATE,
    DELETE,
    STATUS_CHANGE,   // отдельный тип для смены статусов (важны в CRM)
    CONVERT,         // конвертация лида в студента
    LOGIN,
    LOGOUT,
    ACCESS_DENIED    // попытка доступа к запрещённому ресурсу
}
```

**AuditEntityType.java:**
```java
public enum AuditEntityType {
    LEAD,
    STUDENT,
    COURSE,
    STUDY_GROUP,
    LESSON,
    USER,
    FILE
}
```

### 3.3 AuditLogEntity.java

```java
@Entity
@Table(name = "audit_log")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class AuditLogEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Enumerated(EnumType.STRING)
    @Column(name = "entity_type", nullable = false)
    private AuditEntityType entityType;

    @Column(name = "entity_id")
    private Long entityId;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private AuditAction action;

    @Column(length = 1000)
    private String details;

    @Column(name = "old_value", columnDefinition = "TEXT")
    private String oldValue;

    @Column(name = "new_value", columnDefinition = "TEXT")
    private String newValue;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "performed_by_id")
    private User performedBy;

    @Column(name = "performed_at", nullable = false)
    private Instant performedAt;

    @PrePersist
    protected void onCreate() {
        performedAt = Instant.now();
    }
}
```

---

## 4. Компоненты сервисного слоя

### 4.1 AuditLogRepository.java

```java
public interface AuditLogRepository extends JpaRepository<AuditLogEntity, Long>,
                                             JpaSpecificationExecutor<AuditLogEntity> {

    // Для API: история конкретной сущности
    List<AuditLogEntity> findByEntityTypeAndEntityIdOrderByPerformedAtDesc(
        AuditEntityType entityType, Long entityId);
}
```

### 4.2 AuditLogService интерфейс

```java
public interface AuditLogService {

    // Записать событие (полный контроль над всеми полями)
    void log(AuditEntityType entityType,
             Long entityId,
             AuditAction action,
             String details,
             String oldValue,    // JSON или null
             String newValue);   // JSON или null

    // Удобный shortcut для событий без old/new state (CREATE)
    default void logCreate(AuditEntityType entityType, Long entityId, String details) {
        log(entityType, entityId, AuditAction.CREATE, details, null, null);
    }

    // Удобный shortcut для DELETE
    default void logDelete(AuditEntityType entityType, Long entityId, String details) {
        log(entityType, entityId, AuditAction.DELETE, details, null, null);
    }
}
```

### 4.3 AuditLogServiceImpl

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class AuditLogServiceImpl implements AuditLogService {

    private final AuditLogRepository repository;

    @Override
    @Async                          // не блокировать основной поток!
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void log(AuditEntityType entityType, Long entityId,
                    AuditAction action, String details,
                    String oldValue, String newValue) {

        User currentUser = getCurrentUser();

        AuditLogEntity entry = AuditLogEntity.builder()
            .entityType(entityType)
            .entityId(entityId)
            .action(action)
            .details(details)
            .oldValue(oldValue)
            .newValue(newValue)
            .performedBy(currentUser)
            .build();

        try {
            repository.save(entry);
        } catch (Exception e) {
            // Audit log НЕ должен ломать основную бизнес-логику
            log.error("Failed to save audit log entry: {}", e.getMessage(), e);
        }
    }

    private User getCurrentUser() {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth == null || !auth.isAuthenticated()) return null;
        // Извлечь User entity из authentication.getPrincipal()
        ...
    }
}
```

**Ключевые решения:**

**`@Async`:** запись в audit_log не должна замедлять ответ API. Вместо того чтобы делать INSERT синхронно в основном потоке, запись уходит в отдельный пул потоков. Ответ клиенту возвращается немедленно.

**`Propagation.REQUIRES_NEW`:** audit log пишется в отдельной транзакции. Если основная транзакция откатится — audit запись всё равно сохранится. Это критично: нужно знать о попытках, которые закончились ошибкой.

**`try/catch` вокруг `save`:** ошибка при записи в audit_log не должна ломать основную бизнес-операцию. Логируем ошибку, но не пробрасываем её наверх.

**Важно: `@EnableAsync`** — добавить на `CrmServiceApplication` или отдельный `AsyncConfig.java`:
```java
@Configuration
@EnableAsync
public class AsyncConfig {
    @Bean
    public TaskExecutor auditLogExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(2);
        executor.setMaxPoolSize(5);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("audit-");
        return executor;
    }
}
```

---

## 5. Алгоритм выполнения

1. Создать миграцию `V16__create_audit_log.sql` с типами enum и таблицей.
2. Создать `AuditAction.java` и `AuditEntityType.java` enums в пакете `audit/`.
3. Создать `AuditLogEntity.java`.
4. Создать `AuditLogRepository.java`.
5. Создать `AuditLogService` интерфейс и `AuditLogServiceImpl`.
6. Создать `AsyncConfig.java` и добавить `@EnableAsync`.
7. Запустить: `mvn clean install` — убедиться что компилируется.

---

## 6. Требования к тестам

### 6.1 Unit-тест (`AuditLogServiceImplTest`)

**Тест 1:** `log(...)` вызывает `repository.save(...)` с правильными полями  
- Мок `AuditLogRepository`
- Вызвать `auditLogService.log(LEAD, 42L, CREATE, "Лид создан", null, null)`
- Verify: `save` вызван с entity: `entityType=LEAD`, `entityId=42`, `action=CREATE`

**Тест 2:** если `repository.save` бросает исключение → метод не пробрасывает его наружу  
- Мок: `repository.save(any())` бросает `DataAccessException`
- Вызвать `auditLogService.log(...)`
- Проверить: исключение НЕ пробрасывается → тест проходит без throws

---

## 7. Критерии успеха

- ✅ Миграция `V16__create_audit_log.sql` создана и применена без ошибок Flyway
- ✅ `AuditAction` и `AuditEntityType` enums созданы
- ✅ `AuditLogEntity` с JPA-аннотациями создана
- ✅ `AuditLogRepository` с `JpaSpecificationExecutor` создан
- ✅ `AuditLogServiceImpl` реализован: `@Async`, `REQUIRES_NEW` транзакция, `try/catch`
- ✅ `@EnableAsync` включён, `ThreadPoolTaskExecutor` настроен
- ✅ Unit-тесты: 2 сценария, зелёные
- ✅ `mvn clean install` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0076`