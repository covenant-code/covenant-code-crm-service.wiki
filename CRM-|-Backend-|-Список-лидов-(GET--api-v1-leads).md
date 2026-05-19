# Техническое задание: CRM | Backend | Список лидов (GET /api/v1/leads)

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

Реализовать защищённый эндпоинт для получения постранично списка лидов с поддержкой динамической фильтрации. Менеджер должен иметь возможность фильтровать лидов по статусу, по назначенному менеджеру, по интересующему курсу, а также выполнять текстовый поиск по имени, фамилии, телефону и email.

**Контекст:** это второй эндпоинт модуля `leads`. Используй компоненты из задачи CCCRM-0016: `LeadRepository`, `LeadMapper`, `LeadService`, `LeadController`. Главная техническая сложность этой задачи — правильно реализовать динамическую фильтрацию при произвольной комбинации параметров.

**Перед началом убедись, что задача CCCRM-0016 выполнена** — базовые компоненты модуля `leads` должны существовать в проекте.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/leads` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Роли `ADMIN`, `MANAGER` |

### 2.2 Параметры запроса (Query Parameters)

| Параметр | Тип | Обязательное | Описание |
|---------|-----|-------------|---------|
| `status` | LeadStatus | нет | Фильтр по статусу: `NEW`, `IN_PROGRESS`, `CONTACTED`, `CONVERTED_TO_STUDENT`, `REJECTED` |
| `assignedManagerId` | Long | нет | Фильтр по ID назначенного менеджера |
| `interestedCourseId` | Long | нет | Фильтр по ID интересующего курса |
| `search` | String | нет | Текстовый поиск по `firstName`, `lastName`, `phone`, `email` (LIKE без учёта регистра) |
| `page` | Integer | нет | Номер страницы (начиная с 0), по умолчанию `0` |
| `size` | Integer | нет | Размер страницы, по умолчанию `20` |

### 2.3 Выходные данные — успех HTTP 200

**`Page<LeadResponse>`** — постраничный ответ Spring Data со стандартными полями: `content` (массив), `totalElements`, `totalPages`, `size`, `number`.

Каждый элемент `content` — объект `LeadResponse` из задачи CCCRM-0016.

### 2.4 Ошибочные ответы

| Ситуация | HTTP | Описание |
|---------|------|---------|
| Нет токена или токен недействителен | 401 | — |
| Роль не `ADMIN` и не `MANAGER` | 403 | — |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `LeadSpecifications` | `repository/LeadSpecifications.java` | Утилитный класс со статическими методами для построения JPA Specification |

### 3.2 Существующие компоненты — изменить

| Компонент | Путь | Что изменить |
|-----------|------|-------------|
| `LeadRepository` | `repository/LeadRepository.java` | Добавить расширение `JpaSpecificationExecutor<Lead>` |
| `LeadService` | `service/LeadService.java` | Добавить метод `getAll(...)` |
| `LeadServiceImpl` | `service/impl/LeadServiceImpl.java` | Реализовать метод `getAll(...)` |
| `LeadController` | `controller/LeadController.java` | Добавить метод `getAll(...)` |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `LeadMapper` | `mapper/LeadMapper.java` | Маппинг `Lead` → `LeadResponse` |
| `LeadResponse` | `dto/lead/LeadResponse.java` | DTO ответа |
| `LeadStatus` | `entity/LeadStatus.java` | Enum для параметра фильтрации |

### 3.4 Поток данных

```
GET /api/v1/leads?status=NEW&search=алексей&page=0&size=20
           │
           ▼
  LeadController.getAll(status, assignedManagerId, interestedCourseId, search, Pageable)
           │
           ▼
  LeadServiceImpl.getAll(status, managerId, courseId, search, pageable)
           │
           ├── Spec spec = Specification.where(null)
           ├── если status != null     → spec = spec.and(LeadSpecifications.byStatus(status))
           ├── если managerId != null  → spec = spec.and(LeadSpecifications.byManager(managerId))
           ├── если courseId != null   → spec = spec.and(LeadSpecifications.byCourse(courseId))
           ├── если search != null     → spec = spec.and(LeadSpecifications.bySearch(search))
           │
           ├── leadRepository.findAll(spec, pageable) → Page<Lead>
           │
           └── LeadMapper.toResponse(lead) для каждого → Page<LeadResponse>
           │
           ▼
  HTTP 200 OK  {Page<LeadResponse>}
