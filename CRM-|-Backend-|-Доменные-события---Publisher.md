# Техническое задание: CRM | Backend | Доменные события + Publisher

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Что такое доменные события](#2-что-такое-доменные-события)
3. [Архитектура Publisher](#3-архитектура-publisher)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры поведения](#5-примеры-поведения)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Заменить прямые вызовы `TelegramNotificationService` из сервисного слоя на публикацию доменных событий в RabbitMQ. После выполнения:

- `LeadServiceImpl` **не знает** ничего о Telegram. Он только сообщает: «произошло событие — лид создан»
- `TelegramNotificationConsumer` (CCCRM-0070) подписывается на эти события и вызывает `TelegramNotificationService`
- Добавить нового получателя уведомлений (email, SMS, Slack) = добавить новый Consumer, не трогая сервисы

**Контекст:** задача выполняется после CCCRM-0068 (RabbitMQ готов) и CCCRM-0047 (Telegram реализован синхронно). В рамках этой задачи убираем прямые вызовы — они появятся снова в CCCRM-0070, но уже в Consumer.

**Зависимость:** CCCRM-0068 должен быть выполнен и смержен.

---

## 2. Что такое доменные события

### Event vs Command

| | Команда (Command) | Событие (Event) |
|---|---|---|
| Семантика | «Сделай X» | «X случилось» |
| Направление | К конкретному получателю | Широковещательно |
| Ответ ожидается? | Да | Нет |
| Пример | `SendTelegramMessage(chatId, text)` | `LeadCreated(leadId, leadName, ...)` |
| Зависимость | Publisher знает о Subscriber | Publisher не знает о Subscriber |

**В нашем проекте:** `LeadServiceImpl.create()` публикует `LeadCreatedEvent` — событие-факт. Кто подпишется на это событие и что с ним сделает — сервис не знает и не должен знать.

### Почему это важно для архитектуры

**До (тесная связность):**
```java
// LeadServiceImpl
@Autowired
private TelegramNotificationService telegramService;  // зависимость!

Lead lead = leadRepository.save(newLead);
telegramService.notifyLeadCreated(lead);               // синхронный вызов
```

**После (слабая связность):**
```java
// LeadServiceImpl
@Autowired
private CrmEventPublisher eventPublisher;  // зависимость только от Publisher

Lead lead = leadRepository.save(newLead);
eventPublisher.publishLeadCreated(lead);   // публикация события
// LeadServiceImpl не знает о Telegram, Email, SMS — ничего.
```

---

## 3. Архитектура Publisher

### 3.1 Новые компоненты

| Компонент | Путь | Описание |
|-----------|------|---------|
| `LeadCreatedEvent` | `event/LeadCreatedEvent.java` | POJO события |
| `LeadStatusChangedEvent` | `event/LeadStatusChangedEvent.java` | POJO события |
| `LeadConvertedEvent` | `event/LeadConvertedEvent.java` | POJO события |
| `StudentCreatedEvent` | `event/StudentCreatedEvent.java` | POJO события |
| `CrmEventPublisher` | `service/CrmEventPublisher.java` | Интерфейс |
| `CrmEventPublisherImpl` | `service/impl/CrmEventPublisherImpl.java` | Реализация через RabbitTemplate |

### 3.2 Event POJOs — структура

Каждое событие — простой Java-класс с полями, достаточными для создания уведомления без дополнительных запросов к БД. Все поля задаются в момент создания события.

**LeadCreatedEvent:**
```java
public class LeadCreatedEvent {
    private Long    leadId;
    private String  leadName;     // firstName + lastName
    private String  phone;
    private String  email;
    private String  courseName;   // название курса интереса (или null)
    private String  managerName;  // имя назначенного менеджера (или null)
    private Instant occurredAt;   // когда произошло событие
}
```

**LeadStatusChangedEvent:**
```java
public class LeadStatusChangedEvent {
    private Long        leadId;
    private String      leadName;
    private LeadStatus  oldStatus;
    private LeadStatus  newStatus;
    private Long        managerId;   // кому отправить (null = всем менеджерам)
    private Instant     occurredAt;
}
```

**LeadConvertedEvent:**
```java
public class LeadConvertedEvent {
    private Long    leadId;
    private String  leadName;
    private Long    studentId;
    private String  studentName;
    private Long    managerId;
    private Instant occurredAt;
}
```

**StudentCreatedEvent:**
```java
public class StudentCreatedEvent {
    private Long    studentId;
    private String  studentName;
    private String  phone;
    private String  email;
    private Instant occurredAt;
}
```

> **Почему дублируем данные в событии?** Consumer должен создать Telegram-сообщение, не делая дополнительных запросов к БД. Если Consumer будет запрашивать данные по ID из события, возникает лишнее обращение к БД и temporal coupling (зависимость от того, что данные ещё не удалены). Вложить нужные данные в событие — правильный паттерн.

> **Аннотации:** добавить `@Data` (Lombok) на все Event-классы. Они сериализуются в JSON через Jackson — нужны геттеры.

### 3.3 CrmEventPublisherImpl — реализация

```java
@Service
@RequiredArgsConstructor
public class CrmEventPublisherImpl implements CrmEventPublisher {

    private final RabbitTemplate rabbitTemplate;

    @Override
    public void publishLeadCreated(Lead lead) {
        LeadCreatedEvent event = buildLeadCreatedEvent(lead);
        rabbitTemplate.convertAndSend(
            RabbitMQConstants.EXCHANGE_CRM_EVENTS,
            RabbitMQConstants.ROUTING_LEAD_CREATED,
            event
        );
        log.info("Published LeadCreatedEvent for lead {}", lead.getId());
    }

    // ... аналогично для остальных методов
}
```

**`convertAndSend`:** использует `Jackson2JsonMessageConverter` из `RabbitMQConfig` → событие сериализуется в JSON, включая заголовок `__TypeId__` с именем класса (нужен Consumer для десериализации).

### 3.4 Изменения в существующих компонентах

| Компонент | Что изменить |
|-----------|-------------|
| `LeadServiceImpl` | Убрать `@Autowired TelegramNotificationService`; добавить `@Autowired CrmEventPublisher`; заменить прямые вызовы на `eventPublisher.publishXxx(lead)` |
| `StudentServiceImpl` | Аналогично |
| `SecurityConfig` | Ничего не меняется |

**Важно:** в `LeadServiceImpl` прямые вызовы убираются целиком. Временно уведомления не будут приходить — это нормально. Они вернутся после CCCRM-0070 (Consumer).

---

## 4. Алгоритм выполнения

### 4.1 Создать пакет `event/`

```
src/main/java/com/covenantcode/crm/event/
├── LeadCreatedEvent.java
├── LeadStatusChangedEvent.java
├── LeadConvertedEvent.java
└── StudentCreatedEvent.java
```

Каждый POJO: поля + `@Data` (Lombok) + конструктор без аргументов (нужен Jackson). Используй `@NoArgsConstructor` + `@AllArgsConstructor` или `@Builder`.

### 4.2 Создать CrmEventPublisher

Интерфейс:
```java
public interface CrmEventPublisher {
    void publishLeadCreated(Lead lead);
    void publishLeadStatusChanged(Lead lead, LeadStatus oldStatus);
    void publishLeadConverted(Lead lead, Student student);
    void publishStudentCreated(Student student);
}
```

Реализация: `CrmEventPublisherImpl` с `RabbitTemplate`, 4 метода, каждый:
1. Собрать нужный Event-POJO из entity
2. Вызвать `rabbitTemplate.convertAndSend(exchange, routingKey, event)`
3. Залогировать `log.info(...)`

### 4.3 Обновить LeadServiceImpl

```java
// УДАЛИТЬ:
@Autowired
private TelegramNotificationService telegramNotificationService;

// ДОБАВИТЬ:
@Autowired
private CrmEventPublisher eventPublisher;

// В методе create():
// БЫЛО: telegramNotificationService.notifyLeadCreated(lead);
// СТАЛО:
eventPublisher.publishLeadCreated(lead);

// В методе updateStatus():
// БЫЛО: telegramNotificationService.notifyLeadStatusChanged(lead, oldStatus);
// СТАЛО:
eventPublisher.publishLeadStatusChanged(lead, oldStatus);

// В методе convert():
// БЫЛО: telegramNotificationService.notifyLeadConverted(lead, student);
// СТАЛО:
eventPublisher.publishLeadConverted(lead, student);
```

### 4.4 Обновить StudentServiceImpl

```java
// В методе create():
// БЫЛО: telegramNotificationService.notifyStudentCreated(student);
// СТАЛО:
eventPublisher.publishStudentCreated(student);
```

---

## 5. Примеры поведения

### 5.1 Трассировка события через RabbitMQ

```
1. POST /api/v1/leads  →  LeadServiceImpl.create()
2. Lead сохранён в PostgreSQL
3. eventPublisher.publishLeadCreated(lead)
4. rabbitTemplate.convertAndSend("crm.events", "crm.lead.created", event)
5. RabbitMQ: Exchange "crm.events" → Queue "crm.notifications"
6. Ответ клиенту: 201 Created  ← ещё до того, как Consumer обработает сообщение!
```

Шаг 6 происходит **до** обработки события Consumer-ом. Это и есть асинхронность: API-ответ не ждёт Telegram.

### 5.2 Проверка через Management UI

После `POST /api/v1/leads`:
- RabbitMQ Management UI → Queues → `crm.notifications` → `Messages ready: 1`
- После того как Consumer прочитает (CCCRM-0070): `Messages ready: 0`

Пока Consumer не реализован, сообщения будут накапливаться в очереди — это нормально для промежуточного состояния.

### 5.3 Просмотр сообщения в очереди

В Management UI: Queues → `crm.notifications` → кнопка `Get Messages`:
```json
{
  "leadId": 42,
  "leadName": "Иван Петров",
  "phone": "+79001234567",
  "email": "ivan@example.com",
  "courseName": "Python для начинающих",
  "managerName": "Анна Менеджер",
  "occurredAt": "2026-06-25T10:30:00Z"
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тест (`CrmEventPublisherImplTest`)

**Тест 1:** `publishLeadCreated(lead)` вызывает `RabbitTemplate.convertAndSend` с правильными аргументами
- Мок `RabbitTemplate`
- Создать фиктивный `Lead` с данными
- Вызвать `eventPublisher.publishLeadCreated(lead)`
- Verify: `rabbitTemplate.convertAndSend(EXCHANGE_CRM_EVENTS, ROUTING_LEAD_CREATED, <any LeadCreatedEvent>)`

**Тест 2:** `publishLeadStatusChanged` → правильный routing key `ROUTING_LEAD_STATUS_CHANGED`

### 6.2 Unit-тест (`LeadServiceImplTest`)

**Тест 3:** при создании лида вызывается `eventPublisher.publishLeadCreated(...)`, но НЕ вызывается `TelegramNotificationService`
- Убедиться, что в LeadServiceImpl больше нет зависимости от `TelegramNotificationService`

---

## 7. Критерии успеха

- ✅ Пакет `event/` создан: 4 POJO с Lombok-аннотациями
- ✅ `CrmEventPublisher` интерфейс + `CrmEventPublisherImpl` реализация
- ✅ `LeadServiceImpl` не зависит от `TelegramNotificationService`
- ✅ `StudentServiceImpl` не зависит от `TelegramNotificationService`
- ✅ После `POST /leads` в очереди `crm.notifications` появляется сообщение (Management UI)
- ✅ Сообщение содержит корректный JSON с полями события
- ✅ Unit-тесты: 3 сценария, зелёные
- ✅ `mvn clean install` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0069`