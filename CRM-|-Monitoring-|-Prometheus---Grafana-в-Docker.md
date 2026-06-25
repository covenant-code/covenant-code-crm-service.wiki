# Техническое задание: CRM | Monitoring | Prometheus + Grafana в Docker

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Архитектура мониторинга](#2-архитектура-мониторинга)
3. [Что нужно создать](#3-что-нужно-создать)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Проверка результата](#5-проверка-результата)
6. [Критерии успеха](#6-критерии-успеха)

---

## 1. Цель задачи

Добавить Prometheus и Grafana в `docker-compose.yml` для локальной разработки. После выполнения:

- `docker compose up -d` поднимает весь стек: PostgreSQL + CRM-сервис + Prometheus + Grafana
- Prometheus автоматически собирает метрики с CRM-сервиса каждые 15 секунд
- Grafana подключена к Prometheus и готова к построению дашбордов

**Почему это важно:** в реальных проектах monitoring stack разворачивается параллельно с сервисом. Умение поднять полный стек через один команду — базовый DevOps-навык.

**Перед началом убедись, что CCCRM-0060 выполнена** — `/actuator/prometheus` отдаёт метрики.

---

## 2. Архитектура мониторинга

```
┌─────────────────────────────────────────────────────┐
│                   Docker Network                    │
│                                                     │
│  ┌──────────────┐    scrape     ┌───────────────┐   │
│  │  CRM Service │◄──────────── │  Prometheus   │   │
│  │  :8082       │  /actuator/  │  :9090        │   │
│  │              │  prometheus  │               │   │
│  └──────────────┘              └───────┬───────┘   │
│                                        │ datasource  │
│  ┌──────────────┐                ┌─────▼───────┐   │
│  │  PostgreSQL  │                │   Grafana   │   │
│  │  :5433       │                │   :3000     │   │
│  └──────────────┘                └─────────────┘   │
└─────────────────────────────────────────────────────┘
           ▲ localhost                    ▲ localhost
       (backend dev)                (dashboard UI)
```

**Как это работает:**
1. Prometheus каждые 15 секунд делает GET `/actuator/prometheus` к CRM-сервису
2. Prometheus хранит полученные метрики в своей time-series базе данных (встроенная)
3. Grafana подключается к Prometheus как к datasource и строит графики через PromQL-запросы
4. Разработчик открывает Grafana в браузере и видит дашборды в реальном времени

---

## 3. Что нужно создать

### 3.1 Структура новых файлов

```
monitoring/
├── prometheus/
│   └── prometheus.yml          — конфигурация Prometheus
└── grafana/
    └── provisioning/
        ├── datasources/
        │   └── prometheus.yml  — автоматическая настройка datasource
        └── dashboards/
            └── dashboards.yml  — указывает путь к папке с JSON-дашбордами
```

### 3.2 Файл `monitoring/prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 15s       # как часто собирать метрики
  evaluation_interval: 15s   # как часто вычислять правила алертов

scrape_configs:
  - job_name: 'crm-service'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['crm-service:8082']   # имя сервиса = имя в docker-compose
    # Добавляем метку job для фильтрации в Grafana
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
```

**Зачем `scrape_interval: 15s`:** это баланс между точностью данных и нагрузкой. 1s — слишком часто (много трафика), 60s — слишком редко (пропустим кратковременные скачки нагрузки).

### 3.3 Файл `monitoring/grafana/provisioning/datasources/prometheus.yml`

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090   # внутри Docker-сети
    isDefault: true
    editable: false
```

**Зачем provisioning:** без него каждый разработчик должен вручную добавлять datasource в UI Grafana после старта контейнера. С provisioning Grafana автоматически настраивается при первом запуске — это Infrastructure as Code.

### 3.4 Файл `monitoring/grafana/provisioning/dashboards/dashboards.yml`

```yaml
apiVersion: 1

providers:
  - name: 'CRM Dashboards'
    orgId: 1
    type: file
    disableDeletion: false
    updateIntervalSeconds: 30
    allowUiUpdates: true
    options:
      path: /var/lib/grafana/dashboards
```

---

## 4. Алгоритм выполнения

### 4.1 Создать структуру файлов мониторинга

```bash
mkdir -p monitoring/prometheus
mkdir -p monitoring/grafana/provisioning/datasources
mkdir -p monitoring/grafana/provisioning/dashboards
```

### 4.2 Создать все конфигурационные файлы

Создать файлы из раздела 3 с точным содержимым.

### 4.3 Обновить `docker-compose.yml`

Добавить два новых сервиса после `crm-service`:

```yaml
  prometheus:
    image: prom/prometheus:v2.51.0
    container_name: crm-prometheus-dev
    volumes:
      - ./monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_dev_data:/prometheus
    ports:
      - "9090:9090"
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=7d'   # хранить данные 7 дней
      - '--web.enable-lifecycle'              # позволяет перезагружать конфиг без рестарта
    depends_on:
      - crm-service
    networks:
      - crm-dev-network

  grafana:
    image: grafana/grafana:10.4.0
    container_name: crm-grafana-dev
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin   # пароль для локальной разработки
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_SERVER_DOMAIN: localhost
    volumes:
      - ./monitoring/grafana/provisioning:/etc/grafana/provisioning:ro
      - grafana_dev_data:/var/lib/grafana
    ports:
      - "3000:3000"
    depends_on:
      - prometheus
    networks:
      - crm-dev-network
```

Добавить volumes в секцию `volumes:`:

```yaml
volumes:
  postgres_dev_data:
  prometheus_dev_data:   # ← добавить
  grafana_dev_data:      # ← добавить
```

**Почему фиксированные версии образов** (`v2.51.0`, `10.4.0`): `latest` может привести к тому, что разные разработчики используют разные версии, и дашборды, созданные на одной версии, могут не работать на другой. Фиксированная версия — это воспроизводимость окружения.

---

## 5. Проверка результата

### 5.1 Запустить полный стек

```bash
docker compose up -d

# Посмотреть статус всех сервисов
docker compose ps
```

**Ожидаемый вывод:**
```
NAME                     STATUS
crm-postgres-dev         running
crm-service-dev          running
crm-prometheus-dev       running
crm-grafana-dev          running
```

### 5.2 Проверить Prometheus

Открыть в браузере: `http://localhost:9090`

- Перейти в `Status → Targets` — там должен быть target `crm-service` со статусом **UP**
- В строке поиска ввести `crm_leads_created_total` → кнопка Execute → убедиться, что запрос возвращает данные

### 5.3 Проверить Grafana

Открыть в браузере: `http://localhost:3000`
- Логин: `admin`, пароль: `admin`
- Перейти в `Connections → Data Sources` → должен быть Prometheus со статусом **Connected**
- Перейти в `Explore` → выбрать datasource Prometheus → ввести запрос: `up` → должно быть значение `1`

---

## 6. Критерии успеха

- ✅ `docker compose up -d` поднимает все 4 сервиса без ошибок
- ✅ Prometheus (`localhost:9090`) — target `crm-service` в статусе UP
- ✅ Grafana (`localhost:3000`) — datasource Prometheus подключён и работает
- ✅ В Grafana Explore запрос `http_server_requests_seconds_count` возвращает данные
- ✅ Данные обновляются — после нескольких API-запросов к CRM счётчики растут
- ✅ Объёмы данных (`prometheus_dev_data`, `grafana_dev_data`) персистентны — после `docker compose restart` данные сохраняются
- ✅ PR открыт на ветке `feature/CCCRM-0062`