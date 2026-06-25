# Техническое задание: CRM | Backend | Retry-механизм и Dead Letter Queue

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Проблема: временные сбои](#2-проблема-временные-сбои)
3. [Решение: Retry с exponential backoff через RabbitMQ](#3-решение-retry-с-exponential-backoff-через-rabbitmq)
4. [Архитектура Retry в RabbitMQ](#4-архитектура-retry-в-rabbitmq)
5. [Алгоритм выполнения](#5-алгоритм-выполнения)
6. [Мониторинг DLQ](#6-мониторинг-dlq)
7. [Требования к тестам](#7-требования-к-тестам)
8. [Критерии успеха](#8-критерии-успеха)

---

## 1. Цель задачи

Настроить автоматические повторные попытки (retry) при сбоях обработки сообщений. После трёх неудачных попыток сообщение перемещается в Dead Letter Queue (DLQ). Добавить мониторинг DLQ для алертов.

**После выполнения:**
- Telegram временно недоступен → 3 автоматические повторные попытки с паузами 5s → 25s → 125s
- Если после всех попыток обработать не удалось → сообщение в DLQ (не потеряно)
- Метрика `crm.rabbitmq.dlq.size` — видна в Grafana: если > 0, что-то сломалось

**Контекст:** задача выполняется после CCCRM-0070. Consumer уже работает; сейчас при ошибке сообщение сразу идёт в DLQ. В этой задаче добавляем промежуточные retry-попытки.

---

## 2. Проблема: временные сбои

### Почему нужен retry

Telegram Bot API — внешний сервис. Он может:
- Временно вернуть `503 Service Unavailable` (rate limit, деплой)
- Дать timeout сети на несколько секунд
- Вернуться к жизни через 30 секунд

Без retry: `notifyLeadCreated()` бросает IOException → Consumer делает `basicNack` → сообщение в DLQ. Менеджер не получил уведомление о новом лиде. Навсегда.

С retry: первая попытка — timeout → подождать 5 сек → вторая попытка — timeout → подождать 25 сек → третья попытка — Telegram ожил → уведомление доставлено. Менеджер получил уведомление с задержкой 30 секунд, но получил.

### Почему exponential backoff (экспоненциальная задержка)

| Стратегия | Попытки | Пауза |
|-----------|---------|-------|
| Фиксированная | 3 | 5s + 5s + 5s = 15s |
| Exponential | 3 | 5s + 25s + 125s = 155s |

Exponential дает возможность сервису восстановиться без перегрузки запросами. При фиксированной паузе 1 секунда и 100 Consumer-ах — 100 запросов в секунду к Telegram, что само по себе может быть причиной rate limit.

---

## 3. Решение: Retry с exponential backoff через RabbitMQ

### Два подхода к retry в RabbitMQ

**Подход A — Spring Retry interceptor (в коде):**
```java
@Bean
public SimpleMessageListenerContainer listenerContainer(...) {
    container.setAdviceChain(RetryInterceptorBuilder
        .stateless()
        .maxAttempts(3)
        .backOffOptions(5000, 5.0, 125000)
        .build());
}
```
Плюсы: просто настроить. Минусы: retry блокирует Consumer-поток, RabbitMQ не видит retry в Management UI.

**Подход B — Retry через Dead Letter Queue (инфраструктурный):**
Создать промежуточную очередь с TTL. Сообщение при ошибке → `retry queue` (с TTL = задержка) → после TTL автоматически возвращается в основную очередь → Consumer пробует снова.

Плюсы: Consumer-поток не блокируется, retry виден в Management UI, работает даже если приложение перезапустилось между попытками.

**В нашем проекте используем Подход A (Spring Retry)** — он проще для учебного проекта и достаточен при одном экземпляре приложения. Подход B — продвинутый вариант, упомянуть как "следующий уровень".

---

## 4. Архитектура Retry в RabbitMQ

### 4.1 Топология с retry

```
                    ┌──────────────────────────┐
                    │  Queue: crm.notifications │
                    │  Consumer: attempt 1      │
                    │    ↓ fail                │
                    │  Consumer: attempt 2      │ ← Spring Retry
                    │    ↓ fail                │   (backoff: 5s)
                    │  Consumer: attempt 3      │
                    │    ↓ fail                │   (backoff: 25s)
                    └──────────┬───────────────┘
                               │ maxAttempts exceeded
                               ▼
                    ┌──────────────────────────┐
                    │  Queue: crm.notifications │
                    │         .dlq              │
                    └──────────────────────────┘
```

### 4.2 Параметры retry

| Параметр | Значение | Пояснение |
|----------|---------|----------|
| maxAttempts | 3 | Максимум попыток (включая первую) |
| initialInterval | 5 000 мс | Пауза перед второй попыткой |
| multiplier | 5.0 | Коэффициент увеличения паузы |
| maxInterval | 125 000 мс | Максимальная пауза |

Паузы: 1-я попытка (сразу) → 5с → 2-я → 25с → 3-я → fail → DLQ.

---

## 5. Алгоритм выполнения

### 5.1 Обновить RabbitMQConfig.java

Добавить Retry Advice:

```java
@Bean
public SimpleRabbitListenerContainerFactory rabbitListenerContainerFactory(
        ConnectionFactory connectionFactory,
        MessageConverter jsonMessageConverter) {

    SimpleRabbitListenerContainerFactory factory =
        new SimpleRabbitListenerContainerFactory();
    factory.setConnectionFactory(connectionFactory);
    factory.setMessageConverter(jsonMessageConverter);
    factory.setAcknowledgeMode(AcknowledgeMode.MANUAL);

    // Retry с exponential backoff
    RetryInterceptorBuilder<?, ?> retryBuilder = RetryInterceptorBuilder
        .stateless()
        .maxAttempts(3)
        .backOffOptions(5_000, 5.0, 125_000);  // initial=5s, multiplier=5, max=125s

    factory.setAdviceChain(retryBuilder.build());

    return factory;
}
```

**Совместимость с MANUAL ack:** при использовании `setAdviceChain` + `MANUAL` нужно убедиться, что `TelegramNotificationConsumer.handleEvent` бросает исключение (а не делает `basicNack` вручную при исчерпании попыток). Retry Interceptor сам управляет повторами; когда попытки исчерпаны — сообщение направляется в DLQ через конфигурацию x-dead-letter.

**Важно:** убрать блок `try/catch` из Consumer-метода (или изменить его) — пусть исключение пробросится наружу в RetryInterceptor:

```java
// CCCRM-0070 Consumer — адаптировать:
@RabbitListener(queues = RabbitMQConstants.QUEUE_NOTIFICATIONS, ackMode = "MANUAL")
public void handleEvent(Message message, Channel channel) throws Exception {
    String routingKey = message.getMessageProperties().getReceivedRoutingKey();
    dispatch(routingKey, message.getBody()); // если бросает — RetryInterceptor перехватывает
    channel.basicAck(message.getMessageProperties().getDeliveryTag(), false);
    // basicNack при исчерпании попыток вызывается Interceptor-ом автоматически
}
```

### 5.2 Счётчик попыток в логе

Добавить в `TelegramNotificationConsumer` логирование попытки:

```java
import org.springframework.retry.support.RetrySynchronizationManager;

log.warn("Processing attempt {} for routing key {}",
    RetrySynchronizationManager.getContext() != null
        ? RetrySynchronizationManager.getContext().getRetryCount() + 1
        : 1,
    routingKey);
```

---

## 6. Мониторинг DLQ

### 6.1 Метрика размера DLQ

Создать `RabbitMQMetrics` компонент:

**Путь:** `src/main/java/com/covenantcode/crm/metrics/RabbitMQMetrics.java`

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class RabbitMQMetrics {

    private final RabbitAdmin rabbitAdmin;
    private final MeterRegistry meterRegistry;

    @PostConstruct
    public void registerMetrics() {
        Gauge.builder("crm.rabbitmq.dlq.size",
                      this, RabbitMQMetrics::getDlqSize)
             .description("Number of messages in DLQ")
             .register(meterRegistry);
    }

    private double getDlqSize() {
        try {
            Properties props = rabbitAdmin.getQueueProperties(
                RabbitMQConstants.QUEUE_NOTIFICATIONS_DLQ);
            if (props == null) return 0.0;
            return ((Integer) props.get("QUEUE_MESSAGE_COUNT")).doubleValue();
        } catch (Exception e) {
            log.warn("Could not get DLQ size: {}", e.getMessage());
            return -1.0;
        }
    }
}
```

**`RabbitAdmin`** — Spring AMQP-компонент для административных операций. Добавить бин в `RabbitMQConfig`:
```java
@Bean
public RabbitAdmin rabbitAdmin(ConnectionFactory connectionFactory) {
    return new RabbitAdmin(connectionFactory);
}
```

### 6.2 Добавить панель в Grafana Dashboard (CCCRM-0063)

В секцию бизнес-метрик (Row 4) добавить Stat-панель:

```
Title: DLQ Messages
PromQL: crm_rabbitmq_dlq_size
Thresholds:
  0   → зелёный (норма)
  1   → красный (есть проблемы!)
```

**Операционный runbook для DLQ:**

> Если `crm_rabbitmq_dlq_size > 0`:
> 1. Открыть RabbitMQ Management UI → Queues → `crm.notifications.dlq`
> 2. Кнопка `Get Messages` → прочитать тело и routing key
> 3. Определить причину (Telegram недоступен? Неверный Chat ID? Баг в коде?)
> 4. После устранения: кнопка `Move Messages` (плагин `rabbitmq_shovel`) или вручную republish в `crm.notifications`
> 5. Если баг в коде — сначала исправить + задеплоить, потом republish

---

## 7. Требования к тестам

### 7.1 Unit-тест (`TelegramNotificationConsumerRetryTest`)

**Тест 1:** Consumer бросает исключение N раз → после `maxAttempts` сообщение идёт в DLQ
- Использовать `@SpringBootTest` с `SimpleCacheManager` и in-memory RabbitMQ (через Testcontainers или embedded AMQP)
- Мок `TelegramNotificationService`: первые 2 вызова бросают `RuntimeException`, 3-й успешен
- Проверить: `telegramService` вызван 3 раза (2 retry + 1 успех)

**Тест 2:** если все 3 попытки неудачны → сообщение оказывается в DLQ
- Мок `telegramService`: всегда бросает исключение
- После обработки: проверить что `crm.notifications.dlq` содержит 1 сообщение

### 7.2 Интеграционный тест

**Тест 3:** `crm.rabbitmq.dlq.size` метрика = 0 при пустой DLQ

---

## 8. Критерии успеха

- ✅ `SimpleRabbitListenerContainerFactory` настроен с RetryInterceptor (3 попытки, backoff 5s→25s→125s)
- ✅ При временном сбое Consumer делает 3 попытки перед DLQ (видно в логах: `attempt 1`, `attempt 2`, `attempt 3`)
- ✅ После 3 неудачных попыток сообщение появляется в `crm.notifications.dlq` (Management UI)
- ✅ Метрика `crm.rabbitmq.dlq.size` экспортируется через `/actuator/prometheus`
- ✅ Grafana-панель "DLQ Messages" показывает красный threshold при значении > 0
- ✅ Unit-тесты: 2 сценария, зелёные
- ✅ PR открыт на ветке `feature/CCCRM-0071`