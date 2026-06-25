# Техническое задание: CRM | Backend | Учёт оплат студентов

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

Реализовать модуль учёта платежей студентов. Менеджер вносит информацию об оплате вручную (наличные, перевод, рассрочка) и отслеживает задолженности. Система не является платёжным шлюзом — она только хранит факт оплаты.

**Бизнес-ценность:** образовательный центр знает, кто и сколько заплатил, кто должен доплатить. Менеджер видит студентов с долгами прямо в интерфейсе.

---

## 2. Контракт API

### 2.1 Эндпоинты

| Метод | URL | Описание | Роли |
|-------|-----|---------|------|
| `POST` | `/api/v1/students/{studentId}/payments` | Добавить платёж | `ADMIN`, `MANAGER` |
| `GET` | `/api/v1/students/{studentId}/payments` | Список платежей студента | `ADMIN`, `MANAGER` |
| `GET` | `/api/v1/payments/{id}` | Платёж по ID | `ADMIN`, `MANAGER` |
| `PATCH` | `/api/v1/payments/{id}/status` | Обновить статус платежа | `ADMIN`, `MANAGER` |
| `GET` | `/api/v1/payments/overdue` | Список студентов с просроченными платежами | `ADMIN`, `MANAGER` |

### 2.2 Входные данные — `POST /students/{studentId}/payments`

**`PaymentCreateRequest`:**

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `amount` | BigDecimal | да | `@Positive` | Сумма платежа (рублей) |
| `description` | String | нет | `@Size(max=500)` | Назначение платежа |
| `dueDate` | LocalDate | нет | — | Дата, до которой нужно оплатить |
| `studyGroupId` | Long | нет | — | Группа, за которую оплата |

### 2.3 Статусы платежа — enum `PaymentStatus`

| Значение | Описание |
|---------|---------|
| `PENDING` | Ожидает оплаты |
| `PAID` | Оплачен |
| `OVERDUE` | Просрочен (`dueDate < today` и статус всё ещё `PENDING`) |
| `CANCELLED` | Отменён |

### 2.4 Выходные данные — `PaymentResponse`

| Поле | Тип | Описание |
|------|-----|---------|
| `id` | Long | ID платежа |
| `studentId` | Long | ID студента |
| `studentName` | String | Полное имя студента |
| `amount` | BigDecimal | Сумма |
| `status` | String | Статус |
| `description` | String | Описание (может быть null) |
| `dueDate` | LocalDate | Срок оплаты (может быть null) |
| `studyGroupId` | Long | ID группы (может быть null) |
| `createdAt` | LocalDateTime | Когда создан |
| `paidAt` | LocalDateTime | Когда оплачен (null, если не оплачен) |

### 2.5 Ошибочные ответы

| Ситуация | HTTP | detail |
|---------|------|--------|
| Студент не найден | 404 | `"Student с id {id} не найден"` |
| Платёж не найден | 404 | `"Payment с id {id} не найден"` |
| Группа не найдена | 404 | `"StudyGroup с id {id} не найдена"` |
| Нет авторизации | 401 | — |
| Нет прав | 403 | — |

---

## 3. Архитектура

### 3.1 Новая сущность `Payment`

```
Payment:
  id            — Long, @GeneratedValue
  student       — @ManyToOne Student (not null)
  studyGroup    — @ManyToOne StudyGroup (nullable)
  amount        — BigDecimal (not null, precision=10, scale=2)
  status        — @Enumerated PaymentStatus (not null, default PENDING)
  description   — String (nullable, max 500)
  dueDate       — LocalDate (nullable)
  paidAt        — OffsetDateTime (nullable, заполняется при смене статуса на PAID)
  createdAt     — @CreationTimestamp OffsetDateTime
  updatedAt     — @UpdateTimestamp OffsetDateTime
```

### 3.2 Новые компоненты

| Компонент | Путь |
|-----------|------|
| `Payment` | `entity/Payment.java` |
| `PaymentStatus` | `entity/enums/PaymentStatus.java` |
| `PaymentCreateRequest` | `dto/payment/PaymentCreateRequest.java` |
| `PaymentStatusUpdateRequest` | `dto/payment/PaymentStatusUpdateRequest.java` |
| `PaymentResponse` | `dto/payment/PaymentResponse.java` |
| `PaymentMapper` | `mapper/PaymentMapper.java` |
| `PaymentRepository` | `repository/PaymentRepository.java` |
| `PaymentService` | `service/PaymentService.java` |
| `PaymentServiceImpl` | `service/impl/PaymentServiceImpl.java` |
| `PaymentController` | `controller/PaymentController.java` |
| Flyway миграция | `db/migration/V12__create_payments.sql` |

