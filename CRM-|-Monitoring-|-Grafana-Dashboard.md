# Техническое задание: CRM | Monitoring | Grafana Dashboard

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Структура дашборда](#2-структура-дашборда)
3. [Панели — Ряд 1: Здоровье системы (обзор)](#3-панели--ряд-1-здоровье-системы-обзор)
4. [Панели — Ряд 2: API Performance](#4-панели--ряд-2-api-performance)
5. [Панели — Ряд 3: JVM и ресурсы](#5-панели--ряд-3-jvm-и-ресурсы)
6. [Панели — Ряд 4: Бизнес-метрики](#6-панели--ряд-4-бизнес-метрики)
7. [Алгоритм выполнения](#7-алгоритм-выполнения)
8. [Provisioning: сохранить дашборд как код](#8-provisioning-сохранить-дашборд-как-код)
9. [Критерии успеха](#9-критерии-успеха)

---

## 1. Цель задачи

Создать Grafana Dashboard с двумя категориями панелей:
- **Технические метрики** — что происходит с сервером: latency, error rate, память, CPU
- **Бизнес-метрики** — что происходит с бизнесом: лиды, студенты, группы

После выполнения дашборд должен быть сохранён как JSON-файл в репозитории и подключаться автоматически через Grafana provisioning (настроено в CCCRM-0062).

**Что вы освоите:**
- Язык запросов PromQL для выборки и агрегации метрик
- Типы визуализации: Time Series, Stat, Gauge, Bar Chart
- Настройку переменных (Variables) для динамической фильтрации
- Принцип Infrastructure as Code для мониторинга

**Перед началом убедись, что CCCRM-0061 и CCCRM-0062 выполнены** — метрики собираются, Grafana работает.

---

## 2. Структура дашборда

**Название:** `CRM Service — Overview`  
**UID:** `crm-overview`  
**Обновление:** auto-refresh каждые 30 секунд  
**Временной диапазон по умолчанию:** последние 1 час

**Переменная (Variable):** `environment`
- Тип: Query
- Источник: `label_values(up, environment)`
- Используется для фильтрации всех панелей: `{environment="$environment"}`

### Расположение панелей (4 ряда):

```
┌──────────────────────────────────────────────────────────────┐
│  Ряд 1: Здоровье системы (обзор)                             │
│  [Статус сервиса] [RPS] [Error Rate] [Latency p95]           │
├──────────────────────────────────────────────────────────────┤
│  Ряд 2: API Performance                                      │
│  [HTTP Requests by Endpoint (graph)] [Top Slow Endpoints]    │
│  [Response Time Distribution (heatmap-style bar chart)]      │
├──────────────────────────────────────────────────────────────┤
│  Ряд 3: JVM и ресурсы                                        │
│  [Heap Memory] [Non-Heap Memory] [GC Pause] [DB Connections] │
├──────────────────────────────────────────────────────────────┤
│  Ряд 4: Бизнес-метрики                                       │
│  [Лиды сегодня] [Конверсия %] [Активные группы] [Студенты]  │
│  [График создания лидов] [Воронка по статусам]               │
└──────────────────────────────────────────────────────────────┘
```

---

## 3. Панели — Ряд 1: Здоровье системы (обзор)

Четыре панели типа **Stat** — крупные цифры с цветовым индикатором.

### Панель 1.1 — Статус сервиса

| Параметр | Значение |
|---------|---------|
| Тип | Stat |
| Заголовок | Статус сервиса |
| PromQL | `up{job="crm-service", environment="$environment"}` |
| Value Mappings | 1 → "UP" (green), 0 → "DOWN" (red) |
| Thresholds | 1 = green, 0 = red |

### Панель 1.2 — Запросов в секунду (RPS)

| Параметр | Значение |
|---------|---------|
| Тип | Stat |
| Заголовок | Запросов/сек |
| PromQL | `sum(rate(http_server_requests_seconds_count{application="crm-service"}[1m]))` |
| Unit | requests/s |
| Sparkline | включить |

### Панель 1.3 — Error Rate

| Параметр | Значение |
|---------|---------|
| Тип | Stat |
| Заголовок | Ошибки (5xx) в % |
| PromQL | `sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) / sum(rate(http_server_requests_seconds_count[5m])) * 100` |
| Unit | percent (0-100) |
| Thresholds | 0 = green, 1 = yellow, 5 = red |

**Как читать этот запрос:** берём количество запросов с HTTP статусом 5xx за последние 5 минут, делим на все запросы и умножаем на 100. Если больше 5% — панель становится красной.

### Панель 1.4 — Latency p95

| Параметр | Значение |
|---------|---------|
| Тип | Stat |
| Заголовок | Latency p95 |
| PromQL | `histogram_quantile(0.95, sum by(le) (rate(http_server_requests_seconds_bucket[5m])))` |
| Unit | seconds |
| Thresholds | 0.2 = green, 0.5 = yellow, 1 = red |

**Что такое p95:** 95% запросов выполняются быстрее этого значения. Если p95 = 0.8s — это значит, что 19 из 20 запросов укладываются в 800мс. Именно p95/p99, а не среднее, даёт реальную картину latency под нагрузкой.

---

## 4. Панели — Ряд 2: API Performance

### Панель 2.1 — HTTP-запросы по эндпоинтам (Time Series)

| Параметр | Значение |
|---------|---------|
| Тип | Time Series |
| Заголовок | HTTP Requests по эндпоинтам |
| PromQL | `sum by(uri, method) (rate(http_server_requests_seconds_count{application="crm-service"}[1m]))` |
| Legend | `{{method}} {{uri}}` |
| Unit | requests/s |

### Панель 2.2 — Самые медленные эндпоинты (Table)

| Параметр | Значение |
|---------|---------|
| Тип | Table |
| Заголовок | Самые медленные эндпоинты (p95) |
| PromQL | `topk(10, histogram_quantile(0.95, sum by(uri, method, le) (rate(http_server_requests_seconds_bucket[5m]))))` |
| Columns | method, uri, p95 latency |
| Sort | по latency (убыв.) |

### Панель 2.3 — Ошибки по эндпоинтам (Time Series)

| Параметр | Значение |
|---------|---------|
| Тип | Time Series |
| Заголовок | HTTP Ошибки (4xx и 5xx) |
| PromQL (4xx) | `sum by(uri) (rate(http_server_requests_seconds_count{status=~"4.."}[1m]))` |
| PromQL (5xx) | `sum by(uri) (rate(http_server_requests_seconds_count{status=~"5.."}[1m]))` |

---

## 5. Панели — Ряд 3: JVM и ресурсы

### Панель 3.1 — Heap Memory (Time Series)

| Параметр | Значение |
|---------|---------|
| Тип | Time Series |
| Заголовок | JVM Heap Memory |
| PromQL (used) | `jvm_memory_used_bytes{application="crm-service", area="heap"}` |
| PromQL (max) | `jvm_memory_max_bytes{application="crm-service", area="heap"}` |
| Unit | bytes |

### Панель 3.2 — Паузы GC (Time Series)

| Параметр | Значение |
|---------|---------|
| Тип | Time Series |
| Заголовок | Паузы GC (stop-the-world) |
| PromQL | `rate(jvm_gc_pause_seconds_sum{application="crm-service"}[1m])` |
| Unit | seconds/s |

**Почему важно:** долгие GC-паузы — прямая причина latency-скачков. Если на графике latency виден периодический пик, а GC-паузы совпадают по времени — проблема в конфигурации JVM или утечке памяти.

### Панель 3.3 — Соединения с БД (Time Series)

| Параметр | Значение |
|---------|---------|
| Тип | Time Series |
| Заголовок | HikariCP — соединения с БД |
| PromQL (active) | `hikaricp_connections_active{application="crm-service"}` |
| PromQL (pending) | `hikaricp_connections_pending{application="crm-service"}` |
| PromQL (max) | `hikaricp_connections_max{application="crm-service"}` |

**Сигнал тревоги:** если `pending` > 0 — соединений не хватает, запросы ждут в очереди.

### Панель 3.4 — CPU и лог-события (Stat)

| Параметр | Значение |
|---------|---------|
| Тип | Time Series |
| Заголовок | Log Events (WARN + ERROR) |
| PromQL | `sum by(level) (rate(logback_events_total{application="crm-service", level=~"warn|error"}[5m]))` |

---

## 6. Панели — Ряд 4: Бизнес-метрики

### Панель 4.1 — Лиды сегодня (Stat)

| Параметр | Значение |
|---------|---------|
| Тип | Stat |
| Заголовок | Лиды сегодня |
| PromQL | `increase(crm_leads_created_total[24h])` |
| Unit | без единиц (count) |

### Панель 4.2 — Конверсия лидов (Gauge)

| Параметр | Значение |
|---------|---------|
| Тип | Gauge |
| Заголовок | Конверсия лидов |
| PromQL | `sum(crm_leads_converted_total) / sum(crm_leads_created_total) * 100` |
| Unit | percent (0-100) |
| Min / Max | 0 / 100 |
| Thresholds | 0 = red, 10 = yellow, 25 = green |

### Панель 4.3 — Активные группы (Stat)

| Параметр | Значение |
|---------|---------|
| Тип | Stat |
| Заголовок | Активные группы |
| PromQL | `crm_groups_active` |

### Панель 4.4 — Студентов всего (Stat)

| Параметр | Значение |
|---------|---------|
| Тип | Stat |
| Заголовок | Студентов в системе |
| PromQL | `crm_students_total` |

### Панель 4.5 — Динамика создания лидов (Time Series)

| Параметр | Значение |
|---------|---------|
| Тип | Time Series |
| Заголовок | Создание лидов по источникам |
| PromQL | `sum by(source) (rate(crm_leads_created_total[30m]) * 60 * 30)` |
| Legend | `{{source}}` |

### Панель 4.6 — Статусы лидов (Bar Chart)

| Параметр | Значение |
|---------|---------|
| Тип | Bar Chart |
| Заголовок | Переходы статусов лидов |
| PromQL | `sum by(to_status) (increase(crm_leads_status_changed_total[24h]))` |
| Legend | `{{to_status}}` |

---

## 7. Алгоритм выполнения

### 7.1 Создать дашборд в UI Grafana

1. Открыть `http://localhost:3000`, войти (admin / admin).
2. Нажать `+` → `Dashboard` → `Add visualization`.
3. Создать панели из разделов 3–6 в указанном порядке.
4. Для каждой панели: ввести PromQL-запрос, выбрать тип визуализации, настроить Unit, Thresholds, Legend.
5. Использовать `Row` для группировки панелей по рядам.
6. Добавить переменную `environment`: `Dashboard Settings → Variables → New`.

### 7.2 Экспортировать как JSON

1. `Dashboard Settings` → `JSON Model` → скопировать JSON.
2. Сохранить в файл: `monitoring/grafana/provisioning/dashboards/crm-overview.json`.

### 7.3 Подключить через provisioning

Файл уже настроен в CCCRM-0062 (`dashboards.yml`). Нужно только создать папку для файлов дашбордов и смонтировать её в docker-compose:

Добавить в volumes сервиса `grafana` в `docker-compose.yml`:
```yaml
volumes:
  - ./monitoring/grafana/provisioning:/etc/grafana/provisioning:ro
  - ./monitoring/grafana/provisioning/dashboards:/var/lib/grafana/dashboards:ro   # ← добавить
  - grafana_dev_data:/var/lib/grafana
```

### 7.4 Проверить provisioning

```bash
docker compose restart grafana
# Открыть http://localhost:3000 → Dashboards → CRM Service — Overview
```

Дашборд должен появиться автоматически без ручных действий.

---

## 8. Provisioning: сохранить дашборд как код

**Принцип:** дашборд — это такой же код, как и Java-файлы. Он должен лежать в Git, проходить ревью и разворачиваться автоматически.

**Зачем это важно в реальных проектах:**
- Новый разработчик делает `docker compose up -d` и сразу видит все дашборды — без ручных шагов
- При обновлении дашборда изменения видны в PR-дифе
- Дашборд не потеряется, если `grafana_dev_data` volume будет удалён

**Структура файлов после выполнения:**
```
monitoring/
├── prometheus/
│   └── prometheus.yml
└── grafana/
    └── provisioning/
        ├── datasources/
        │   └── prometheus.yml
        ├── dashboards/
        │   ├── dashboards.yml
        │   └── crm-overview.json    ← экспортированный дашборд
```

---

## 9. Критерии успеха

- ✅ Дашборд `CRM Service — Overview` доступен в Grafana после `docker compose up -d` без ручных действий
- ✅ **Ряд 1:** 4 Stat-панели показывают актуальные значения; Статус сервиса = UP (зелёный)
- ✅ **Ряд 2:** Графики HTTP-запросов обновляются после выполнения нескольких API-вызовов
- ✅ **Ряд 3:** JVM Heap memory показывает реальное потребление; HikariCP connections > 0
- ✅ **Ряд 4:** Бизнес-метрики отображаются (лиды, конверсия, группы); после создания лида через API счётчик растёт
- ✅ Переменная `environment` позволяет переключаться между dev/prod
- ✅ Дашборд сохранён как `monitoring/grafana/provisioning/dashboards/crm-overview.json` в репозитории
- ✅ PR открыт на ветке `feature/CCCRM-0063`