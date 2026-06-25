# Техническое задание: CRM | Backend | RabbitMQ — инфраструктура и конфигурация

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Зачем брокер сообщений](#2-зачем-брокер-сообщений)
3. [Архитектура RabbitMQ в проекте](#3-архитектура-rabbitmq-в-проекте)
4. [Зависимости и конфигурация](#4-зависимости-и-конфигурация)
5. [Алгоритм выполнения](#5-алгоритм-выполнения)
6. [Проверка результата](#6-проверка-результата)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Подключить RabbitMQ к проекту и настроить инфраструктуру очередей: Exchange, Queue, Binding. Это фундамент для трёх последующих задач:
- **CCCRM-0069** — публикация доменных событий из сервисов
- **CCCRM-0070** — асинхронная обработка событий (Telegram-уведомления)
- **CCCRM-0071** — Retry и Dead Letter Queue

**Контекст:** задача выполняется после CCCRM-0047 (Telegram-уведомления реализованы синхронно) и CCCRM-0064 (Redis инфраструктура добавлена в docker-compose). RabbitMQ поднимается рядом с Redis, Prometheus и Grafana.

---

## 2. Зачем брокер сообщений

### Сравнение: прямой вызов vs очередь

**Синхронный вызов (текущее состояние после CCCRM-0047):**
```
LeadServiceImpl.create()
  → TelegramNotificationService.notifyLeadCreated()
    → HTTP запрос к Telegram API (сеть!)
      → если Telegram недоступен → ошибка
        → лид не создаётся? или ошибка игнорируется?
```

**Через очередь (после CCCRM-0069–0070):**
```
LeadServiceImpl.create()
  → опубликовать событие в RabbitMQ (локально, ~1 мс)
    → вернуть ответ клиенту ✅

                      ↓ (асинхронно, в другом потоке/процессе)
              TelegramConsumer читает событие
                → HTTP запрос к Telegram API
                  → если Telegram недоступен → retry
                    → если всё равно не получилось → DLQ (не теряем)
```

**Что даёт брокер:**
| Характеристика | Прямой вызов | Через очередь |
|----------------|-------------|--------------|
| Связность | Тесная (сервис знает о Telegram) | Слабая (сервис знает только о событии) |
| Надёжность | Теряем уведомление при сбое | Retry + DLQ — ничего не теряем |
| Скорость ответа API | +100–500 мс (HTTP к Telegram) | +1 мс (публикация в очередь) |
| Масштабируемость | Один consumer | Несколько consumers параллельно |
| Добавить новый получатель | Изменить сервис | Добавить consumer, сервис не меняется |

### Основные понятия RabbitMQ

```
Producer → Exchange → (binding + routing key) → Queue → Consumer
```

**Exchange** — маршрутизатор. Получает сообщение от Producer и направляет в одну или несколько Queue по правилам.

**Типы Exchange:**
| Тип | Маршрутизация | Когда использовать |
|-----|-------------|-------------------|
| **Direct** | Точное совпадение routing key | Один тип сообщений → одна очередь |
| **Topic** | Pattern matching (`crm.lead.*`) | Разные типы событий → разные обработчики |
| **Fanout** | Всем очередям | Broadcast: уведомить всех подписчиков |
| **Headers** | По заголовкам | Редко, специфичные случаи |

**В нашем проекте используем Topic Exchange** — он гибкий: один Publisher публикует разные типы событий с разными routing key, а разные Consumers подписываются на нужные им паттерны.

---

## 3. Архитектура RabbitMQ в проекте

### Топология

```
                        ┌─────────────────────────────┐
                        │  Exchange: crm.events        │
                        │  Type: Topic                 │
                        └─────────┬───────────────────┘
                                  │
          routing key pattern: crm.#
                                  │
                    ┌─────────────▼──────────────┐
                    │  Queue: crm.notifications   │
                    │  (durable, TTL 24h)         │
                    └─────────────┬──────────────┘
                                  │ on failure (x-dead-letter)
                    ┌─────────────▼──────────────┐
                    │  Queue: crm.notifications   │
                    │          .dlq               │
                    └────────────────────────────┘
```

### Routing Keys

| Событие | Routing Key |
|---------|------------|
| Лид создан | `crm.lead.created` |
| Статус лида изменился | `crm.lead.status.changed` |
| Лид конвертирован | `crm.lead.converted` |
| Студент создан | `crm.student.created` |

**Consumer** подписывается на паттерн `crm.#` — получает все события CRM. В будущем можно добавить второй Consumer с паттерном `crm.lead.*` — только события лидов.

### Константы — создать класс `RabbitMQConstants`

```java
public final class RabbitMQConstants {
    public static final String EXCHANGE_CRM_EVENTS    = "crm.events";
    public static final String QUEUE_NOTIFICATIONS     = "crm.notifications";
    public static final String QUEUE_NOTIFICATIONS_DLQ = "crm.notifications.dlq";
    public static final String ROUTING_LEAD_CREATED         = "crm.lead.created";
    public static final String ROUTING_LEAD_STATUS_CHANGED  = "crm.lead.status.changed";
    public static final String ROUTING_LEAD_CONVERTED       = "crm.lead.converted";
    public static final String ROUTING_STUDENT_CREATED      = "crm.student.created";
}
```

---

## 4. Зависимости и конфигурация

### 4.1 pom.xml

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

### 4.2 application.yml — добавить блок RabbitMQ

```yaml
spring:
  rabbitmq:
    host: ${RABBITMQ_HOST:localhost}
    port: ${RABBITMQ_PORT:5672}
    username: ${RABBITMQ_USERNAME:guest}
    password: ${RABBITMQ_PASSWORD:guest}
    virtual-host: /
    listener:
      simple:
        acknowledge-mode: manual      # подтверждение вручную — контроль над retry
        retry:
          enabled: false              # retry настраивается в CCCRM-0071 через DLQ
```

### 4.3 RabbitMQConfig.java — создать

**Путь:** `src/main/java/com/covenantcode/crm/config/RabbitMQConfig.java`

```java
@Configuration
public class RabbitMQConfig {

    // 1. Exchange
    @Bean
    public TopicExchange crmEventsExchange() {
        return ExchangeBuilder
            .topicExchange(RabbitMQConstants.EXCHANGE_CRM_EVENTS)
            .durable(true)   // переживает перезапуск RabbitMQ
            .build();
    }

    // 2. Dead Letter Queue — объявить первой (нужна при создании основной очереди)
    @Bean
    public Queue notificationsDlq() {
        return QueueBuilder
            .durable(RabbitMQConstants.QUEUE_NOTIFICATIONS_DLQ)
            .build();
    }

    // 3. Основная очередь со ссылкой на DLQ
    @Bean
    public Queue notificationsQueue() {
        return QueueBuilder
            .durable(RabbitMQConstants.QUEUE_NOTIFICATIONS)
            .withArgument("x-dead-letter-exchange", "")         // default exchange
            .withArgument("x-dead-letter-routing-key",
                          RabbitMQConstants.QUEUE_NOTIFICATIONS_DLQ)
            .withArgument("x-message-ttl", 86_400_000)          // TTL 24ч (мс)
            .build();
    }

    // 4. Binding: очередь ← exchange, паттерн crm.#
    @Bean
    public Binding notificationsBinding(Queue notificationsQueue,
                                        TopicExchange crmEventsExchange) {
        return BindingBuilder
            .bind(notificationsQueue)
            .to(crmEventsExchange)
            .with("crm.#");   // все routing key, начинающиеся с "crm."
    }

    // 5. JSON-конвертер сообщений (не Java-сериализация!)
    @Bean
    public MessageConverter jsonMessageConverter() {
        return new Jackson2JsonMessageConverter();
    }

    // 6. RabbitTemplate с JSON-конвертером
    @Bean
    public RabbitTemplate rabbitTemplate(ConnectionFactory factory) {
        RabbitTemplate template = new RabbitTemplate(factory);
        template.setMessageConverter(jsonMessageConverter());
        return template;
    }
}
```

**Почему `durable(true)`:** при перезапуске RabbitMQ сообщения в durable-очереди сохраняются на диске. Без этого при рестарте брокера все непрочитанные уведомления теряются.

**Почему `acknowledge-mode: manual`:** Spring позволяет подтверждать (`ack`) получение сообщения вручную. Если consumer упал до обработки — RabbitMQ повторно доставит сообщение. Автоматический `ack` подтверждает получение сразу, и при падении consumer сообщение теряется.

### 4.4 docker-compose.yml — добавить RabbitMQ

```yaml
  rabbitmq:
    image: rabbitmq:3.13-management-alpine
    container_name: crm-rabbitmq-dev
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    ports:
      - "5672:5672"     # AMQP protocol
      - "15672:15672"   # Management UI
    volumes:
      - rabbitmq_dev_data:/var/lib/rabbitmq
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "ping"]
      interval: 15s
      timeout: 10s
      retries: 5
    networks:
      - crm-dev-network
```

Добавить в `depends_on` сервиса `crm-service`:
```yaml
      rabbitmq:
        condition: service_healthy
```

Добавить volume:
```yaml
volumes:
  rabbitmq_dev_data:
```

**`management-alpine`:** образ с Management UI — веб-интерфейс на порту `15672`. Там видны все Exchange, Queue, сообщения, скорость publishing/consuming, DLQ — незаменимо для отладки.

---

## 5. Алгоритм выполнения

1. Добавить зависимость в `pom.xml`.
2. Создать константы `RabbitMQConstants`.
3. Создать `RabbitMQConfig.java` с Exchange, Queues, Binding, конвертером.
4. Обновить `application.yml`.
5. Добавить RabbitMQ в `docker-compose.yml`.
6. Запустить: `docker compose up -d rabbitmq`.
7. Проверить (раздел 6).

---

## 6. Проверка результата

### 6.1 Management UI

Открыть: `http://localhost:15672` (логин: `guest` / `guest`)

- Вкладка `Exchanges` → должен быть `crm.events` типа `topic`
- Вкладка `Queues` → должны быть `crm.notifications` и `crm.notifications.dlq`
- Кнопка `Publish message` в очереди → отправить тестовое сообщение → проверить счётчик

> Если Exchange и Queue не появляются при старте Spring Boot — они создаются ленивно при первом подключении. Запусти приложение и проверь снова.

### 6.2 Приложение

```bash
docker compose up -d rabbitmq
mvn spring-boot:run

# Проверить здоровье RabbitMQ в actuator
curl http://localhost:8082/actuator/health | grep rabbit
# "rabbit": { "status": "UP" }
```

---

## 7. Критерии успеха

- ✅ `spring-boot-starter-amqp` добавлен в `pom.xml`
- ✅ `RabbitMQConfig.java` создан: Topic Exchange, основная очередь + DLQ, binding `crm.#`, JSON-конвертер
- ✅ RabbitMQ добавлен в `docker-compose.yml` с Management UI (`:15672`) и healthcheck
- ✅ `docker compose up -d` поднимает RabbitMQ без ошибок
- ✅ Management UI доступен: Exchange `crm.events` и Queue `crm.notifications` видны
- ✅ `/actuator/health` показывает `"rabbit": { "status": "UP" }`
- ✅ `mvn clean install` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0068`