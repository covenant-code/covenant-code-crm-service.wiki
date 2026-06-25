# Техническое задание: CRM | Backend | File Storage Service + Upload/Download API

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура](#3-архитектура)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Presigned URLs — безопасный доступ к файлам](#5-presigned-urls--безопасный-доступ-к-файлам)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Реализовать универсальный сервис работы с файлами: загрузка в MinIO, хранение метаданных в PostgreSQL, скачивание через presigned URL. API предоставляет единую точку входа для всех файловых операций — вложения к лидам (CCCRM-0074) и фото студентов (CCCRM-0075) используют этот сервис.

**После выполнения:**
- `POST /api/v1/files` — загрузить файл (multipart/form-data), получить в ответ `storageKey` и ссылку
- `GET /api/v1/files/{id}/url` — получить временную presigned URL для скачивания
- `DELETE /api/v1/files/{id}` — удалить файл из MinIO и запись из БД

**Контекст:** задача выполняется после CCCRM-0072 (MinIO готов). Требует CCCRM-0005 (User entity).

---

## 2. Контракт API

### 2.1 POST /api/v1/files — загрузить файл

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/files` |
| Content-Type | `multipart/form-data` |
| Аутентификация | Bearer JWT |
| Авторизация | `ADMIN`, `MANAGER`, `TEACHER` |

**Form fields:**
| Поле | Тип | Обязательно | Описание |
|------|-----|------------|---------|
| `file` | `MultipartFile` | Да | Сам файл |
| `folder` | `String` | Нет | Виртуальная папка: `leads`, `students`, `courses`. По умолчанию: `general` |
| `entityId` | `Long` | Нет | ID сущности (лид, студент). Используется для построения пути в MinIO |

**Response 201 Created:**
```json
{
  "id": 1,
  "originalName": "contract_signed.pdf",
  "storageKey": "leads/42/1719305431_contract_signed.pdf",
  "contentType": "application/pdf",
  "size": 204800,
  "url": "http://localhost:9000/crm-documents/leads/42/...?X-Amz-Expires=3600&...",
  "uploadedAt": "2026-06-25T10:30:00Z"
}
```

**Ошибки:**
| Ситуация | HTTP | `detail` |
|---------|------|---------|
| Файл не передан | 400 | `"Файл обязателен"` |
| Размер > 10 MB | 400 | `"Файл слишком большой. Максимум: 10 MB"` |
| Недопустимый тип | 400 | `"Тип файла не разрешён. Допустимые: pdf, jpg, jpeg, png, docx, xlsx"` |

### 2.2 GET /api/v1/files/{id}/url — получить presigned URL

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/files/{id}/url` |
| Query | `?expires=3600` (TTL в секундах, default 3600, max 86400) |
| Аутентификация | Bearer JWT |

**Response 200 OK:**
```json
{
  "id": 1,
  "originalName": "contract_signed.pdf",
  "url": "http://localhost:9000/crm-documents/leads/42/...?X-Amz-Signature=...&X-Amz-Expires=3600",
  "expiresAt": "2026-06-25T11:30:00Z"
}
```

### 2.3 DELETE /api/v1/files/{id} — удалить файл

| Параметр | Значение |
|---------|---------|
| Метод | `DELETE` |
| URL | `/api/v1/files/{id}` |
| Авторизация | `ADMIN`; `MANAGER` может удалять только свои файлы |

**Response:** 204 No Content.  
**Response 404:** файл с `id` не найден.

---

## 3. Архитектура

### 3.1 Схема взаимодействия

```
Client
  │  multipart POST /api/v1/files
  ▼
FileController
  │
  ├── FileValidator.validate(file)       — размер, тип
  │
  ├── StorageService.upload(file, path)  — загрузить в MinIO
  │     → MinIO: PUT объект
  │     ← storageKey
  │
  ├── FileService.saveMetadata(...)      — сохранить в PostgreSQL
  │     → INSERT INTO files (...)
  │     ← FileEntity (id, storageKey, ...)
  │
  └── FileMapper.toResponse(entity, presignedUrl)
        ← FileResponse (201)
```

### 3.2 Миграция V14 — таблица `files`

```sql
CREATE TABLE files (
    id              BIGSERIAL PRIMARY KEY,
    original_name   VARCHAR(255)    NOT NULL,
    storage_key     VARCHAR(500)    NOT NULL UNIQUE,
    content_type    VARCHAR(100)    NOT NULL,
    size            BIGINT          NOT NULL,
    folder          VARCHAR(50)     NOT NULL DEFAULT 'general',
    entity_id       BIGINT,
    uploaded_by_id  BIGINT          REFERENCES users(id) ON DELETE SET NULL,
    uploaded_at     TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_files_folder_entity ON files (folder, entity_id);
```

**Пояснения:**
- `storage_key` — уникальный путь объекта в MinIO: `leads/42/1719305431_contract.pdf`
- `folder` — виртуальная категория: `leads`, `students`, `courses`, `general`
- `entity_id` — ID сущности (nullable, для CCCRM-0074/0075)
- `uploaded_by_id` — кто загрузил (SET NULL при удалении пользователя, не каскадный DELETE)

### 3.3 Новые компоненты

| Компонент | Путь | Описание |
|-----------|------|---------|
| `FileEntity` | `entity/FileEntity.java` | JPA entity для таблицы `files` |
| `FileRepository` | `repository/FileRepository.java` | JPA repository |
| `StorageService` | `service/StorageService.java` | Интерфейс: upload, download, delete, presignedUrl |
| `MinioStorageServiceImpl` | `service/impl/MinioStorageServiceImpl.java` | Реализация через MinIO SDK |
| `FileService` | `service/FileService.java` | Бизнес-логика: валидация, сохранение метаданных |
| `FileServiceImpl` | `service/impl/FileServiceImpl.java` | Реализация |
| `FileController` | `controller/FileController.java` | REST endpoints |
| `FileValidator` | `service/FileValidator.java` | Проверка размера и MIME-типа |
| `FileResponse` | `dto/file/FileResponse.java` | DTO ответа |
| `PresignedUrlResponse` | `dto/file/PresignedUrlResponse.java` | DTO для URL |
| `FileMapper` | `mapper/FileMapper.java` | MapStruct: FileEntity → FileResponse |

### 3.4 StorageService интерфейс

```java
public interface StorageService {

    // Загрузить файл. Возвращает storageKey (путь объекта в MinIO)
    String upload(InputStream content, String storageKey, String contentType, long size);

    // Сгенерировать временную presigned URL для скачивания
    String generatePresignedUrl(String storageKey, int expirySeconds);

    // Удалить объект из MinIO
    void delete(String storageKey);
}
```

### 3.5 Построение storageKey

```java
// Формат: {folder}/{entityId}/{timestamp}_{sanitizedName}
// Пример: leads/42/1719305431_contract_signed.pdf

private String buildStorageKey(String folder, Long entityId, String originalName) {
    String sanitized = originalName
        .replaceAll("[^a-zA-Z0-9._-]", "_")  // безопасное имя файла
        .toLowerCase();
    String timestamp = String.valueOf(Instant.now().getEpochSecond());
    String prefix = entityId != null
        ? folder + "/" + entityId
        : folder;
    return prefix + "/" + timestamp + "_" + sanitized;
}
```

**Зачем timestamp в ключе:** предотвращает коллизии при повторной загрузке файла с тем же именем. MinIO перезапишет объект с одинаковым ключом — timestamp гарантирует уникальность.

### 3.6 FileValidator

```java
@Component
public class FileValidator {

    private static final long MAX_SIZE_BYTES = 10 * 1024 * 1024; // 10 MB

    private static final Set<String> ALLOWED_TYPES = Set.of(
        "application/pdf",
        "image/jpeg",
        "image/png",
        "application/vnd.openxmlformats-officedocument.wordprocessingml.document", // docx
        "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"        // xlsx
    );

    public void validate(MultipartFile file) {
        if (file.isEmpty()) {
            throw new BadRequestException("Файл обязателен");
        }
        if (file.getSize() > MAX_SIZE_BYTES) {
            throw new BadRequestException("Файл слишком большой. Максимум: 10 MB");
        }
        if (!ALLOWED_TYPES.contains(file.getContentType())) {
            throw new BadRequestException(
                "Тип файла не разрешён. Допустимые: pdf, jpg, jpeg, png, docx, xlsx");
        }
    }
}
```

---

## 4. Алгоритм выполнения

### 4.1 Создать миграцию V14

Файл: `V14__create_files.sql` — SQL из раздела 3.2.

### 4.2 Создать FileEntity

```java
@Entity
@Table(name = "files")
@Data
public class FileEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "original_name", nullable = false)
    private String originalName;

    @Column(name = "storage_key", nullable = false, unique = true)
    private String storageKey;

    @Column(name = "content_type", nullable = false)
    private String contentType;

    @Column(nullable = false)
    private Long size;

    @Column(nullable = false)
    private String folder;

    @Column(name = "entity_id")
    private Long entityId;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "uploaded_by_id")
    private User uploadedBy;

    @Column(name = "uploaded_at", nullable = false)
    private Instant uploadedAt;

    @PrePersist
    protected void onCreate() {
        uploadedAt = Instant.now();
    }
}
```

### 4.3 MinioStorageServiceImpl

```
upload(content, storageKey, contentType, size):
    minioClient.putObject(
        PutObjectArgs.builder()
            .bucket(props.getBucketName())
            .object(storageKey)
            .stream(content, size, -1)
            .contentType(contentType)
            .build()
    )
    return storageKey

generatePresignedUrl(storageKey, expirySeconds):
    return minioClient.getPresignedObjectUrl(
        GetPresignedObjectUrlArgs.builder()
            .method(Method.GET)
            .bucket(props.getBucketName())
            .object(storageKey)
            .expiry(expirySeconds, TimeUnit.SECONDS)
            .build()
    )

delete(storageKey):
    minioClient.removeObject(
        RemoveObjectArgs.builder()
            .bucket(props.getBucketName())
            .object(storageKey)
            .build()
    )
```

### 4.4 FileServiceImpl.upload(...)

```
1. Валидировать файл: fileValidator.validate(multipartFile)
2. Построить storageKey: buildStorageKey(folder, entityId, originalName)
3. Загрузить в MinIO: storageService.upload(inputStream, storageKey, contentType, size)
4. Получить текущего пользователя из SecurityContext
5. Сохранить метаданные в PostgreSQL: fileRepository.save(fileEntity)
6. Сгенерировать presignedUrl: storageService.generatePresignedUrl(storageKey, 3600)
7. Вернуть FileResponse
```

### 4.5 FileController

```java
@RestController
@RequestMapping("/api/v1/files")
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER', 'TEACHER')")
public class FileController {

    @PostMapping(consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    @ResponseStatus(HttpStatus.CREATED)
    public FileResponse upload(
        @RequestPart("file") MultipartFile file,
        @RequestParam(defaultValue = "general") String folder,
        @RequestParam(required = false) Long entityId
    ) { ... }

    @GetMapping("/{id}/url")
    public PresignedUrlResponse getPresignedUrl(
        @PathVariable Long id,
        @RequestParam(defaultValue = "3600") int expires
    ) { ... }

    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) { ... }
}
```

### 4.6 application.yml — добавить лимит размера загрузки

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 10MB
      max-request-size: 12MB   # немного больше, чтобы учесть overhead формы
```

---

## 5. Presigned URLs — безопасный доступ к файлам

### Как работает presigned URL

```
1. Клиент: GET /api/v1/files/1/url
   → FileController: найти storageKey = "leads/42/contract.pdf"
   → MinioStorageServiceImpl.generatePresignedUrl(storageKey, 3600)
   → MinIO создаёт URL с криптографической подписью:
     http://localhost:9000/crm-documents/leads/42/contract.pdf
       ?X-Amz-Algorithm=AWS4-HMAC-SHA256
       &X-Amz-Credential=...
       &X-Amz-Expires=3600
       &X-Amz-Signature=abc123...
   → Клиент получает этот URL в ответе

2. Клиент: GET http://localhost:9000/crm-documents/leads/42/contract.pdf?...
   → Прямой запрос к MinIO (без Spring Boot!)
   → MinIO проверяет подпись: всё верно, TTL не истёк
   → MinIO отдаёт файл напрямую клиенту
```

**Почему это хорошо:**
- Файл скачивается напрямую из MinIO — Spring Boot не является посредником, не потребляет память
- TTL ограничен: через час ссылка недействительна (безопасность)
- Bucket может быть приватным — без подписи файлы недоступны

**Почему не хранить URL в БД:** presigned URL содержит timestamp подписи и истекает. Хранить в БД бессмысленно — нужно генерировать при каждом запросе.

---

## 6. Требования к тестам

### 6.1 Unit-тест (`MinioStorageServiceImplTest`)

**Тест 1:** `upload(...)` вызывает `MinioClient.putObject(...)` с правильными параметрами  
- Мок `MinioClient`
- Вызвать `upload(stream, "leads/1/test.pdf", "application/pdf", 1024L)`
- Verify: `putObject` вызван с bucket = `crm-documents`, object = `leads/1/test.pdf`

**Тест 2:** `delete(storageKey)` вызывает `MinioClient.removeObject(...)`

### 6.2 Unit-тест (`FileValidatorTest`)

**Тест 3:** файл 10.1 MB → `BadRequestException`  
**Тест 4:** файл с типом `text/html` → `BadRequestException`  
**Тест 5:** пустой файл → `BadRequestException`  
**Тест 6:** корректный PDF 1 MB → без исключений

### 6.3 Интеграционный тест (Testcontainers MinIO)

Использовать `minio/minio` в Testcontainers:

**Тест 1: полный upload flow**
1. POST `/api/v1/files` с PDF файлом
2. Response 201: `id`, `storageKey`, `url` заполнены
3. GET `/api/v1/files/{id}/url` → presigned URL работает (можно скачать по URL)
4. DELETE `/api/v1/files/{id}` → 204

---

## 7. Критерии успеха

- ✅ Миграция `V14__create_files.sql` создана, применена
- ✅ `FileEntity` с JPA-аннотациями создана
- ✅ `StorageService` интерфейс + `MinioStorageServiceImpl` реализация
- ✅ `FileValidator` с проверкой размера (10 MB) и MIME-типа (6 типов)
- ✅ `POST /api/v1/files` принимает multipart, загружает в MinIO, сохраняет метаданные в PostgreSQL
- ✅ `GET /api/v1/files/{id}/url` возвращает валидную presigned URL (TTL 1 час)
- ✅ `DELETE /api/v1/files/{id}` удаляет файл из MinIO и запись из PostgreSQL
- ✅ Unit-тесты: 6 сценариев, зелёные
- ✅ Интеграционный тест с Testcontainers: зелёный
- ✅ PR открыт на ветке `feature/CCCRM-0073`