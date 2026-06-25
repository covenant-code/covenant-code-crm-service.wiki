# Техническое задание: CRM | Backend | Интеграция Prometheus (Actuator + Micrometer)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Что нужно сделать](#2-что-нужно-сделать)
3. [Зависимость и конфигурация](#3-зависимость-и-конфигурация)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Что вы получите в итоге](#5-что-вы-получите-в-итоге)
6. [Проверка результата](#6-проверка-результата)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Подключить экспорт метрик Spring Boot приложения в формате Prometheus. После этой задачи:

- Приложение экспортирует сотни метрик по адресу `/actuator/prometheus`
- Prometheus может их собирать (scrape)
- В следующих задачах (CCCRM-0062, 0063) эти данные будут визуализированы в Grafana

**Почему это важно:** каждое production-приложение должно быть observable — наблюдаемым. Без метрик невозможно понять, что происходит внутри системы после деплоя: работает ли она корректно, есть ли деградация, где узкое место.

**Что такое Prometheus формат:** это текстовый формат, в котором каждая метрика — это строка вида `metric_name{tag="value"} numeric_value timestamp`. Prometheus сам периодически приходит к вашему приложению и забирает (scrape) свежие метрики.

**Что уже есть в проекте:**
- `spring-boot-starter-actuator` — уже подключён
- `management.endpoints.web.exposure.include: health,info,metrics` — уже настроено
- `/actuator/health` — уже открыт в SecurityConfig

**Что нужно добавить:** зависимость `micrometer-registry-prometheus` + открыть `/actuator/prometheus`.

---

## 2. Что нужно сделать

1. Добавить зависимость `micrometer-registry-prometheus` в `pom.xml`.
2. Расширить список экспонируемых Actuator-эндпоинтов: добавить `prometheus`.
3. Открыть `/actuator/prometheus` в `SecurityConfig` без аутентификации — Prometheus-сервер обращается к нему как внешний клиент.
4. Добавить глобальные теги метрик (`application`, `environment`) для фильтрации в Grafana.
5. Настроить параметры `health` для production.
6. Проверить, что метрики доступны.

---

## 3. Зависимость и конфигурация

### 3.1 pom.xml — добавить в секцию `<dependencies>`

```xml
<!-- Prometheus registry — экспортирует метрики в Prometheus-формат -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

> Версия управляется через `spring-boot-dependencies` BOM — указывать `<version>` не нужно.

### 3.2 application.yml — изменить блок `management`

```yaml
management:
  endpoints:
    web:
      base-path: /actuator
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: when-authorized
    prometheus:
      enabled: true
  metrics:
    tags:
      application: ${spring.application.name}   # crm-service
      environment: ${spring.profiles.active}    # dev / prod
    distribution:
      percentiles-histogram:
        http.server.requests: true              # включить гистограммы для расчёта p95, p99
      percentiles:
        http.server.requests: 0.5, 0.95, 0.99  # возвращать p50, p95, p99 напрямую
```

**Зачем `percentiles-histogram: true`:** без этого нельзя рассчитать квантили (p95, p99) ни в Prometheus, ни в Grafana. Включение увеличивает количество метрик, но даёт реальную картину latency.

**Зачем теги `application` и `environment`:** когда несколько сервисов или окружений пишут метрики в один Prometheus, теги позволяют различать их в Grafana через фильтры.

### 3.3 SecurityConfig — добавить `/actuator/prometheus` в публичные эндпоинты

В `SecurityConfig.java` найти список `PUBLIC_ENDPOINTS` и добавить путь:

```java
private static final String[] PUBLIC_ENDPOINTS = {
    "/api/v1/auth/**",
    "/api/v1/test/**",
    "/swagger-ui/**",
    "/api-docs/**",
    "/actuator/health",
    "/actuator/prometheus",   // ← добавить
};
```

> **Почему без аутентификации:** Prometheus-сервер — это инфраструктурный компонент, а не пользователь. Настроить Basic Auth для него технически можно, но это усложняет конфигурацию без существенного прироста безопасности, если Prometheus доступен только внутри Docker-сети. В production метрики в любом случае не должны быть доступны извне — это задача сетевых правил (firewall / reverse proxy).

---

## 4. Алгоритм выполнения

1. Добавить зависимость в `pom.xml`.
2. Обновить `application.yml` — расширить блок `management` согласно конфигурации выше.
3. Добавить `/actuator/prometheus` в `PUBLIC_ENDPOINTS` в `SecurityConfig`.
4. Запустить приложение локально: `mvn spring-boot:run`.
5. Открыть в браузере или curl: `http://localhost:8082/actuator/prometheus`.
6. Убедиться, что ответ — текст с сотнями строк метрик, начинающийся с `# HELP` и `# TYPE`.

---

## 5. Что вы получите в итоге

После выполнения задачи на `/actuator/prometheus` будет доступно несколько сотен метрик. Вот самые важные из них:

| Метрика | Что показывает |
|---------|---------------|
| `http_server_requests_seconds_count` | Количество HTTP-запросов по эндпоинтам |
| `http_server_requests_seconds_sum` | Суммарное время обработки всех запросов |
| `http_server_requests_seconds_bucket` | Гистограмма — распределение времени ответа |
| `jvm_memory_used_bytes` | Использование памяти JVM по регионам (heap, non-heap) |
| `jvm_gc_pause_seconds` | Паузы сборщика мусора |
| `hikaricp_connections_active` | Активные соединения с БД |
| `hikaricp_connections_pending` | Ожидающие соединения с БД |
| `process_cpu_usage` | Загрузка CPU приложением |
| `logback_events_total` | Количество log-событий по уровням (INFO, WARN, ERROR) |

**Как читать метрики:**
- `http_server_requests_seconds_count{method="POST",uri="/api/v1/leads",status="201"}` — счётчик успешных создаций лидов
- `http_server_requests_seconds_count{status="500"}` — счётчик серверных ошибок
- `jvm_memory_used_bytes{area="heap"}` — потребление heap в байтах

---

## 6. Проверка результата

```bash
# Запустить приложение
mvn spring-boot:run

# Проверить доступность метрик
curl http://localhost:8082/actuator/prometheus | head -50

# Найти конкретную метрику — HTTP-запросы
curl http://localhost:8082/actuator/prometheus | grep "http_server_requests_seconds_count"

# Найти метрики памяти
curl http://localhost:8082/actuator/prometheus | grep "jvm_memory_used"
```

**Ожидаемый вывод** — текст вида:
```
# HELP jvm_memory_used_bytes The amount of used memory
# TYPE jvm_memory_used_bytes gauge
jvm_memory_used_bytes{area="heap",id="G1 Eden Space",...} 1.5E7
# HELP http_server_requests_seconds  
# TYPE http_server_requests_seconds histogram
http_server_requests_seconds_bucket{...}
```

---

## 7. Критерии успеха

- ✅ Зависимость `micrometer-registry-prometheus` добавлена в `pom.xml`
- ✅ `GET /actuator/prometheus` возвращает 200 и текст с метриками
- ✅ Эндпоинт доступен без аутентификации (Prometheus может обращаться без токена)
- ✅ Метрики включают теги `application="crm-service"` и `environment="dev"`
- ✅ Метрики `http_server_requests_seconds` содержат гистограммные данные
- ✅ `mvn clean install` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0060`