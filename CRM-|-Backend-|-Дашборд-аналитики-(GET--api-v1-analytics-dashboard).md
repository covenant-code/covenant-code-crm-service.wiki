# Техническое задание: CRM | Backend | Дашборд аналитики (GET /api/v1/analytics/dashboard)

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

Реализовать эндпоинт дашборда, который возвращает агрегированную статистику по всем ключевым сущностям CRM. Этот эндпоинт используется на главном экране интерфейса — менеджер или администратор открывает CRM и сразу видит текущее состояние бизнеса: сколько новых лидов, сколько активных студентов, ближайшие занятия.

**Новые таблицы и сущности не создаются** — данные берутся из существующих репозиториев через агрегирующие запросы.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/analytics/dashboard` |
| Аутентификация | Bearer JWT |
| Авторизация | `ADMIN`, `MANAGER` |

### 2.2 Выходные данные — успех HTTP 200

**`DashboardResponse`:**

| Блок | Поле | Тип | Описание |
|------|------|-----|---------|
| Лиды | `totalLeads` | Long | Всего лидов |
| Лиды | `leadsByStatus` | `Map<String, Long>` | Количество по каждому статусу: `{"NEW": 5, "IN_PROGRESS": 3, ...}` |
| Лиды | `conversionRate` | Double | Процент конвертированных: `CONVERTED / total * 100`, округлить до 1 знака |
| Студенты | `totalStudents` | Long | Всего студентов |
| Курсы | `activeCourses` | Long | Курсы со статусом `ACTIVE` |
| Группы | `activeGroups` | Long | Группы со статусом `ACTIVE` |
| Группы | `draftGroups` | Long | Группы со статусом `DRAFT` |
| Занятия | `upcomingLessonsToday` | Long | Занятия на сегодняшнюю дату |
| Занятия | `upcomingLessonsThisWeek` | Long | Занятия на текущую неделю (пн–вс) |

### 2.3 Ошибочные ответы

| Ситуация | HTTP |
|---------|------|
| Нет токена | 401 |
| Роль не ADMIN/MANAGER | 403 |

---

## 3. Архитектура

### 3.1 Новые компоненты

| Компонент | Путь | Описание |
|-----------|------|---------|
| `DashboardResponse` | `dto/analytics/DashboardResponse.java` | DTO ответа дашборда |
| `AnalyticsService` | `service/AnalyticsService.java` | Интерфейс сервиса аналитики |
| `AnalyticsServiceImpl` | `service/impl/AnalyticsServiceImpl.java` | Реализация — агрегирует данные из репозиториев |
| `AnalyticsController` | `controller/AnalyticsController.java` | REST-контроллер `/api/v1/analytics` |

### 3.2 Существующие компоненты — расширить

| Компонент | Что добавить |
|-----------|-------------|
| `LeadRepository` | `countByStatus(LeadStatus status)`, `countAll()` |
| `StudentRepository` | `count()` уже есть в `JpaRepository` |
| `CourseRepository` | `countByStatus(CourseStatus status)` |
| `StudyGroupRepository` | `countByStatus(GroupStatus status)` |
| `LessonRepository` | `countByLessonDate(LocalDate date)`, `countByLessonDateBetween(LocalDate from, LocalDate to)` |

Все методы — derived query от Spring Data JPA, не требуют JPQL.

---

## 4. Алгоритм выполнения

### 4.1 Расширить репозитории

В каждом из перечисленных репозиториев добавь нужные методы счёта. Используй `countBy...` — Spring Data JPA автоматически генерирует `SELECT COUNT(*)` запрос.

### 4.2 Реализовать `AnalyticsServiceImpl.getDashboard()`

Метод аннотируй `@Transactional(readOnly = true)`.

**Шаги:**
1. Получить `totalLeads = leadRepository.count()`.
2. Пройти по всем значениям `LeadStatus` и вызвать `countByStatus` для каждого — собрать в `Map<String, Long>`.
3. Рассчитать `conversionRate`: если `totalLeads == 0` → 0.0; иначе `leadsByStatus.get("CONVERTED_TO_STUDENT") * 100.0 / totalLeads`, округлить до 1 знака через `Math.round(... * 10) / 10.0`.
4. Получить остальные счётчики из соответствующих репозиториев.
5. Для занятий: `today = LocalDate.now()`, начало недели = `today.with(DayOfWeek.MONDAY)`, конец недели = `today.with(DayOfWeek.SUNDAY)`.
6. Собрать `DashboardResponse` и вернуть.

### 4.3 Создать `AnalyticsController`

`@RequestMapping("/api/v1/analytics")`, метод `GET /dashboard`, `@PreAuthorize("hasAnyRole('ADMIN','MANAGER')")`.

---

## 5. Примеры запросов и ответов

```http
GET /api/v1/analytics/dashboard
Authorization: Bearer eyJhbGci...
```

```json
{
  "totalLeads": 47,
  "leadsByStatus": {
    "NEW": 12,
    "IN_PROGRESS": 15,
    "CONTACTED": 8,
    "CONVERTED_TO_STUDENT": 10,
    "REJECTED": 2
  },
  "conversionRate": 21.3,
  "totalStudents": 38,
  "activeCourses": 5,
  "activeGroups": 7,
  "draftGroups": 2,
  "upcomingLessonsToday": 3,
  "upcomingLessonsThisWeek": 14
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты (`AnalyticsServiceImplTest`)

**Тест 1: корректный расчёт conversionRate**
- `totalLeads = 10`, `CONVERTED_TO_STUDENT = 3`
- Проверить: `conversionRate = 30.0`

**Тест 2: totalLeads = 0 — conversionRate = 0.0 (нет деления на ноль)**
- Проверить: `conversionRate = 0.0`

**Тест 3: все счётчики присутствуют в ответе**
- Мокировать все репозитории
- Проверить: ни одно поле `DashboardResponse` не равно null

### 6.2 Интеграционный тест (`AnalyticsControllerIntegrationTest`)

**Тест 1: ADMIN получает дашборд (200)**
- Создать несколько лидов, студентов, курсов через репозитории
- GET `/api/v1/analytics/dashboard` с токеном ADMIN
- Проверить: HTTP 200, `$.totalLeads >= 1`, `$.leadsByStatus` содержит ключи

**Тест 2: TEACHER не получает дашборд (403)**
- GET с токеном TEACHER
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ Нет новых таблиц — только агрегирующие запросы к существующим
- ✅ `conversionRate` корректно считается, нет деления на ноль
- ✅ Занятия фильтруются по текущей дате и неделе
- ✅ TEACHER/STUDENT получают 403
- ✅ Unit-тесты: 3 сценария, все зелёные
- ✅ Интеграционные тесты: 2 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0049`, прошёл код-ревью