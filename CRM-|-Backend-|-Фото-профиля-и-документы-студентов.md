# Техническое задание: CRM | Backend | Фото профиля и документы студентов

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура](#3-архитектура)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Изображения vs Документы — разные подходы](#5-изображения-vs-документы--разные-подходы)
6. [Обложки курсов (бонус)](#6-обложки-курсов-бонус)
7. [Требования к тестам](#7-требования-к-тестам)
8. [Критерии успеха](#8-критерии-успеха)

---

## 1. Цель задачи

Реализовать два паттерна работы с файлами:
1. **Фото профиля (avatar)** — одно изображение на студента, заменяет предыдущее при загрузке
2. **Документы студента** — несколько файлов (дипломы, сертификаты, заявления), список с возможностью удаления

**После выполнения:**
- `PUT /students/{id}/avatar` — загрузить или заменить фото профиля
- `GET /students/{id}/avatar` — получить presigned URL фото
- `DELETE /students/{id}/avatar` — удалить фото
- `POST /students/{id}/documents` — добавить документ
- `GET /students/{id}/documents` — список документов
- `DELETE /students/{id}/documents/{docId}` — удалить документ

**Контекст:** задача выполняется после CCCRM-0074. Демонстрирует два разных паттерна: «один файл на сущность» и «список файлов у сущности».

---

## 2. Контракт API

### 2.1 PUT /api/v1/students/{id}/avatar — загрузить/заменить фото

| Параметр | Значение |
|---------|---------|
| Метод | `PUT` |
| URL | `/api/v1/students/{id}/avatar` |
| Content-Type | `multipart/form-data` |
| Авторизация | `ADMIN`, `MANAGER`; студент — только свой профиль |

**Form fields:** `file` (MultipartFile, обязательно)

**Валидация (строже, чем для документов):**
- Только изображения: `image/jpeg`, `image/png`, `image/webp`
- Максимум 5 MB (картинки меньше документов)

**Response 200 OK:**
```json
{
  "studentId": 101,
  "avatarUrl": "http://localhost:9000/crm-documents/students/101/avatar.jpg?X-Amz-Expires=86400",
  "uploadedAt": "2026-06-25T10:30:00Z"
}
```

**Поведение при повторной загрузке:** старое фото удаляется из MinIO автоматически.

### 2.2 GET /api/v1/students/{id}/avatar — получить фото

**Response 200 OK:**
```json
{
  "studentId": 101,
  "avatarUrl": "http://...",
  "uploadedAt": "2026-06-25T10:30:00Z"
}
```

**Response 404:** студент не найден или фото не загружено.

### 2.3 DELETE /api/v1/students/{id}/avatar — удалить фото

**Response:** 204 No Content.  
**Response 404:** фото не загружено.

### 2.4 POST /api/v1/students/{id}/documents — добавить документ

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/students/{id}/documents` |
| Content-Type | `multipart/form-data` |
| Авторизация | `ADMIN`, `MANAGER` |

**Form fields:** `file` (MultipartFile), `description` (String, опционально — название документа)

**Response 201 Created:** аналогично `FileResponse` из CCCRM-0073.

### 2.5 GET /api/v1/students/{id}/documents — список документов

**Response 200 OK:** массив FileResponse с presigned URL (TTL 1 час).

### 2.6 DELETE /api/v1/students/{id}/documents/{docId} — удалить документ

**Response:** 204 No Content.

---

## 3. Архитектура

### 3.1 Миграция V15 — поле avatar в students

```sql
ALTER TABLE students
    ADD COLUMN IF NOT EXISTS avatar_key VARCHAR(500);
```

**Почему avatar_key прямо в students, а не в files:** аватар — это атрибут студента, всегда один. Хранить его ключ в самой таблице students проще и быстрее, чем каждый раз делать JOIN с files.

### 3.2 Хранение в MinIO

**Аватары:**
```
students/101/avatar.jpg              ← всегда одно имя, перезаписывается
students/102/avatar.png
```

Почему фиксированное имя без timestamp для аватара: при замене нужно удалить старый файл. Если имя всегда `avatar.{ext}` — просто перезаписываем (MinIO допускает PUT с тем же ключом). Но при смене расширения (jpg → png) старый файл останется! Лучше всегда хранить `avatar_key` в БД и удалять по нему перед загрузкой нового.

**Документы:**
```
students/101/documents/1719305431_diploma.pdf
students/101/documents/1719309012_certificate.jpg
```

Те же правила что для вложений лидов — timestamp + sanitized name.

### 3.3 Изменения в StudentServiceImpl

| Метод | Логика |
|-------|-------|
| `uploadAvatar(id, file)` | Если `student.avatarKey != null` → `storageService.delete(avatarKey)` и удалить старый FileEntity; загрузить новый; обновить `student.avatarKey`; сохранить student |
| `getAvatar(id)` | Если `student.avatarKey == null` → 404; иначе `storageService.generatePresignedUrl(avatarKey, 86400)` |
| `deleteAvatar(id)` | Удалить из MinIO + обнулить `student.avatarKey` |
| `addDocument(id, file)` | Аналогично `LeadService.addAttachment` из CCCRM-0074, folder=`"students"`, entityId=studentId |
| `getDocuments(id)` | `fileRepository.findByFolderAndEntityId("students", id)` |
| `deleteDocument(id, docId)` | Аналогично `LeadService.deleteAttachment` |

### 3.4 Avatar TTL vs Document TTL

| Тип файла | Presigned URL TTL | Причина |
|---------|-------------------|---------|
| Аватар | 86400 сек (24ч) | Отображается на каждой странице; долгий TTL = меньше запросов к API |
| Документы | 3600 сек (1ч) | Чувствительные документы; короткий TTL = дополнительная безопасность |

---

## 4. Алгоритм выполнения

### 4.1 Добавить миграцию V15

```sql
ALTER TABLE students ADD COLUMN IF NOT EXISTS avatar_key VARCHAR(500);
```

### 4.2 Обновить Student entity

```java
@Column(name = "avatar_key")
private String avatarKey;
```

### 4.3 Создать AvatarResponse DTO

```java
@Data
public class AvatarResponse {
    private Long   studentId;
    private String avatarUrl;
    private Instant uploadedAt;
}
```

### 4.4 Реализовать StudentServiceImpl методы

**uploadAvatar:**
```
1. Найти студента или ResourceNotFoundException
2. Валидировать: только image/jpeg, image/png, image/webp; макс. 5 MB
3. Если student.avatarKey != null:
   3a. storageService.delete(student.avatarKey)
   3b. Найти и удалить FileEntity из БД (fileRepository.findByStorageKey(avatarKey))
4. Определить storageKey: "students/{id}/avatar_{timestamp}.{ext}"
5. Загрузить в MinIO: storageService.upload(...)
6. Сохранить FileEntity в files (folder="students", entityId=id)
7. Обновить student.avatarKey = storageKey; studentRepository.save(student)
8. Сгенерировать presignedUrl (TTL 86400) → вернуть AvatarResponse
```

**getAvatar:**
```
1. Найти студента
2. Если student.avatarKey == null → throw ResourceNotFoundException("Фото не загружено")
3. Сгенерировать presignedUrl (TTL 86400)
4. Найти FileEntity для uploadedAt: fileRepository.findByStorageKey(avatarKey)
5. Вернуть AvatarResponse
```

### 4.5 Добавить StudentController эндпоинты

```java
@PutMapping("/{id}/avatar")
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
public AvatarResponse uploadAvatar(
    @PathVariable Long id,
    @RequestPart("file") MultipartFile file
)

@GetMapping("/{id}/avatar")
public AvatarResponse getAvatar(@PathVariable Long id)

@DeleteMapping("/{id}/avatar")
@ResponseStatus(HttpStatus.NO_CONTENT)
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
public void deleteAvatar(@PathVariable Long id)

@PostMapping("/{id}/documents")
@ResponseStatus(HttpStatus.CREATED)
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
public FileResponse addDocument(
    @PathVariable Long id,
    @RequestPart("file") MultipartFile file,
    @RequestParam(required = false) String description
)

@GetMapping("/{id}/documents")
public List<FileResponse> getDocuments(@PathVariable Long id)

@DeleteMapping("/{id}/documents/{docId}")
@ResponseStatus(HttpStatus.NO_CONTENT)
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
public void deleteDocument(@PathVariable Long id, @PathVariable Long docId)
```

### 4.6 Очистка при удалении студента

В `StudentServiceImpl.delete(id)` перед удалением студента:

```
1. Если student.avatarKey != null → storageService.delete(avatarKey)
2. Удалить все документы студента:
   files = fileRepository.findByFolderAndEntityId("students", id)
   files.forEach(f -> storageService.delete(f.storageKey))
   fileRepository.deleteAll(files)
3. studentRepository.deleteById(id)
```

---

## 5. Изображения vs Документы — разные подходы

### Паттерн «один файл на сущность» (аватар)

```
students
  id = 101
  avatar_key = "students/101/avatar_1719305431.jpg"  ← ключ прямо в сущности

Плюсы:
  - Быстро получить аватар: один SELECT без JOIN
  - Логика проста: есть avatar_key → есть фото, нет → нет фото

Минусы:
  - Нет истории: кто и когда загрузил предыдущий аватар?
  - Нет multiple: один студент = одно фото
```

### Паттерн «список файлов» (документы)

```
files
  id = 15, folder = "students", entity_id = 101
  id = 16, folder = "students", entity_id = 101
  ...

Плюсы:
  - Произвольное количество документов
  - Полные метаданные: кто загрузил, когда
  - Единый API через FileService

Минусы:
  - JOIN при запросе студента с документами
  - Чуть сложнее логика
```

**Выбор паттерна зависит от бизнес-требований:**
- Один файл, один тип → поле в таблице сущности
- Произвольное количество разных файлов → список через files

---

## 6. Обложки курсов (бонус)

Если задача выполнена и остаётся время — добавить аналогичный паттерн для курсов:

**Миграция:**
```sql
ALTER TABLE courses ADD COLUMN IF NOT EXISTS cover_key VARCHAR(500);
```

**API:**
```
PUT /api/v1/courses/{id}/cover    — загрузить/заменить обложку курса
GET /api/v1/courses/{id}/cover    — получить presigned URL обложки
DELETE /api/v1/courses/{id}/cover — удалить обложку
```

Логика идентична `uploadAvatar`, только `folder = "courses"` и сущность — `Course`.

> Если обложка добавляется — обновить `CourseResponse`, добавить поле `coverUrl: String | null`.

---

## 7. Требования к тестам

### 7.1 Unit-тест (`StudentServiceAvatarTest`)

**Тест 1:** `uploadAvatar` — файл не изображение (PDF) → `BadRequestException`  
**Тест 2:** `uploadAvatar` — изображение > 5 MB → `BadRequestException`  
**Тест 3:** `uploadAvatar` когда аватар уже есть → старый удаляется из MinIO, новый загружается  
**Тест 4:** `getAvatar` — аватар не загружен → `ResourceNotFoundException`  
**Тест 5:** `deleteAvatar` → `storageService.delete(avatarKey)` вызван, `student.avatarKey` = null

### 7.2 Интеграционный тест

**Тест 1: полный цикл аватара**
1. PUT `/students/{id}/avatar` с JPEG → 200, получить `avatarUrl`
2. GET `/students/{id}/avatar` → 200, URL рабочий
3. PUT `/students/{id}/avatar` с другим PNG → 200 (замена прошла)
4. DELETE `/students/{id}/avatar` → 204
5. GET `/students/{id}/avatar` → 404

**Тест 2: полный цикл документов**
1. POST `/students/{id}/documents` → 201
2. GET `/students/{id}/documents` → список из 1 элемента
3. DELETE → 204
4. GET → пустой список

---

## 8. Критерии успеха

- ✅ Миграция `V15__add_avatar_to_students.sql` создана, применена
- ✅ `Student` entity обновлён: поле `avatarKey`
- ✅ `PUT /students/{id}/avatar` загружает фото, заменяет предыдущее (старое удаляется из MinIO)
- ✅ `GET /students/{id}/avatar` возвращает presigned URL с TTL 24 часа
- ✅ `POST /students/{id}/documents` — аналог lead attachments, folder=`students`
- ✅ При удалении студента аватар и все документы удаляются из MinIO
- ✅ Аватар: валидация только изображений (jpg, png, webp), максимум 5 MB
- ✅ Unit-тесты: 5 сценариев, зелёные
- ✅ Интеграционные тесты: 2 сценария (цикл аватара + цикл документов), зелёные
- ✅ PR открыт на ветке `feature/CCCRM-0075`