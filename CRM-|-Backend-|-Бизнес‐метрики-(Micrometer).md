# Техническое задание: CRM | Backend | Бизнес-метрики (Micrometer)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Какие метрики добавить](#2-какие-метрики-добавить)
3. [Архитектура](#3-архитектура)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры использования](#5-примеры-использования)
6. [Проверка результата](#6-проверка-результата)
7. [Требования к тестам](#7-требования-к-тестам)
8. [Критерии успеха](#8-критерии-успеха)

---

## 1. Цель задачи

Добавить собственные бизнес-метрики в CRM-сервис через Micrometer API. В отличие от технических метрик (JVM, HTTP — они добавляются автоматически), бизнес-метрики отражают реальную активность в системе: сколько лидов создано, сколько сконвертировано, сколько активных групп.

**Почему это важно:** технические метрики говорят, что происходит с сервером. Бизнес-метрики говорят, что происходит с бизнесом. Dashboard с обоими типами даёт полную картину: если лиды перестали создаваться — это бизнес-проблема; если latency выросла — это техническая.

**Контекст:** задача выполняется после CCCRM-0060 (Prometheus уже настроен). Micrometer `MeterRegistry` уже доступен как Spring-бин — его можно инжектировать в любой сервис.

**Перед началом убедись, что CCCRM-0060 выполнена** — `micrometer-registry-prometheus` подключён.

---

## 2. Какие метрики добавить

### 2.1 Счётчики (Counter) — только растут, никогда не уменьшаются

| Имя метрики | Теги | Где инкрементировать | Описание |
|-------------|------|---------------------|---------|
| `crm.leads.created` | `source` | `LeadServiceImpl.create(...)` | Создание лида; source = "MANUAL", "TELEGRAM_BOT" и т.д. |
| `crm.leads.status_changed` | `from_status`, `to_status` | `LeadServiceImpl.updateStatus(...)` | Переход статуса лида |
| `crm.leads.converted` | — | `LeadServiceImpl.convert(...)` | Успешная конвертация лида в студента |
| `crm.students.created` | — | `StudentServiceImpl.create(...)` | Создание студента |
| `crm.groups.created` | — | `StudyGroupServiceImpl.create(...)` | Создание группы |
| `crm.lessons.created` | — | `LessonServiceImpl.create(...)` | Создание занятия |

### 2.2 Индикаторы (Gauge) — текущее значение в реальном времени

| Имя метрики | Что показывает | Источник данных |
|-------------|---------------|----------------|
| `crm.groups.active` | Количество групп со статусом ACTIVE | `StudyGroupRepository.countByStatus(GroupStatus.ACTIVE)` |
| `crm.leads.new` | Количество необработанных лидов (NEW) | `LeadRepository.countByStatus(LeadStatus.NEW)` |
| `crm.students.total` | Итого студентов в системе | `StudentRepository.count()` |

### 2.3 Таймер (Timer) — для медленных операций

| Имя метрики | Что измеряет | Где применить |
|-------------|-------------|--------------|
| `crm.leads.convert.duration` | Время выполнения конвертации лида | `LeadServiceImpl.convert(...)` — оборачивает всю операцию |

> **Примечание:** HTTP latency по всем эндпоинтам уже измеряется автоматически через `http_server_requests_seconds`. Кастомные таймеры нужны только для внутренних операций без HTTP-слоя.

---

## 3. Архитектура

### 3.1 Новый компонент — `CrmMetrics`

Вместо того чтобы разбрасывать `MeterRegistry` по всем сервисам, создай центральный класс-обёртку:

**Путь:** `src/main/java/com/covenantcode/crm/metrics/CrmMetrics.java`

```java
@Component
public class CrmMetrics {

    private final MeterRegistry registry;

    // Счётчики инициализируются один раз в конструкторе
    private final Counter leadsConvertedCounter;
    private final Counter studentsCreatedCounter;
    private final Counter groupsCreatedCounter;
    private final Counter lessonsCreatedCounter;

    public CrmMetrics(MeterRegistry registry,
                      LeadRepository leadRepository,
                      StudentRepository studentRepository,
                      StudyGroupRepository groupRepository) {
        this.registry = registry;

        // Инициализировать счётчики
        this.leadsConvertedCounter = Counter.builder("crm.leads.converted")
            .description("Количество лидов, сконвертированных в студентов")
            .register(registry);
        // ... остальные счётчики

        // Зарегистрировать Gauge-метрики
        Gauge.builder("crm.groups.active", groupRepository,
                repo -> repo.countByStatus(GroupStatus.ACTIVE))
            .description("Количество активных учебных групп")
            .register(registry);

        Gauge.builder("crm.leads.new", leadRepository,
                repo -> repo.countByStatus(LeadStatus.NEW))
            .description("Количество необработанных лидов")
            .register(registry);

        Gauge.builder("crm.students.total", studentRepository,
                StudentRepository::count)
            .description("Итого студентов в системе")
            .register(registry);
    }

    // Публичные методы для вызова из сервисов
    public void recordLeadCreated(String source) {
        Counter.builder("crm.leads.created")
            .description("Созданные лиды")
            .tag("source", source != null ? source : "UNKNOWN")
            .register(registry)
            .increment();
    }

    public void recordLeadStatusChanged(String fromStatus, String toStatus) {
        Counter.builder("crm.leads.status_changed")
            .description("Изменения статуса лида")
            .tag("from_status", fromStatus)
            .tag("to_status", toStatus)
            .register(registry)
            .increment();
    }

    public void recordLeadConverted() {
        leadsConvertedCounter.increment();
    }

    public void recordStudentCreated() {
        studentsCreatedCounter.increment();
    }

    public void recordGroupCreated() {
        groupsCreatedCounter.increment();
    }

    public void recordLessonCreated() {
        lessonsCreatedCounter.increment();
    }

    public Timer getConvertTimer() {
        return Timer.builder("crm.leads.convert.duration")
            .description("Время выполнения конвертации лида в студента")
            .register(registry);
    }
}
```

**Зачем класс-обёртка, а не прямой `MeterRegistry` в сервисах:**
- Все бизнес-метрики собраны в одном месте — легко найти и изменить
- Сервисы не знают о деталях Micrometer API
- Легче тестировать — можно замокать `CrmMetrics`

---

## 4. Алгоритм выполнения

### 4.1 Создать `CrmMetrics`

1. Создать пакет `metrics/` в `com.covenantcode.crm`.
2. Создать класс `CrmMetrics` с инжектированным `MeterRegistry` и репозиториями для Gauge.
3. Реализовать все публичные методы из раздела 3.1.

### 4.2 Добавить вызовы в сервисы

**LeadServiceImpl.create(...):**
```java
// После успешного сохранения лида
crmMetrics.recordLeadCreated(request.getSource());
```

**LeadServiceImpl.updateStatus(...):**
```java
// После смены статуса
crmMetrics.recordLeadStatusChanged(oldStatus.name(), newStatus.name());
```

**LeadServiceImpl.convert(...):**
```java
// Обернуть всю операцию в Timer
Timer.Sample sample = Timer.start(registry);
try {
    // ... логика конвертации
    crmMetrics.recordLeadConverted();
    return result;
} finally {
    sample.stop(crmMetrics.getConvertTimer());
}
```

**StudentServiceImpl.create(...):**
```java
crmMetrics.recordStudentCreated();
```

**StudyGroupServiceImpl.create(...):**
```java
crmMetrics.recordGroupCreated();
```

**LessonServiceImpl.create(...):**
```java
crmMetrics.recordLessonCreated();
```

### 4.3 Добавить метод в репозиторий

В `StudyGroupRepository` добавить:
```java
long countByStatus(GroupStatus status);
```

В `LeadRepository` добавить:
```java
long countByStatus(LeadStatus status);
```

Spring Data JPA автоматически реализует эти методы по именованию — ничего дополнительно писать не нужно.

---

## 5. Примеры использования

### 5.1 Что появится в `/actuator/prometheus`

После нескольких запросов к API:
```
# HELP crm_leads_created_total Созданные лиды
# TYPE crm_leads_created_total counter
crm_leads_created_total{application="crm-service",environment="dev",source="MANUAL"} 5.0
crm_leads_created_total{application="crm-service",environment="dev",source="TELEGRAM_BOT"} 2.0

# HELP crm_leads_converted_total Количество лидов, сконвертированных в студентов
# TYPE crm_leads_converted_total counter
crm_leads_converted_total{application="crm-service",environment="dev"} 1.0

# HELP crm_groups_active Количество активных учебных групп
# TYPE crm_groups_active gauge
crm_groups_active{application="crm-service",environment="dev"} 3.0

# HELP crm_leads_new Количество необработанных лидов
# TYPE crm_leads_new gauge
crm_leads_new{application="crm-service",environment="dev"} 7.0

# HELP crm_leads_convert_duration_seconds Время выполнения конвертации лида в студента
# TYPE crm_leads_convert_duration_seconds summary
crm_leads_convert_duration_seconds_count{...} 1.0
crm_leads_convert_duration_seconds_sum{...} 0.342
```

### 5.2 PromQL-запросы (потребуются в CCCRM-0063)

```promql
# Скорость создания лидов (лидов в минуту за последние 5 минут)
rate(crm_leads_created_total[5m]) * 60

# Конверсия: процент сконвертированных лидов
sum(crm_leads_converted_total) / sum(crm_leads_created_total) * 100

# Активные группы прямо сейчас
crm_groups_active

# Динамика изменений статусов лидов
rate(crm_leads_status_changed_total[10m])
```

---

## 6. Проверка результата

```bash
# Запустить приложение
mvn spring-boot:run

# Создать лид через API
curl -X POST http://localhost:8082/api/v1/leads \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Иван","phone":"+79161234567","source":"MANUAL"}'

# Проверить, что метрика появилась
curl http://localhost:8082/actuator/prometheus | grep "crm_leads_created"
```

**Ожидаемый результат:**
```
crm_leads_created_total{...,source="MANUAL"} 1.0
```

---

## 7. Требования к тестам

### 7.1 Unit-тест (`CrmMetricsTest`)

Использовать `SimpleMeterRegistry` — in-memory реализация, не требует реального Prometheus:

```java
SimpleMeterRegistry registry = new SimpleMeterRegistry();
CrmMetrics metrics = new CrmMetrics(registry, leadRepo, studentRepo, groupRepo);

// Тест 1: recordLeadCreated — счётчик увеличивается
metrics.recordLeadCreated("MANUAL");
metrics.recordLeadCreated("MANUAL");
assertThat(registry.counter("crm.leads.created", "source", "MANUAL").count()).isEqualTo(2.0);

// Тест 2: recordLeadCreated с разными source — разные счётчики
metrics.recordLeadCreated("TELEGRAM_BOT");
assertThat(registry.counter("crm.leads.created", "source", "TELEGRAM_BOT").count()).isEqualTo(1.0);
assertThat(registry.counter("crm.leads.created", "source", "MANUAL").count()).isEqualTo(2.0);

// Тест 3: recordLeadConverted — счётчик увеличивается
metrics.recordLeadConverted();
assertThat(registry.counter("crm.leads.converted").count()).isEqualTo(1.0);
```

### 7.2 Интеграционный тест

**Тест 1:** создать лид через сервис → `/actuator/prometheus` содержит `crm_leads_created_total` со значением ≥ 1

---

## 8. Критерии успеха

- ✅ Класс `CrmMetrics` создан в пакете `metrics/`
- ✅ `crm.leads.created` инкрементируется при каждом вызове `LeadServiceImpl.create`
- ✅ `crm.leads.converted` инкрементируется при конвертации
- ✅ `crm.groups.active` — gauge, отражает реальное количество ACTIVE-групп
- ✅ `crm.leads.new` — gauge, отражает количество лидов со статусом NEW
- ✅ `crm.students.total` — gauge, отражает итоговое число студентов
- ✅ Все метрики видны в `/actuator/prometheus`
- ✅ Unit-тесты: 3 сценария, зелёные
- ✅ `mvn clean install` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0061`