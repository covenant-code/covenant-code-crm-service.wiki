# Техническое задание: CRM | Backend | Создать преподавателя (POST /api/v1/teachers)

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

Реализовать эндпоинт для создания нового преподавателя администратором. Преподаватель — это пользователь системы с ролью `TEACHER`. В отличие от общей регистрации (`POST /auth/register`), этот эндпоинт создаёт аккаунт именно преподавателя и дополнительно хранит его номер телефона.

**Контекст:** Преподаватели — это пользователи (`User`) с ролью `TEACHER`. Отдельной таблицы нет; вся информация хранится в таблице `users`. В рамках этой задачи добавляется поле `phone` в таблицу `users` (Flyway V13), а также создаётся весь слой `TeacherController → TeacherService → UserRepository`. Последующие задачи модуля (CCCRM-0055–0058) опираются на эти компоненты.

**Перед началом убедись, что CCCRM-0005 выполнена** — `User`, `Role`, `RoleName`, `UserRepository` уже существуют.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/teachers` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | Только роль `ADMIN` |

### 2.2 Входные данные — `TeacherCreateRequest`

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|-------------|-----------|---------|
| `firstName` | String | да | `@NotBlank`, max 100 | Имя |
| `lastName` | String | да | `@NotBlank`, max 100 | Фамилия |
| `email` | String | да | `@NotBlank`, `@Email`, max 255 | Email — будет логином |
| `password` | String | да | `@NotBlank`, min 8 | Начальный пароль (устанавливает администратор) |
| `phone` | String | нет | max 20 | Телефон для связи |

### 2.3 Выходные данные — успех HTTP 201

**`TeacherResponse`:**

| Поле | Тип | Описание |
|------|-----|---------|
| `id` | Long | Идентификатор |
| `firstName` | String | Имя |
| `lastName` | String | Фамилия |
| `email` | String | Email |
| `phone` | String | Телефон (или `null`) |
| `enabled` | boolean | Активен ли аккаунт |
| `createdAt` | LocalDateTime | Дата создания |

### 2.4 Ошибочные ответы

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Ошибки валидации | 400 | `validation-error` | список полей |
| Email уже занят | 409 | `conflict` | `"Пользователь с email {email} уже существует"` |
| Нет токена | 401 | — | — |
| Роль не `ADMIN` | 403 | — | — |

---

## 3. Архитектура

### 3.1 Миграция — создать (V13)

**Файл:** `src/main/resources/db/migration/V13__add_phone_to_users.sql`

> Если поле `phone` уже добавлено в таблицу `users` в рамках V3 (CCCRM-0004), создавать V13 не нужно — проверь структуру таблицы перед выполнением. Если поле уже есть, просто пропусти этот пункт.

```sql
ALTER TABLE users ADD COLUMN IF NOT EXISTS phone VARCHAR(20);
```

### 3.2 Изменения в существующих компонентах

| Компонент | Что изменить |
|-----------|-------------|
| `User` entity | Добавить поле `String phone` |

### 3.3 Новые компоненты

| Компонент | Путь | Описание |
|-----------|------|---------|
| `TeacherCreateRequest` | `dto/teacher/TeacherCreateRequest.java` | Входной DTO |
| `TeacherResponse` | `dto/teacher/TeacherResponse.java` | Выходной DTO |
| `TeacherMapper` | `mapper/TeacherMapper.java` | MapStruct: `User` ↔ `TeacherResponse` |
| `TeacherService` | `service/TeacherService.java` | Интерфейс |
| `TeacherServiceImpl` | `service/impl/TeacherServiceImpl.java` | Реализация |
| `TeacherController` | `controller/TeacherController.java` | REST контроллер, `@RequestMapping("/api/v1/teachers")` |

---

## 4. Алгоритм выполнения

### 4.1 TeacherServiceImpl.create(TeacherCreateRequest)

1. Проверить, что пользователя с таким `email` нет в `UserRepository.existsByEmail(email)`. Если есть — бросить `ConflictException`.
2. Найти роль `TEACHER` в `RoleRepository`. Если не найдена — бросить `ResourceNotFoundException`.
3. Создать объект `User`: заполнить `firstName`, `lastName`, `email`, `phone`, установить `enabled = true`, роль = TEACHER, пароль — зашифровать через `BCryptPasswordEncoder`.
4. Сохранить через `userRepository.saveAndFlush(user)` — `saveAndFlush` гарантирует, что `createdAt`/`updatedAt` заполнятся до маппинга.
5. Вернуть `TeacherMapper.toResponse(savedUser)`.

### 4.2 TeacherController.create(...)

1. Принять `@Valid @RequestBody TeacherCreateRequest`.
2. Вызвать `teacherService.create(request)`.
3. Вернуть `ResponseEntity.status(201).body(response)`.

---

## 5. Примеры запросов и ответов

### 5.1 Успешное создание

**Запрос:**
```http
POST /api/v1/teachers
Authorization: Bearer eyJhbGci...
Content-Type: application/json

{
  "firstName": "Алексей",
  "lastName": "Смирнов",
  "email": "a.smirnov@school.ru",
  "password": "secure1234",
  "phone": "+79161234567"
}
```

**Ответ — 201 Created:**
```json
{
  "id": 5,
  "firstName": "Алексей",
  "lastName": "Смирнов",
  "email": "a.smirnov@school.ru",
  "phone": "+79161234567",
  "enabled": true,
  "createdAt": "2026-06-25T12:00:00"
}
```

### 5.2 Конфликт email

**Ответ — 409 Conflict:**
```json
{
  "type": "conflict",
  "title": "Conflict",
  "status": 409,
  "detail": "Пользователь с email a.smirnov@school.ru уже существует"
}
```

---

## 6. Требования к тестам

### 6.1 Unit-тест (`TeacherServiceImplTest`)

**Тест 1: успешное создание**
- Мок `UserRepository.existsByEmail` → false
- Мок `RoleRepository.findByName(TEACHER)` → роль
- Мок `UserRepository.saveAndFlush` → сохранённый User
- Проверить: `BCryptPasswordEncoder.encode` вызван; возвращён `TeacherResponse` с правильными полями

**Тест 2: конфликт email**
- Мок `UserRepository.existsByEmail` → true
- Ожидать `ConflictException`

### 6.2 Интеграционный тест (`TeacherControllerIntegrationTest`)

**Тест 1: POST /teachers (201)**
- Отправить валидный запрос с токеном ADMIN
- Проверить: HTTP 201, в ответе `id`, `email`, `enabled = true`
- Проверить: пользователь с ролью TEACHER существует в БД

**Тест 2: дублирующийся email (409)**

**Тест 3: не-ADMIN получает 403**

**Тест 4: валидация — пустые обязательные поля (400)**

---

## 7. Критерии успеха

- ✅ Миграция V13 применена (или подтверждено, что `phone` уже есть в `users`)
- ✅ `User.phone` добавлен в entity
- ✅ `POST /api/v1/teachers` возвращает 201 с полным `TeacherResponse`
- ✅ Дублирующийся email возвращает 409
- ✅ Пароль хранится в хэшированном виде
- ✅ Доступ только для `ADMIN` (403 для остальных)
- ✅ Unit-тесты: 2 сценария, зелёные
- ✅ Интеграционные тесты: 4 сценария, зелёные
- ✅ PR открыт на ветке `feature/CCCRM-0054`
