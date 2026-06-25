# Техническое задание: CRM | Backend | Обновление преподавателя (PUT /api/v1/teachers/{id}, PATCH /api/v1/teachers/{id}/enabled)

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

Реализовать два эндпоинта обновления преподавателя:
- `PUT /api/v1/teachers/{id}` — полное обновление профиля (имя, фамилия, телефон)
- `PATCH /api/v1/teachers/{id}/enabled` — блокировка/разблокировка аккаунта

Email и пароль не меняются через эти эндпоинты — email уникален и является логином, смена пароля — отдельная задача вне текущего ТЗ.

**Контекст:** четвёртый эндпоинт модуля teachers. Использует компоненты из CCCRM-0054.

---

## 2. Контракт API

### 2.1 Полное обновление профиля

| Параметр | Значение |
|---------|---------|
| Метод | `PUT` |
| URL | `/api/v1/teachers/{id}` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT |
| Авторизация | `ADMIN` |

**Входные данные — `TeacherUpdateRequest`:**

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `firstName` | String | да | `@NotBlank`, max 100 | Имя |
| `lastName` | String | да | `@NotBlank`, max 100 | Фамилия |
| `phone` | String | нет | max 20 | Телефон |

**Выходные данные — HTTP 200:** `TeacherResponse` с обновлёнными данными.

### 2.2 Блокировка / разблокировка

| Параметр | Значение |
|---------|---------|
| Метод | `PATCH` |
| URL | `/api/v1/teachers/{id}/enabled` |
| Content-Type | `application/json` |
| Авторизация | `ADMIN` |

**Входные данные:** `{ "enabled": true }` — тот же `EnabledUpdateRequest`, что используется в `UserController`.

**Выходные данные — HTTP 200:** `TeacherResponse` с обновлённым `enabled`.

### 2.3 Ошибочные ответы (общие для обоих)

| Ситуация | HTTP | `type` |
|---------|------|--------|
| Преподаватель не найден | 404 | `resource-not-found` |
| Ошибки валидации | 400 | `validation-error` |
| Нет токена | 401 | — |
| Роль не `ADMIN` | 403 | — |

---

## 3. Архитектура

Новых компонентов, кроме DTO, не требуется:

| Компонент | Путь | Описание |
|-----------|------|---------|
| `TeacherUpdateRequest` | `dto/teacher/TeacherUpdateRequest.java` | Входной DTO для PUT |
| `TeacherService` | добавить методы `update(Long id, TeacherUpdateRequest)` и `setEnabled(Long id, boolean enabled)` |
| `TeacherServiceImpl` | реализовать оба метода |
| `TeacherController` | PUT `/{id}` и PATCH `/{id}/enabled` |

---

## 4. Алгоритм выполнения

### 4.1 TeacherServiceImpl.update(Long id, TeacherUpdateRequest request)

1. Найти пользователя по ID; если не найден или не TEACHER — бросить `ResourceNotFoundException`.
2. Обновить поля: `firstName`, `lastName`, `phone`.
3. Сохранить через `userRepository.saveAndFlush(user)`.
4. Вернуть `TeacherMapper.toResponse(user)`.

### 4.2 TeacherServiceImpl.setEnabled(Long id, boolean enabled)

1. Найти пользователя по ID; если не найден или не TEACHER — бросить `ResourceNotFoundException`.
2. Установить `user.setEnabled(enabled)`.
3. Сохранить и вернуть `TeacherMapper.toResponse(user)`.

### 4.3 TeacherController

```java
@PutMapping("/{id}")
@PreAuthorize("hasRole('ADMIN')")
public ResponseEntity<TeacherResponse> update(@PathVariable Long id,
                                               @Valid @RequestBody TeacherUpdateRequest request)

@PatchMapping("/{id}/enabled")
@PreAuthorize("hasRole('ADMIN')")
public ResponseEntity<TeacherResponse> setEnabled(@PathVariable Long id,
                                                   @Valid @RequestBody EnabledUpdateRequest request)
```

---

## 5. Примеры запросов и ответов

### 5.1 Обновление профиля

```http
PUT /api/v1/teachers/5
Authorization: Bearer eyJhbGci...

{
  "firstName": "Алексей",
  "lastName": "Смирнов",
  "phone": "+79169999999"
}
```

**Ответ — 200 OK:** `TeacherResponse` с обновлённым phone.

### 5.2 Блокировка преподавателя

```http
PATCH /api/v1/teachers/5/enabled
Authorization: Bearer eyJhbGci...

{ "enabled": false }
```

**Ответ — 200 OK:** `TeacherResponse` с `"enabled": false`.

---

## 6. Требования к тестам

### 6.1 Unit-тесты

**Тест 1:** успешное обновление профиля — поля изменились  
**Тест 2:** update для несуществующего ID → `ResourceNotFoundException`  
**Тест 3:** успешная блокировка — `enabled = false`  
**Тест 4:** setEnabled для несуществующего ID → `ResourceNotFoundException`

### 6.2 Интеграционные тесты

**Тест 1:** PUT /teachers/{id} — 200, данные обновились  
**Тест 2:** PATCH /teachers/{id}/enabled — 200, `enabled` изменился  
**Тест 3:** PUT с несуществующим ID → 404  
**Тест 4:** не-ADMIN → 403

---

## 7. Критерии успеха

- ✅ `PUT /teachers/{id}` обновляет firstName, lastName, phone и возвращает 200
- ✅ `PATCH /teachers/{id}/enabled` меняет статус аккаунта
- ✅ 404 для несуществующего или не-TEACHER пользователя
- ✅ Только `ADMIN` может выполнять эти операции
- ✅ Unit-тесты: 4 сценария, зелёные
- ✅ Интеграционные тесты: 4 сценария, зелёные
- ✅ PR открыт на ветке `feature/CCCRM-0057`
