# Техническое задание: CRM | Backend | MinIO — инфраструктура и конфигурация

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Зачем объектное хранилище](#2-зачем-объектное-хранилище)
3. [Архитектура MinIO в проекте](#3-архитектура-minio-в-проекте)
4. [Зависимости и конфигурация](#4-зависимости-и-конфигурация)
5. [Алгоритм выполнения](#5-алгоритм-выполнения)
6. [Проверка результата](#6-проверка-результата)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Подключить MinIO к проекту — S3-совместимое объектное хранилище для хранения файлов (документов, изображений, вложений). Это фундамент для задач CCCRM-0073–0075.

**Контекст:** задача выполняется параллельно с другими блоками — MinIO не зависит от Redis или RabbitMQ. PostgreSQL продолжает хранить структурированные данные (лиды, студенты, курсы); MinIO хранит только байты файлов.

---

## 2. Зачем объектное хранилище

### Проблема: хранить файлы в PostgreSQL — плохая идея

```sql
-- Так делать не стоит:
CREATE TABLE files (
    id BIGINT PRIMARY KEY,
    content BYTEA NOT NULL   -- сам файл в базе данных
);
```

| Проблема | Последствие |
|---------|------------|
| PostgreSQL не оптимизирован для бинарных данных | Медленное чтение/запись файлов |
| Файлы раздувают размер WAL-логов | Репликация и бэкапы становятся огромными |
| Бэкап базы = бэкап всех файлов | `pg_dump` занимает часы |
| Нет CDN-интеграции | Файлы нельзя отдавать через edge-кэш |
| Нет версионирования | Накладно реализовать вручную |

### Правильный подход: разделение ответственности

```
PostgreSQL: хранит метаданные файла
  → { id, original_name, size, content_type, storage_key, uploaded_at }
  → storage_key = "leads/42/contract_2026.pdf"

MinIO: хранит сами байты
  → Bucket: crm-documents
  → Object key: "leads/42/contract_2026.pdf"
  → ~100 MB PDF файл
```

API возвращает клиенту `storage_key`. Клиент запрашивает файл по ключу → backend генерирует временную presigned URL → MinIO отдаёт файл напрямую.

### Почему MinIO, а не Amazon S3

| | Amazon S3 | MinIO |
|---|---|---|
| API | S3 API | S3-совместимый API (тот же интерфейс!) |
| Где работает | AWS облако | Любой сервер, Docker, Kubernetes |
| Стоимость dev | Платно | Бесплатно |
| Self-hosted | Нет | Да |
| Переход между ними | — | Меняем только URL и credentials |

MinIO — это S3 у вас локально. Код, написанный для MinIO, работает с Amazon S3 без изменений (только меняем endpoint и credentials).

---

## 3. Архитектура MinIO в проекте

### 3.1 Структура buckets и keys

```
MinIO
└── Bucket: crm-documents           ← все файлы в одном bucket
    ├── leads/                      ← вложения к лидам
    │   ├── 42/
    │   │   ├── contract.pdf
    │   │   └── passport_scan.jpg
    │   └── 57/
    │       └── agreement.docx
    ├── students/                   ← документы и фото студентов
    │   ├── 101/
    │   │   ├── avatar.jpg
    │   │   └── certificate.pdf
    │   └── 102/
    │       └── avatar.png
    └── courses/                    ← обложки курсов
        ├── 1/
        │   └── cover.jpg
        └── 2/
            └── cover.png
```

**Key format:** `{entity}/{id}/{filename}` — позволяет легко найти все файлы сущности.

### 3.2 Порты и доступы

| Порт | Назначение |
|------|-----------|
| `9000` | S3 API (для Java SDK) |
| `9001` | Management Console (браузер) |

### 3.3 Компоненты Spring

| Компонент | Путь | Описание |
|-----------|------|---------|
| `MinioProperties` | `config/MinioProperties.java` | `@ConfigurationProperties(prefix = "minio")` |
| `MinioConfig` | `config/MinioConfig.java` | `MinioClient` бин + создание bucket |
| `StorageService` | `service/StorageService.java` | Интерфейс файловых операций |
| `MinioStorageServiceImpl` | `service/impl/MinioStorageServiceImpl.java` | Реализация через MinIO SDK |

---

## 4. Зависимости и конфигурация

### 4.1 pom.xml

```xml
<dependency>
    <groupId>io.minio</groupId>
    <artifactId>minio</artifactId>
    <version>8.5.7</version>
</dependency>
```

> `io.minio:minio` — официальный Java SDK от MinIO. Работает с MinIO и с Amazon S3 (они реализуют один и тот же API). Версия не управляется Spring BOM — указывать явно.

### 4.2 application.yml — добавить блок minio

```yaml
minio:
  endpoint: ${MINIO_ENDPOINT:http://localhost:9000}
  access-key: ${MINIO_ACCESS_KEY:minioadmin}
  secret-key: ${MINIO_SECRET_KEY:minioadmin}
  bucket-name: ${MINIO_BUCKET:crm-documents}
```

### 4.3 MinioProperties.java

```java
@Component
@ConfigurationProperties(prefix = "minio")
@Data
public class MinioProperties {
    private String endpoint;
    private String accessKey;
    private String secretKey;
    private String bucketName;
}
```

### 4.4 MinioConfig.java

**Путь:** `src/main/java/com/covenantcode/crm/config/MinioConfig.java`

```java
@Configuration
@RequiredArgsConstructor
public class MinioConfig {

    private final MinioProperties props;

    @Bean
    public MinioClient minioClient() {
        return MinioClient.builder()
            .endpoint(props.getEndpoint())
            .credentials(props.getAccessKey(), props.getSecretKey())
            .build();
    }

    // Создаёт bucket при старте если не существует
    @Bean
    public ApplicationRunner ensureBucketExists(MinioClient minioClient) {
        return args -> {
            boolean exists = minioClient.bucketExists(
                BucketExistsArgs.builder().bucket(props.getBucketName()).build());
            if (!exists) {
                minioClient.makeBucket(
                    MakeBucketArgs.builder().bucket(props.getBucketName()).build());
            }
        };
    }
}
```

**`ApplicationRunner`:** выполняется один раз при запуске приложения, после инициализации всех бинов. Используется для инициализационных задач вроде создания bucket.

### 4.5 docker-compose.yml — добавить MinIO

```yaml
  minio:
    image: minio/minio:latest
    container_name: crm-minio-dev
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    command: server /data --console-address ":9001"
    ports:
      - "9000:9000"    # S3 API
      - "9001:9001"    # Management Console
    volumes:
      - minio_dev_data:/data
    healthcheck:
      test: ["CMD", "mc", "ready", "local"]
      interval: 15s
      timeout: 10s
      retries: 5
    networks:
      - crm-dev-network
```

Добавить volume:
```yaml
volumes:
  minio_dev_data:
```

---

## 5. Алгоритм выполнения

1. Добавить зависимость `io.minio:minio:8.5.7` в `pom.xml`.
2. Создать `MinioProperties.java`.
3. Добавить блок `minio:` в `application.yml`.
4. Создать `MinioConfig.java` с `MinioClient` и `ApplicationRunner`.
5. Добавить MinIO в `docker-compose.yml`.
6. Запустить: `docker compose up -d minio`.
7. Проверить (раздел 6).

---

## 6. Проверка результата

### 6.1 Management Console

Открыть: `http://localhost:9001` (логин: `minioadmin` / `minioadmin`)

- Вкладка `Buckets` → должен появиться `crm-documents` после первого запуска приложения
- Вкладка `Object Browser` → можно загрузить файл вручную для проверки

### 6.2 Приложение

```bash
docker compose up -d minio
mvn spring-boot:run

# Убедиться что ApplicationRunner отработал без ошибок
# В логах: INFO o.s.boot.SpringApplication - Started CrmServiceApplication
# Отсутствие ошибок = bucket создан
```

### 6.3 MinIO Client (опционально)

```bash
# Установить mc (MinIO CLI) или использовать через Docker
docker exec crm-minio-dev mc alias set local http://localhost:9000 minioadmin minioadmin
docker exec crm-minio-dev mc ls local/crm-documents
# Пустой список = bucket пустой, но существует
```

---

## 7. Критерии успеха

- ✅ `io.minio:minio:8.5.7` добавлен в `pom.xml`
- ✅ `MinioConfig.java` создан: `MinioClient` бин + `ApplicationRunner` для создания bucket
- ✅ MinIO добавлен в `docker-compose.yml` с Management Console (`:9001`) и healthcheck
- ✅ `docker compose up -d` поднимает MinIO без ошибок
- ✅ Management Console доступна: bucket `crm-documents` виден после старта приложения
- ✅ `mvn clean install` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0072`