### 3.3 `PaymentRepository`

```java
List<Payment> findAllByStudentId(Long studentId);
List<Payment> findAllByStatus(PaymentStatus status);
// Для отчёта просрочки: статус PENDING и dueDate < today
List<Payment> findAllByStatusAndDueDateBefore(PaymentStatus status, LocalDate date);
```

---

## 4. Алгоритм выполнения

### 4.1 Миграция V12

```sql
CREATE TYPE payment_status AS ENUM ('PENDING', 'PAID', 'OVERDUE', 'CANCELLED');

CREATE TABLE payments (
    id              BIGSERIAL PRIMARY KEY,
    student_id      BIGINT NOT NULL REFERENCES students(id) ON DELETE CASCADE,
    study_group_id  BIGINT REFERENCES study_groups(id) ON DELETE SET NULL,
    amount          NUMERIC(10, 2) NOT NULL,
    status          payment_status NOT NULL DEFAULT 'PENDING',
    description     VARCHAR(500),
    due_date        DATE,
    paid_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### 4.2 Логика `create`

Найти студента и (если задан) группу. Создать `Payment` со статусом `PENDING`. Сохранить, вернуть `PaymentResponse`.

### 4.3 Логика `updateStatus`

Найти платёж. Обновить статус. Если новый статус = `PAID` — проставить `paidAt = OffsetDateTime.now()`. Сохранить.

### 4.4 Логика `getOverdue`

Вызвать `paymentRepository.findAllByStatusAndDueDateBefore(PaymentStatus.PENDING, LocalDate.now())` — это все платежи, у которых `dueDate` уже прошёл, но статус ещё `PENDING`. Вернуть `List<PaymentResponse>`.

> Автоматическое переключение статуса в `OVERDUE` — опциональная фича (Scheduled job). В рамках этой задачи достаточно отдавать список через запрос без изменения статуса в БД.

---

## 5. Примеры запросов и ответов

### 5.1 Создать платёж

```http
POST /api/v1/students/1/payments
Authorization: Bearer {token}
Content-Type: application/json

{
  "amount": 15000.00,
  "description": "Оплата 1-го месяца обучения",
  "dueDate": "2026-07-01",
  "studyGroupId": 3
}
```

```json
{
  "id": 55,
  "studentId": 1,
  "studentName": "Иван Петров",
  "amount": 15000.00,
  "status": "PENDING",
  "description": "Оплата 1-го месяца обучения",
  "dueDate": "2026-07-01",
  "studyGroupId": 3,
  "createdAt": "2026-06-25T10:00:00",
  "paidAt": null
}
```

### 5.2 Отметить платёж как оплаченный

```http
PATCH /api/v1/payments/55/status
Content-Type: application/json

{ "status": "PAID" }
```

```json
{
  "id": 55,
  "status": "PAID",
  "paidAt": "2026-06-25T11:00:00",
  ...
}
```

### 5.3 Просроченные платежи

```http
GET /api/v1/payments/overdue
```

```json
[
  {
    "id": 42,
    "studentId": 5,
    "studentName": "Борис Иванов",
    "amount": 12000.00,
    "status": "PENDING",
    "dueDate": "2026-06-01",
    ...
  }
]
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты (`PaymentServiceImplTest`)

**Тест 1: создание платежа — статус PENDING, paidAt = null**

**Тест 2: updateStatus PAID — поле paidAt проставлено**

**Тест 3: updateStatus CANCELLED — paidAt остаётся null**

**Тест 4: getOverdue — возвращает только PENDING с прошедшим dueDate**

### 6.2 Интеграционные тесты (`PaymentControllerIntegrationTest`)

**Тест 1: создать платёж (201)**

**Тест 2: обновить статус на PAID — paidAt заполняется (200)**

**Тест 3: студент не найден (404)**

**Тест 4: получить просроченные платежи (200)**

---

## 7. Критерии успеха

- ✅ Сущность `Payment`, таблица `payments`, enum `PaymentStatus` созданы
- ✅ При статусе `PAID` поле `paidAt` заполняется автоматически
- ✅ `GET /payments/overdue` возвращает PENDING-платежи с истёкшим `dueDate`
- ✅ TEACHER и STUDENT не имеют доступа к платёжным эндпоинтам (403)
- ✅ Unit-тесты: 4 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0050`, прошёл код-ревью