```

---

## 4. Алгоритм выполнения

### 4.1 Проблема динамической фильтрации

Прежде чем начать кодировать, осознай главную сложность этой задачи. У нас четыре опциональных фильтра: `status`, `assignedManagerId`, `interestedCourseId`, `search`. Каждый может присутствовать или отсутствовать независимо от остальных. Это даёт 2⁴ = 16 возможных комбинаций. Решать эту задачу через отдельные методы в репозитории для каждой комбинации — неприемлемо: код превратится в нечитаемый набор из 16 методов. Нужен более элегантный подход.

### 4.2 JPA Specifications — решение для динамических запросов

Spring Data JPA предоставляет механизм `Specification<T>`. Specification — это интерфейс, описывающий один предикат (условие WHERE) запроса. Каждая отдельная спецификация представляет одно условие фильтрации. Несколько спецификаций можно объединять через методы `and()` и `or()`, составляя итоговый запрос динамически.

Создай утилитный класс `LeadSpecifications` в пакете `repository`. Он будет содержать только статические фабричные методы, каждый из которых возвращает `Specification<Lead>`. Первый метод принимает `LeadStatus` и возвращает спецификацию, проверяющую равенство поля `status`. Второй — принимает `Long managerId` и строит условие по полю `assignedManager.id`. Третий — принимает `Long courseId` для `interestedCourse.id`. Четвёртый — принимает строку `search` и строит условие с несколькими `LIKE`-проверками, объединёнными через `OR`.

Изучи, как работают методы `criteriaBuilder` и `root` внутри `Specification.toPredicate(Root<T>, CriteriaQuery<?>, CriteriaBuilder)` — это стандартный JPA Criteria API. Для `LIKE`-проверки без учёта регистра используй `criteriaBuilder.lower()` в паре с `criteriaBuilder.like()`.

### 4.3 Расширить `LeadRepository`

Чтобы репозиторий поддерживал метод `findAll(Specification<Lead>, Pageable)`, интерфейс `LeadRepository` должен дополнительно расширять `JpaSpecificationExecutor<Lead>`. Это второй интерфейс помимо `JpaRepository<Lead, Long>` — Java позволяет реализовывать несколько интерфейсов. После этого метод `findAll(spec, pageable)` станет доступен без написания какого-либо дополнительного кода.

### 4.4 Текстовый поиск по нескольким полям

Спецификация для параметра `search` должна проверять совпадение подстроки сразу в четырёх полях: `firstName`, `lastName`, `phone`, `email`. Условия объединяются через `OR` — лид попадает в результат, если совпадение найдено хотя бы в одном из полей. Поиск должен работать без учёта регистра: перед сравнением приведи и поле сущности, и строку поиска к нижнему регистру.

### 4.5 Реализовать метод `getAll` в сервисе

В методе `getAll` сервиса последовательно составь итоговую спецификацию. Начни с `Specification.where(null)` — это нейтральная спецификация, аналог `WHERE 1=1`. Затем для каждого ненулевого параметра добавляй соответствующую спецификацию через `and()`. Передай итоговую спецификацию и объект `Pageable` в `leadRepository.findAll(spec, pageable)`. Полученную `Page<Lead>` преобразуй в `Page<LeadResponse>` через `page.map(leadMapper::toResponse)`.

Пометь метод аннотацией `@Transactional(readOnly = true)` — это оптимизация для операций чтения: Hibernate не будет отслеживать изменения в загруженных сущностях, что снижает нагрузку.

---

## 5. Примеры запросов и ответов

### 5.1 Список лидов с полным набором фильтров

**Request:**
```http
GET /api/v1/leads?status=NEW&assignedManagerId=2&interestedCourseId=1&search=алексей&page=0&size=10
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 1,
      "firstName": "Алексей",
      "lastName": "Смирнов",
      "phone": "+79161234567",
      "email": "aleksey.smirnov@gmail.com",
      "source": "ВКонтакте",
      "interestedCourse": { "id": 1, "title": "Java для начинающих" },
      "status": "NEW",
      "comment": null,
      "assignedManager": { "id": 2, "firstName": "Иван", "lastName": "Петров" },
      "convertedStudentId": null,
      "createdAt": "2026-05-19T10:00:00",
      "updatedAt": "2026-05-19T10:00:00"
    }
  ],
  "totalElements": 1,
  "totalPages": 1,
  "size": 10,
  "number": 0
}
```

### 5.2 Список без фильтров — все лиды постранично

**Request:**
```http
GET /api/v1/leads?page=0&size=20
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):** аналогичная структура с `content` из всех лидов.

