# Техническое задание: CRM | Backend | Вложения к лидам (Lead Attachments)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура](#3-архитектура)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Важные детали: удаление и очистка](#6-важные-детали-удаление-и-очистка)
7. [Требования к тестам](#7-требования-к-тестам)
8. [Критерии успеха](#8-критерии-успеха)

---

## 1. Цель задачи

Добавить возможность прикреплять файлы к лидам — скан паспорта, подписанный договор, договор оферты. Менеджер загружает файл через UI, файл хранится в MinIO, ссылка на него привязана к конкретному лиду.

**После выполнения:**
- `POST /leads/{id}/attachments` — прикрепить файл к лиду
- `GET /leads/{id}/attachments` — список вложений лида с presigned URL
- `DELETE /leads/{id}/attachments/{attachmentId}` — удалить вложение

**Контекст:** задача выполняется после CCCRM-0073 (StorageService и FileEntity готовы). Задача демонстрирует паттерн "файл привязан к сущности" — то же самое будет применено к студентам в CCCRM-0075.

---

## 2. Контракт API

### 2.1 POST /api/v1/leads/{id}/attachments — прикрепить файл

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/leads/{id}/attachments` |
| Content-Type | `multipart/form-data` |
| Аутентификация | Bearer JWT |
| Авторизация | `ADMIN`, `MANAGER` |

**Form fields:**
| Поле | Тип | Обязательно | Описание |
|------|-----|------------|---------|
| `file` | `MultipartFile` | Да | Файл для прикрепления |

**Response 201 Created:**
```json
{
  "id": 15,
  "originalName": "contract_signed.pdf",
  "storageKey": "leads/42/1719305431_contract_signed.pdf",
  "contentType": "application/pdf",
  "size": 204800,
  "url": "http://localhost:9000/crm-documents/leads/42/...?X-Amz-Expires=3600&...",
  "uploadedAt": "2026-06-25T10:30:00Z",
  "uploadedBy": {
    "id": 3,
    "fullName": "Анна Менеджер"
  }
}
```

**Response 404:** лид с `{id}` не найден.

**Response 400:** файл не прошёл валидацию (размер, тип — те же правила из CCCRM-0073).

### 2.2 GET /api/v1/leads/{id}/attachments — список вложений

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/leads/{id}/attachments` |
| Аутентификация | Bearer JWT |
| Авторизация | `ADMIN`, `MANAGER` |

**Response 200 OK:**
```json
[
  {
    "id": 15,
    "originalName": "contract_signed.pdf",
    "contentType": "application/pdf",
    "size": 204800,
    "url": "http://localhost:9000/crm-documents/leads/42/...?X-Amz-Expires=3600",
    "uploadedAt": "2026-06-25T10:30:00Z",
    "uploadedBy": { "id": 3, "fullName": "Анна Менеджер" }
  },
  {
    "id": 16,
    "originalName": "passport_scan.jpg",
    "contentType": "image/jpeg",
    "size": 512000,
    "url": "http://localhost:9000/crm-documents/leads/42/...?X-Amz-Expires=3600",
    "uploadedAt": "2026-06-25T11:00:00Z",
    "uploadedBy": { "id": 3, "fullName": "Анна Менеджер" }
  }
]
```

Список без пагинации (у лида редко > 10 вложений). Presigned URL в каждом элементе — TTL 1 час.

### 2.3 DELETE /api/v1/leads/{id}/attachments/{attachmentId} — удалить вложение

| Параметр | Значение |
|---------|---------|
| Метод | `DELETE` |
| URL | `/api/v1/leads/{id}/attachments/{attachmentId}` |
| Аутентификация | Bearer JWT |
| Авторизация | `ADMIN`; `MANAGER` — только если сам загружал |

**Response:** 204 No Content.  
**Response 404:** лид или вложение не найдено.  
**Response 403:** попытка удалить чужое вложение (MANAGER).

---

## 3. Архитектура

### 3.1 Схема хранения данных

```
leads
  id = 42
  name = "Иван Петров"
  ...

files
  id = 15
  original_name = "contract_signed.pdf"
  storage_key   = "leads/42/1719305431_contract_signed.pdf"
  content_type  = "application/pdf"
  size          = 204800
  folder        = "leads"
  entity_id     = 42          ← ссылка на лид через folder + entity_id
  uploaded_by_id = 3
  uploaded_at   = 2026-06-25T10:30:00Z
```

**Нет отдельной junction-таблицы `lead_attachments`** — связь реализована через поля `folder` и `entity_id` в таблице `files` (из CCCRM-0073). Это упрощает архитектуру: для получения вложений лида достаточно:

```sql
SELECT * FROM files WHERE folder = 'leads' AND entity_id = 42
```

### 3.2 Изменения в существующих компонентах

| Компонент | Что изменить |
|-----------|-------------|
| `LeadController` | Добавить 3 эндпоинта |
| `LeadService` | Добавить методы: `addAttachment`, `getAttachments`, `deleteAttachment` |
| `LeadServiceImpl` | Реализовать; использовать `FileService` и `StorageService` из CCCRM-0073 |

### 3.3 Метод добавления вложения

```
LeadService.addAttachment(leadId, file, currentUser):

1. Проверить: лид с leadId существует → если нет: ResourceNotFoundException
2. Вызвать FileService.upload(file, folder="leads", entityId=leadId, uploadedBy=currentUser)
   → FileService внутри вызовет FileValidator и MinioStorageServiceImpl
   → Вернёт FileEntity с id и storageKey
3. Вернуть FileResponse с presigned URL
```

### 3.4 Метод получения списка вложений

```
LeadService.getAttachments(leadId):

1. Проверить: лид существует
2. fileRepository.findByFolderAndEntityId("leads", leadId)
3. Для каждого FileEntity сгенерировать presigned URL (TTL 3600s)
4. Вернуть List<FileResponse>
```

### 3.5 Метод удаления вложения

```
LeadService.deleteAttachment(leadId, attachmentId, currentUser):

1. Найти FileEntity по attachmentId → если нет: ResourceNotFoundException
2. Проверить: fileEntity.folder == "leads" && fileEntity.entityId == leadId
   → если нет: ResourceNotFoundException (файл не принадлежит этому лиду)
3. Проверка авторизации:
   → если MANAGER и fileEntity.uploadedBy.id != currentUser.id: ForbiddenException
4. Удалить из MinIO: storageService.delete(fileEntity.storageKey)
5. Удалить запись из БД: fileRepository.delete(fileEntity)
   → (в одной транзакции: если delete из БД упал, файл в MinIO тоже остаётся)
```

> **Порядок операций:** сначала удалить из MinIO, потом из PostgreSQL — или наоборот? Если MinIO удалить первым и БД упадёт — файла нет, но запись в БД есть (битая ссылка). Если БД удалить первым и MinIO упадёт — файл есть, но запись нет (orphan файл). Оба варианта имеют проблему. Для учебного проекта принять: удаляем сначала из MinIO (т.к. orphan файлы в MinIO — некритично, их видно через Management UI).

---

## 4. Алгоритм выполнения

### 4.1 Добавить метод в FileRepository

```java
List<FileEntity> findByFolderAndEntityId(String folder, Long entityId);
```

Spring Data JPA автоматически реализует этот метод по имени.

### 4.2 Добавить методы в LeadService и LeadServiceImpl

```java
// LeadService.java
FileResponse addAttachment(Long leadId, MultipartFile file);
List<FileResponse> getAttachments(Long leadId);
void deleteAttachment(Long leadId, Long attachmentId);
```

### 4.3 Добавить эндпоинты в LeadController

```java
@PostMapping("/{id}/attachments")
@ResponseStatus(HttpStatus.CREATED)
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
public FileResponse addAttachment(
    @PathVariable Long id,
    @RequestPart("file") MultipartFile file
)

@GetMapping("/{id}/attachments")
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
public List<FileResponse> getAttachments(@PathVariable Long id)

@DeleteMapping("/{id}/attachments/{attachmentId}")
@ResponseStatus(HttpStatus.NO_CONTENT)
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
public void deleteAttachment(
    @PathVariable Long id,
    @PathVariable Long attachmentId
)
```

---

## 5. Примеры запросов и ответов

### 5.1 Прикрепить договор к лиду

```http
POST /api/v1/leads/42/attachments
Authorization: Bearer eyJhbGci...
Content-Type: multipart/form-data

file=@contract_signed.pdf
```

```json
HTTP 201 Created
{
  "id": 15,
  "originalName": "contract_signed.pdf",
  "storageKey": "leads/42/1719305431_contract_signed.pdf",
  "contentType": "application/pdf",
  "size": 204800,
  "url": "http://localhost:9000/crm-documents/leads/42/1719305431_contract_signed.pdf?X-Amz-...",
  "uploadedAt": "2026-06-25T10:30:00Z",
  "uploadedBy": { "id": 3, "fullName": "Анна Менеджер" }
}
```

### 5.2 Получить список вложений лида

```http
GET /api/v1/leads/42/attachments
Authorization: Bearer eyJhbGci...
```

```json
HTTP 200 OK
[
  { "id": 15, "originalName": "contract_signed.pdf", "url": "http://...", ... },
  { "id": 16, "originalName": "passport_scan.jpg", "url": "http://...", ... }
]
```

---

## 6. Важные детали: удаление и очистка

### Что происходит при удалении лида?

При `DELETE /api/v1/leads/{id}` нужно также удалить все вложения этого лида — иначе файлы останутся в MinIO (orphan files, утечка места).

Добавить в `LeadServiceImpl.delete(id)`:

```
1. Получить все вложения: fileRepository.findByFolderAndEntityId("leads", id)
2. Для каждого: storageService.delete(file.storageKey)
3. fileRepository.deleteAll(attachments)
4. leadRepository.deleteById(id)
```

Всё в одной транзакции `@Transactional`. Если что-то упало — откат.

> **Альтернатива:** использовать `@PreRemove` на `Lead` entity. Но это усложняет entity и добавляет скрытое поведение. Лучше явно в сервисе.

---

## 7. Требования к тестам

### 7.1 Unit-тест (`LeadServiceAttachmentTest`)

**Тест 1:** `addAttachment` — вызывает `FileService.upload(...)` с правильными параметрами (`folder="leads"`, `entityId=leadId`)  
**Тест 2:** `getAttachments` — возвращает только файлы данного лида (не файлы другого лида)  
**Тест 3:** `deleteAttachment` — вызывает `storageService.delete(storageKey)` и `fileRepository.delete(entity)`  
**Тест 4:** `deleteAttachment` — MANAGER пытается удалить чужое вложение → `ForbiddenException`  
**Тест 5:** `deleteAttachment` — файл с `attachmentId` принадлежит другому лиду → `ResourceNotFoundException`

### 7.2 Интеграционный тест

**Тест 1: полный цикл**
1. POST `/leads/{id}/attachments` → 201, получить `attachmentId`
2. GET `/leads/{id}/attachments` → список содержит 1 элемент с верным `originalName`
3. DELETE `/leads/{id}/attachments/{attachmentId}` → 204
4. GET `/leads/{id}/attachments` → пустой список

---

## 8. Критерии успеха

- ✅ `POST /leads/{id}/attachments` загружает файл в MinIO с ключом `leads/{leadId}/...`
- ✅ `GET /leads/{id}/attachments` возвращает список с presigned URL (TTL 1 час)
- ✅ `DELETE /leads/{id}/attachments/{id}` удаляет файл из MinIO и запись из PostgreSQL
- ✅ При удалении лида все его вложения удаляются из MinIO
- ✅ MANAGER не может удалить вложение другого менеджера (403)
- ✅ Unit-тесты: 5 сценариев, зелёные
- ✅ Интеграционный тест: зелёный
- ✅ PR открыт на ветке `feature/CCCRM-0074`