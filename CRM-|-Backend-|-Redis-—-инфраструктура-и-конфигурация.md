# Техническое задание: CRM | Backend | Redis — инфраструктура и конфигурация

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Почему Redis](#2-почему-redis)
3. [Зависимости и конфигурация](#3-зависимости-и-конфигурация)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Проверка результата](#5-проверка-результата)
6. [Критерии успеха](#6-критерии-успеха)

---

## 1. Цель задачи

Подключить Redis к проекту и настроить базовую конфигурацию. Это фундамент для трёх последующих задач:
- **CCCRM-0065** — хранение refresh-токенов
- **CCCRM-0066** — блэклист access-токенов
- **CCCRM-0067** — кэширование данных через Spring Cache

После выполнения Redis поднимается вместе с остальным стеком через `docker compose up -d`, приложение подключается к нему, `/actuator/health` показывает статус Redis.

---

## 2. Почему Redis

**Redis (Remote Dictionary Server)** — это in-memory хранилище данных, работающее принципиально иначе, чем PostgreSQL:

| Характеристика | PostgreSQL | Redis |
|----------------|-----------|-------|
| Где хранит данные | На диске | В оперативной памяти |
| Типичная задержка | 1–100 мс | 0.1–1 мс |
| Модель данных | Таблицы, SQL | Ключ-значение + структуры (List, Set, Hash, Sorted Set) |
| TTL (время жизни) | Нет встроенного | Встроенный TTL на любой ключ |
| Персистентность | Всегда | Опциональная (RDB snapshots / AOF logs) |

**Для чего Redis подходит идеально:**
- Временные данные с ограниченным сроком жизни (токены, OTP, сессии)
- Кэш часто читаемых данных для снижения нагрузки на БД
- Очереди, счётчики, rate limiting

**Для чего Redis не подходит:**
- Основное хранилище бизнес-данных (при перезапуске без персистентности данные теряются)
- Сложные запросы с JOIN-ами и агрегациями

**В нашем проекте Redis используется для:** refresh-токенов (TTL 7 дней), блэклиста access-токенов (TTL = оставшееся время жизни токена), кэша курсов и преподавателей (TTL 10 мин).

---

## 3. Зависимости и конфигурация

### 3.1 pom.xml — добавить зависимость

```xml
<!-- Redis + Spring Cache через Lettuce (default клиент, не требует доп. зависимостей) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

> `spring-boot-starter-data-redis` включает `Lettuce` — асинхронный, thread-safe Redis-клиент. Альтернатива — `Jedis`, но Lettuce предпочтителен для Spring Boot 3.x.

### 3.2 application.yml — добавить блок Redis

```yaml
spring:
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
      password: ${REDIS_PASSWORD:}     # пусто для локальной разработки
      timeout: 2000ms                  # таймаут подключения
      lettuce:
        pool:
          max-active: 10               # макс. активных соединений
          max-idle: 5
          min-idle: 1
          max-wait: -1ms               # ждать соединение неограниченно

management:
  health:
    redis:
      enabled: true                    # показывать статус Redis в /actuator/health
```

### 3.3 application-dev.yml — добавить

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
```

### 3.4 application-prod.yml — добавить

```yaml
spring:
  data:
    redis:
      host: ${REDIS_HOST}
      port: ${REDIS_PORT:6379}
      password: ${REDIS_PASSWORD}
```

### 3.5 RedisConfig.java — создать

**Путь:** `src/main/java/com/covenantcode/crm/config/RedisConfig.java`

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, String> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, String> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        // Хранить ключи и значения как строки UTF-8 (не Java-сериализация!)
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());
        template.setHashValueSerializer(new StringRedisSerializer());
        template.afterPropertiesSet();
        return template;
    }
}
```

**Почему `StringRedisSerializer`, а не дефолтный `JdkSerializationRedisSerializer`:**
- JDK-сериализация создаёт бинарные данные — в Redis CLI они нечитаемы, отладка невозможна
- String-сериализация хранит данные как обычный текст — ключи и значения видны в Redis CLI
- Кроме того, JDK-формат привязан к конкретной версии класса — при изменении модели ломаются все кэшированные данные

### 3.6 docker-compose.yml — добавить Redis

Добавить сервис после `crm-service`:

```yaml
  redis:
    image: redis:7.2-alpine
    container_name: crm-redis-dev
    ports:
      - "6379:6379"
    command: redis-server --save 60 1 --loglevel warning
    volumes:
      - redis_dev_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - crm-dev-network
```

Добавить в секцию `depends_on` сервиса `crm-service`:
```yaml
    depends_on:
      postgres:
        condition: service_healthy
      redis:                            # ← добавить
        condition: service_healthy
```

Добавить в секцию `volumes`:
```yaml
volumes:
  postgres_dev_data:
  redis_dev_data:        # ← добавить
  prometheus_dev_data:
  grafana_dev_data:
```

**Зачем `--save 60 1`:** Redis будет делать snapshot на диск каждые 60 секунд, если изменился хотя бы 1 ключ. Это защищает от потери данных при перезапуске контейнера в dev-окружении.

---

## 4. Алгоритм выполнения

1. Добавить зависимость в `pom.xml`.
2. Обновить `application.yml`, `application-dev.yml`, `application-prod.yml`.
3. Создать `RedisConfig.java`.
4. Добавить Redis-сервис в `docker-compose.yml`.
5. Обновить `depends_on` для `crm-service` и `volumes`.
6. Запустить стек: `docker compose up -d`.
7. Проверить подключение (раздел 5).

---

## 5. Проверка результата

### 5.1 Redis запущен

```bash
docker compose up -d redis

# Проверить через redis-cli внутри контейнера
docker exec -it crm-redis-dev redis-cli ping
# Ожидаемый ответ: PONG
```

### 5.2 Приложение подключилось

```bash
# Запустить приложение (Redis уже должен быть запущен)
mvn spring-boot:run

# Проверить здоровье Redis в actuator
curl http://localhost:8082/actuator/health | python3 -m json.tool
```

**Ожидаемый вывод:**
```json
{
  "status": "UP",
  "components": {
    "redis": {
      "status": "UP",
      "details": {
        "version": "7.2.x"
      }
    },
    "db": { "status": "UP" }
  }
}
```

### 5.3 RedisTemplate работает

Написать быстрый тест через CommandLineRunner или unit-тест:
```java
// Сохранить
redisTemplate.opsForValue().set("test-key", "hello-redis", Duration.ofSeconds(10));

// Прочитать
String value = redisTemplate.opsForValue().get("test-key");
// value == "hello-redis"
```

---

## 6. Критерии успеха

- ✅ `spring-boot-starter-data-redis` добавлен в `pom.xml`
- ✅ `RedisConfig.java` создан, `RedisTemplate<String, String>` настроен со StringRedisSerializer
- ✅ Redis-сервис добавлен в `docker-compose.yml` с healthcheck
- ✅ `docker compose up -d` поднимает Redis без ошибок
- ✅ `/actuator/health` показывает `"redis": { "status": "UP" }`
- ✅ `mvn clean install` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0064`