### 5.3 Поиск по частичному номеру телефона

**Request:**
```http
GET /api/v1/leads?search=7916
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):** возвращает всех лидов, у кого в `firstName`, `lastName`, `phone` или `email` встречается подстрока `"7916"`.

### 5.4 Нет совпадений — пустой список

**Request:**
```http
GET /api/v1/leads?status=REJECTED&search=несуществующий
Authorization: Bearer eyJhbGci...
```

**Response (200 OK):**
```json
{
  "content": [],
  "totalElements": 0,
  "totalPages": 0,
  "size": 20,
  "number": 0
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`LeadServiceImplTest`)

> Чистые unit-тесты с Mockito, без поднятия контекста Spring.

**Тест 1: без фильтров — возвращает все лиды постранично**
- `leadRepository.findAll(any(Specification.class), any(Pageable.class))` → `Page` из двух лидов
- Проверить: метод вернул `Page` с двумя элементами

**Тест 2: с фильтром `status=NEW`**
- Убедиться, что спецификация передаётся в репозиторий (не `null`)
- `leadRepository.findAll(...)` вызван ровно один раз

### 6.2 Интеграционные тесты (`LeadControllerIntegrationTest`)

**Тест 1: без фильтров — все лиды возвращаются постранично**
- Создать 3 лида в БД (разные статусы)
- Выполнить GET без фильтров
- Проверить: HTTP 200, `$.totalElements = 3`

**Тест 2: фильтр по `status=NEW` — только лиды с нужным статусом**
- Создать 2 лида со статусом `NEW` и 1 со статусом `IN_PROGRESS`
- Выполнить GET с `status=NEW`
- Проверить: HTTP 200, `$.totalElements = 2`, все элементы `$.content[*].status = "NEW"`

**Тест 3: поиск по части телефона — корректные лиды**
- Создать лида с телефоном `+79161234567`
- Выполнить GET с `search=9161`
- Проверить: HTTP 200, `$.content[0].phone = "+79161234567"`

**Тест 4: пользователь с ролью `TEACHER` → HTTP 403**
- Аутентифицироваться с токеном `TEACHER`
- Выполнить GET
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ Создан `LeadSpecifications` с методами `byStatus()`, `byManager()`, `byCourse()`, `bySearch()`
- ✅ `LeadRepository` расширяет `JpaSpecificationExecutor<Lead>`
- ✅ Все 4 фильтра работают независимо и в любых комбинациях
- ✅ Поиск по `search` работает без учёта регистра по 4 полям через `OR`
- ✅ При отсутствии совпадений — пустой `content`, HTTP 200 (не 404)
- ✅ Метод `getAll` помечен `@Transactional(readOnly = true)`
- ✅ Пагинация работает корректно: `page`, `size`, `totalElements`, `totalPages`
- ✅ Доступ только для `ADMIN` и `MANAGER`
- ✅ Unit-тесты: 2 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0017`, прошёл код-ревью

---