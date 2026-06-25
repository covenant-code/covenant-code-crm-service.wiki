# Техническое задание: CRM | Backend | Telegram Consumer (асинхронная обработка)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Архитектура Consumer](#2-архитектура-consumer)
3. [Алгоритм выполнения](#3-алгоритм-выполнения)
4. [Обработка ошибок и ack/nack](#4-обработка-ошибок-и-acknack)
5. [Примеры поведения](#5-примеры-поведения)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Создать `TelegramNotificationConsumer` — компонент, который читает события из очереди RabbitMQ и вызывает существующий `TelegramNotificationService`. Это замыкает цепочку асинхронной архитектуры.

**До этой задачи:**
```
LeadServiceImpl → eventPublisher → RabbitMQ queue ← (никто не читает)
```

**После этой задачи:**
```
LeadServiceImpl → eventPublisher → RabbitMQ queue → TelegramNotificationConsumer → TelegramNotificationService → Telegram
```

**Ключевой момент:** `TelegramNotificationService` из CCCRM-0047 остаётся без изменений. Меняется только то, кто его вызывает — теперь не сервис напрямую, а Consumer асинхронно.

**Контекст:** задача выполняется после CCCRM-0069 (события публикуются в очередь). Требует: CCCRM-0047, CCCRM-0068, CCCRM-0069.

---

## 2. Архитектура Consumer

### 2.1 Схема взаимодействия

```
RabbitMQ Queue: crm.notifications
        │
        │ @RabbitListener
        ▼
TelegramNotificationConsumer
  ├─ LeadCreatedEvent       → telegramService.notifyLeadCreated(...)
  ├─ LeadStatusChangedEvent → telegramService.notifyLeadStatusChanged(...)
  ├─ LeadConvertedEvent     → telegramService.notifyLeadConverted(...)
  └─ StudentCreatedEvent    → telegramService.notifyStudentCreated(...)
```

### 2.2 Новые компоненты

| Компонент | Путь | Описание |
|-----------|------|---------|
| `TelegramNotificationConsumer` | `consumer/TelegramNotificationConsumer.java` | `@RabbitListener` — читает очередь, диспетчеризует по типу |

### 2.3 Структура Consumer

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class TelegramNotificationConsumer {

    private final TelegramNotificationService telegramNotificationService;
    private final ObjectMapper objectMapper;

    @RabbitListener(
        queues = RabbitMQConstants.QUEUE_NOTIFICATIONS,
        ackMode = "MANUAL"
    )
    public void handleEvent(Message message, Channel channel) throws IOException {
        String routingKey = message.getMessageProperties().getReceivedRoutingKey();
        byte[] body = message.getBody();
        long deliveryTag = message.getMessageProperties().getDeliveryTag();

        try {
            dispatch(routingKey, body);
            channel.basicAck(deliveryTag, false);   // подтвердить успешную обработку
        } catch (Exception e) {
            log.error("Failed to process message with routing key {}: {}", routingKey, e.getMessage());
            channel.basicNack(deliveryTag, false, false); // отправить в DLQ
        }
    }

    private void dispatch(String routingKey, byte[] body) throws IOException {
        switch (routingKey) {
            case RabbitMQConstants.ROUTING_LEAD_CREATED -> {
                LeadCreatedEvent event = objectMapper.readValue(body, LeadCreatedEvent.class);
                // передать в TelegramNotificationService данные из события
                telegramNotificationService.notifyLeadCreated(
                    event.getLeadId(), event.getLeadName(), event.getPhone(),
                    event.getCourseName(), event.getManagerName()
                );
            }
            case RabbitMQConstants.ROUTING_LEAD_STATUS_CHANGED -> {
                LeadStatusChangedEvent event = objectMapper.readValue(body, LeadStatusChangedEvent.class);
                telegramNotificationService.notifyLeadStatusChanged(
                    event.getLeadId(), event.getLeadName(), event.getOldStatus(),
                    event.getNewStatus(), event.getManagerId()
                );
            }
            case RabbitMQConstants.ROUTING_LEAD_CONVERTED -> {
                LeadConvertedEvent event = objectMapper.readValue(body, LeadConvertedEvent.class);
                telegramNotificationService.notifyLeadConverted(
                    event.getLeadId(), event.getLeadName(),
                    event.getStudentId(), event.getStudentName(), event.getManagerId()
                );
            }
            case RabbitMQConstants.ROUTING_STUDENT_CREATED -> {
                StudentCreatedEvent event = objectMapper.readValue(body, StudentCreatedEvent.class);
                telegramNotificationService.notifyStudentCreated(
                    event.getStudentId(), event.getStudentName(),
                    event.getPhone(), event.getEmail()
                );
            }
            default -> log.warn("Unknown routing key: {}. Message ignored.", routingKey);
        }
    }
}
```

**Почему `ackMode = "MANUAL"`:** Consumer явно подтверждает обработку (`basicAck`) или сигнализирует о провале (`basicNack`). При `AUTO` RabbitMQ считает сообщение обработанным сразу при доставке — если Consumer упал в процессе, сообщение теряется.

---

## 3. Алгоритм выполнения

### 3.1 Адаптировать TelegramNotificationService

Текущий интерфейс (CCCRM-0047) принимает Entity объекты `Lead` и `Student`. Consumer не имеет доступа к этим Entity — он получает данные из Event POJO. Нужно добавить перегруженные методы или адаптировать интерфейс.

**Вариант A (рекомендуется): добавить новые перегрузки**

```java
// Существующие (оставить для обратной совместимости если нужны):
void notifyLeadCreated(Lead lead);

// Новые перегрузки для Consumer:
void notifyLeadCreated(Long leadId, String leadName, String phone,
                       String courseName, String managerName);
void notifyLeadStatusChanged(Long leadId, String leadName,
                              LeadStatus oldStatus, LeadStatus newStatus,
                              Long managerId);
void notifyLeadConverted(Long leadId, String leadName,
                          Long studentId, String studentName, Long managerId);
void notifyStudentCreated(Long studentId, String studentName,
                           String phone, String email);
```

**Вариант B (альтернатива):** изменить сигнатуры существующих методов — убрать Entity-параметры, принимать только примитивы/строки. Тогда Consumer не нужны перегрузки, но потребуется адаптировать существующие вызовы (если остались прямые).

Выбор — на усмотрение разработчика. Главное: Consumer не должен делать дополнительные запросы к репозиториям.

### 3.2 Создать TelegramNotificationConsumer

Файл: `src/main/java/com/covenantcode/crm/consumer/TelegramNotificationConsumer.java`

Реализовать `dispatch` метод по аналогии с описанием выше.

### 3.3 Проверить конфигурацию Jackson

`ObjectMapper` автоматически доступен как Spring Bean. Убедиться, что он умеет десериализовать `LeadStatus` enum — обычно это работает из коробки, если enum значения совпадают с тем, что опубликовано в событии.

---

## 4. Обработка ошибок и ack/nack

### Три состояния обработки

```
basicAck(deliveryTag, false)    — успех: сообщение удалено из очереди
basicNack(deliveryTag, false, true)  — провал, повторить: сообщение вернётся в очередь
basicNack(deliveryTag, false, false) — провал, не повторять: сообщение уйдёт в DLQ
```

**В нашем Consumer:** при любом Exception → `basicNack(..., false)` — не повторять, отправить в DLQ. Retry-логика реализована в CCCRM-0071 через конфигурацию RabbitMQ, не в коде Consumer.

**Почему не `requeue=true` (повторить):** если Telegram недоступен, все повторные попытки тоже упадут, и сообщение будет бесконечно bouncing в очереди. Лучше отправить в DLQ и разобраться вручную (или через retry в CCCRM-0071).

### Что логировать

```java
catch (Exception e) {
    log.error("Failed to handle {} event (leadId=?): {}",
              routingKey, e.getMessage(), e);
    // Сохрани оригинальный exception в логе — это единственный след для debugging
    channel.basicNack(deliveryTag, false, false);
}
```

---

## 5. Примеры поведения

### 5.1 Полная цепочка — от API до Telegram

```
1. POST /api/v1/leads
   → LeadServiceImpl.create() → lead сохранён → eventPublisher.publishLeadCreated(lead)
   → 201 Created ← (API ответил)

   (асинхронно, миллисекунды спустя)

2. RabbitMQ доставляет сообщение в crm.notifications
3. TelegramNotificationConsumer.handleEvent(message, channel) вызван
4. dispatch("crm.lead.created", body) → десериализация → LeadCreatedEvent
5. telegramNotificationService.notifyLeadCreated(leadId, ...) → HTTP запрос к Telegram
6. Telegram доставляет сообщение менеджеру 📩
7. channel.basicAck() → сообщение удалено из очереди
```

### 5.2 Сценарий: Telegram недоступен

```
5. telegramNotificationService.notifyLeadCreated(...) → бросает IOException
6. catch (Exception e) → log.error(...)
7. channel.basicNack(..., false, false) → сообщение уходит в crm.notifications.dlq
8. В Management UI: crm.notifications.dlq: Messages ready: 1
   (CCCRM-0071 добавит retry и алерты для DLQ)
```

---

## 6. Требования к тестам

### 6.1 Unit-тест (`TelegramNotificationConsumerTest`)

**Тест 1:** приходит сообщение с routing key `crm.lead.created` → вызывается `telegramService.notifyLeadCreated(...)` + `channel.basicAck()`
- Создать `Message` с JSON-телом `LeadCreatedEvent`
- Мок `TelegramNotificationService`, мок `Channel`
- Вызвать `consumer.handleEvent(message, channel)`
- Verify: `telegramService.notifyLeadCreated(...)` вызван 1 раз
- Verify: `channel.basicAck(tag, false)` вызван 1 раз

**Тест 2:** `telegramService` бросает Exception → вызывается `channel.basicNack(..., false, false)` (не ack, не requeue)

**Тест 3:** неизвестный routing key → `telegramService` не вызывается, `basicAck` вызывается (неизвестные события тихо отбрасываем, не DLQ)

### 6.2 Интеграционный тест (Testcontainers RabbitMQ)

Использовать `rabbitmq:3.13-management-alpine` в Testcontainers:

**Тест 1: полная цепочка**
1. Опубликовать `LeadCreatedEvent` в очередь через `RabbitTemplate`
2. Подождать `await().atMost(5, SECONDS).until(...)` (Awaitility)
3. Проверить: `TelegramNotificationService` (мок) вызван с правильными аргументами

---

## 7. Критерии успеха

- ✅ `TelegramNotificationConsumer` создан в пакете `consumer/`
- ✅ `@RabbitListener` слушает очередь `crm.notifications` в ручном режиме ack
- ✅ Все 4 routing key обрабатываются: вызываются соответствующие методы `TelegramNotificationService`
- ✅ При ошибке: `basicNack` без requeue → сообщение уходит в DLQ
- ✅ При успехе: `basicAck` → сообщение удалено из очереди
- ✅ Полный flow проверен руками: `POST /leads` → в Telegram пришло уведомление
- ✅ Unit-тесты: 3 сценария, зелёные
- ✅ Интеграционный тест: 1 сценарий, зелёный
- ✅ PR открыт на ветке `feature/CCCRM-0070`