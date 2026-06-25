# Техническое задание: CRM | Backend | Экспорт данных в CSV

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура](#3-архитектура)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Реализовать экспорт данных о лидах и студентах в CSV-файл. Менеджер или администратор нажимает «Экспорт» в интерфейсе — браузер скачивает файл. Данные можно дополнительно фильтровать теми же параметрами, что и список.

**Бизнес-ценность:** отчётность в Excel/Google Sheets без прямого доступа к базе данных. Управляющий школы может проанализировать лиды за период, выгрузить список студентов для рассылки.

---

## 2. Контракт API

### 2.1 Эндпоинты

| Метод | URL | Описание | Роли |
|-------|-----|---------|------|
| `GET` | `/api/v1/export/leads` | Экспорт лидов | `ADMIN`, `MANAGER` |
| `GET` | `/api/v1/export/students` | Экспорт студентов | `ADMIN`, `MANAGER` |

### 2.2 Query-параметры

**`GET /export/leads`:**

| Параметр | Тип | Описание |
|----------|-----|---------|
| `status` | LeadStatus | Фильтр по статусу (опционально) |
| `search` | String | Фильтр по имени/email (опционально) |
| `dateFrom` | LocalDate | Создан с (опционально) |
| `dateTo` | LocalDate | Создан по (опционально) |

**`GET /export/students`:**

| Параметр | Тип | Описание |
|----------|-----|---------|
| `search` | String | Поиск по имени, телефону, email (опционально) |

### 2.3 Выходные данные

- Content-Type: `text/csv; charset=UTF-8`
- Content-Disposition: `attachment; filename="leads_2026-06-25.csv"` (имя файла включает дату)
- Кодировка: UTF-8 **с BOM** (`﻿` в начале) — чтобы Excel открывал кириллицу корректно

**Структура CSV для лидов:**
```
ID,Имя,Фамилия,Телефон,Email,Статус,Курс,Менеджер,Дата создания
1,Иван,Петров,+79161234567,ivan@example.com,NEW,Java Backend,Мария Иванова,25.06.2026
```

**Структура CSV для студентов:**
```
ID,Имя,Фамилия,Телефон,Email,Дата рождения,Дата создания
1,Алиса,Смирнова,+79161234567,alice@example.com,15.03.2005,19.05.2026
```

### 2.4 Ошибочные ответы

| Ситуация | HTTP |
|---------|------|
| Нет токена | 401 |
| Роль не ADMIN/MANAGER | 403 |

---

## 3. Архитектура

### 3.1 Зависимость

```xml
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-csv</artifactId>
    <version>1.11.0</version>
</dependency>
```

### 3.2 Новые компоненты

| Компонент | Путь | Описание |
|-----------|------|---------|
| `ExportService` | `service/ExportService.java` | Интерфейс: методы `exportLeads(...)` и `exportStudents(...)` |
| `ExportServiceImpl` | `service/impl/ExportServiceImpl.java` | Формирует CSV через Apache Commons CSV |
| `ExportController` | `controller/ExportController.java` | Пишет CSV напрямую в `HttpServletResponse.getOutputStream()` |

### 3.3 Существующие компоненты — переиспользовать

| Компонент | Зачем |
|-----------|-------|
| `LeadRepository` + `JpaSpecificationExecutor` | Фильтрация лидов по тем же `Specification`, что и в `/leads` |
| `StudentRepository` + `JpaSpecificationExecutor` | Фильтрация студентов |

Не дублируй логику фильтрации — переиспользуй `Specification` из `LeadServiceImpl` и `StudentServiceImpl` (вынеси в отдельные `*SpecificationBuilder` классы или статические методы, чтобы их могли использовать оба сервиса).

---

## 4. Алгоритм выполнения

### 4.1 Реализовать `ExportServiceImpl`

**Метод `exportLeads(LeadExportFilter filter, OutputStream out)`:**
1. Применить фильтры через `Specification` — загрузить все подходящие лиды без пагинации (`findAll(spec)`). Используй `@Transactional(readOnly = true)`.
2. Открыть `CSVPrinter` через `Apache Commons CSV` с форматом `CSVFormat.DEFAULT.withHeader(...)`.
3. Записать BOM: `out.write('﻿')` перед открытием принтера.
4. Для каждого лида записать строку через `printer.printRecord(...)`.
5. Сделать `printer.flush()`.

**Метод `exportStudents(String search, OutputStream out)`:** аналогично.

### 4.2 Реализовать `ExportController`

```java
@GetMapping("/leads")
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
public void exportLeads(
    @RequestParam(required = false) LeadStatus status,
    @RequestParam(required = false) String search,
    @RequestParam(required = false) LocalDate dateFrom,
    @RequestParam(required = false) LocalDate dateTo,
    HttpServletResponse response) throws IOException {

    String filename = "leads_" + LocalDate.now() + ".csv";
    response.setContentType("text/csv; charset=UTF-8");
    response.setHeader("Content-Disposition", "attachment; filename=\"" + filename + "\"");
    exportService.exportLeads(new LeadExportFilter(status, search, dateFrom, dateTo),
                              response.getOutputStream());
}
```

Не возвращай `ResponseEntity` — пиши напрямую в `OutputStream`. Это позволяет стримить данные без буферизации в памяти.

### 4.3 Формат дат

Даты в CSV в формате `dd.MM.yyyy` (привычен для российских пользователей и открывается корректно в русскоязычном Excel).

---

## 5. Примеры запросов и ответов

### 5.1 Экспорт всех лидов

```http
GET /api/v1/export/leads
Authorization: Bearer eyJhbGci...
```

**Ответ — файл `leads_2026-06-25.csv`:**
```csv
ID,Имя,Фамилия,Телефон,Email,Статус,Курс,Менеджер,Дата создания
1,Иван,Петров,+79161234567,ivan@example.com,NEW,Java Backend,Мария Иванова,25.06.2026
2,Алина,Смирнова,+79169876543,alina@example.com,CONVERTED_TO_STUDENT,English Speaking,,19.05.2026
```

### 5.2 Экспорт лидов с фильтром по статусу

```http
GET /api/v1/export/leads?status=NEW&dateFrom=2026-06-01
```

Возвращает только новые лиды, созданные с 1 июня 2026.

### 5.3 Экспорт студентов

```http
GET /api/v1/export/students
```

**Файл `students_2026-06-25.csv`:**
```csv
ID,Имя,Фамилия,Телефон,Email,Дата рождения,Дата создания
1,Алиса,Смирнова,+79161234567,alice@example.com,15.03.2005,19.05.2026
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты (`ExportServiceImplTest`)

**Тест 1: экспорт лидов — CSV содержит заголовок и строку данных**
- Мок `LeadRepository.findAll(spec)` → список из одного лида
- Записать в `ByteArrayOutputStream`
- Проверить: результат начинается с BOM + "ID,Имя,..."
- Проверить: содержит данные лида

**Тест 2: экспорт пустого списка — только заголовок**
- Мок возвращает пустой список
- Проверить: CSV содержит только заголовок, без строк данных

### 6.2 Интеграционные тесты (`ExportControllerIntegrationTest`)

**Тест 1: экспорт лидов (200, Content-Type csv)**
- Создать лид через репозиторий
- GET `/api/v1/export/leads` с токеном ADMIN
- Проверить: HTTP 200
- Проверить: `Content-Type` содержит `text/csv`
- Проверить: тело ответа содержит строку с данными лида

**Тест 2: экспорт студентов с search-фильтром**
- Создать двух студентов
- GET `/api/v1/export/students?search=иван`
- Проверить: HTTP 200, в CSV только один студент

**Тест 3: доступ без токена (401)**

---

## 7. Критерии успеха

- ✅ CSV начинается с UTF-8 BOM — Excel открывает кириллицу без настроек
- ✅ Фильтры (`status`, `search`, `dateFrom`, `dateTo`) применяются к экспорту
- ✅ Имя файла содержит текущую дату
- ✅ TEACHER и STUDENT получают 403
- ✅ Логика фильтрации переиспользуется из существующих сервисов (нет дублирования)
- ✅ Unit-тесты: 2 сценария, все зелёные
- ✅ Интеграционные тесты: 3 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0051`, прошёл код-ревью
