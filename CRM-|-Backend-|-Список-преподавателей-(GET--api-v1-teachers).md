# Техническое задание: CRM | Backend | Список преподавателей (GET /api/v1/teachers)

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

Реализовать эндпоинт для получения списка преподавателей с поддержкой текстового поиска. Преподаватели — это пользователи с ролью `TEACHER`, фильтрация происходит на уровне запроса к БД.

**Контекст:** второй эндпоинт модуля teachers. Использует компоненты из CCCRM-0054: `TeacherService`, `TeacherController`, `TeacherResponse`, `TeacherMapper`.

**Перед началом убедись, что CCCRM-0054 выполнена.**

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/teachers` |
| Аутентификация | Bearer JWT — обязательна |
| Авторизация | `ADMIN`, `MANAGER`, `TEACHER` |

> `TEACHER` видит этот список, но с ограничением: только преподавателей курсов, которые он сам ведёт. Ограничение реализуется в CCCRM-0059 (Teacher Access Control). В рамках этой задачи возвращать всех.

### 2.2 Query-параметры

| Параметр | Тип | Обязательное | Описание |
|---------|-----|-------------|---------|
| `search` | String | нет | Поиск по `firstName`, `lastName`, `email` (ILIKE, OR) |
| `page` | Integer | нет | Номер страницы (с 0), по умолчанию `0` |
| `size` | Integer | нет | Размер страницы, по умолчанию `20` |

### 2.3 Выходные данные — HTTP 200

**`Page<TeacherResponse>`** — стандартный постраничный ответ Spring Data: `content`, `totalElements`, `totalPages`, `size`, `number`.

Каждый элемент — `TeacherResponse` из CCCRM-0054.

### 2.4 Ошибочные ответы

| Ситуация | HTTP |
|---------|------|
| Нет токена | 401 |
| Роль `STUDENT` | 403 |

---

## 3. Архитектура

### 3.1 Новые компоненты

| Компонент | Путь | Описание |
|-----------|------|---------|
| `TeacherSpecifications` | `repository/TeacherSpecifications.java` | Статические методы JPA Specification для фильтрации |

### 3.2 Существующие компоненты — изменить

| Компонент | Что добавить |
|-----------|-------------|
| `UserRepository` | Добавить расширение `JpaSpecificationExecutor<User>`, если ещё не добавлено |
| `TeacherService` | Метод `getAll(String search, Pageable pageable)` |
| `TeacherServiceImpl` | Реализовать метод `getAll(...)` |
| `TeacherController` | GET-метод `getAll(...)` |

---

## 4. Алгоритм выполнения

### 4.1 TeacherSpecifications

Создать статический метод `hasRole(RoleName role)` — фильтр по роли: `WHERE users.role_id = (SELECT id FROM roles WHERE name = 'TEACHER')`.

Создать статический метод `searchByText(String text)` — поиск по `firstName`, `lastName`, `email` через `ILIKE` с `OR`.

### 4.2 TeacherServiceImpl.getAll(search, pageable)

1. Начать с обязательного `Specification`: `TeacherSpecifications.hasRole(RoleName.TEACHER)`.
2. Если `search` не пустой — добавить через `.and(...)` `searchByText(search)`.
3. Вызвать `userRepository.findAll(spec, pageable)`.
4. Смаппить через `TeacherMapper.toResponse(user)`, вернуть `Page<TeacherResponse>`.

### 4.3 TeacherController.getAll(...)

```java
@GetMapping
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER', 'TEACHER')")
public ResponseEntity<Page<TeacherResponse>> getAll(
    @RequestParam(required = false) String search,
    @PageableDefault(size = 20, sort = "lastName") Pageable pageable)
```

---

## 5. Примеры запросов и ответов

### 5.1 Все преподаватели

```http
GET /api/v1/teachers
Authorization: Bearer eyJhbGci...
```

**Ответ — 200 OK:**
```json
{
  "content": [
    {
      "id": 5,
      "firstName": "Алексей",
      "lastName": "Смирнов",
      "email": "a.smirnov@school.ru",
      "phone": "+79161234567",
      "enabled": true,
      "createdAt": "2026-06-25T12:00:00"
    }
  ],
  "totalElements": 1,
  "totalPages": 1,
  "size": 20,
  "number": 0
}
```

### 5.2 Поиск по имени

```http
GET /api/v1/teachers?search=смирн
```

Вернёт только преподавателей, у которых `firstName`, `lastName` или `email` содержит `смирн`.

---

## 6. Требования к тестам

### 6.1 Unit-тест (`TeacherServiceImplTest`)

**Тест 1: список без фильтра**
- Мок `userRepository.findAll(spec, pageable)` → Page с одним User
- Проверить: Specification содержит фильтр по роли TEACHER

**Тест 2: поиск по тексту**
- search = "алекс"
- Проверить: к Specification добавлен и фильтр по роли, и текстовый поиск

### 6.2 Интеграционный тест

**Тест 1: GET /teachers (200, список)**
- Создать одного TEACHER-пользователя в БД
- GET /api/v1/teachers с токеном ADMIN
- Проверить: 200, `totalElements ≥ 1`, в content есть нужный преподаватель

**Тест 2: search работает**
- Создать двух teachers с разными именами
- GET /api/v1/teachers?search=<имя первого>
- Проверить: только один в content

**Тест 3: роль STUDENT → 403**

---

## 7. Критерии успеха

- ✅ `GET /api/v1/teachers` возвращает 200 и постраничный список
- ✅ Возвращаются только пользователи с ролью TEACHER
- ✅ Поиск по `search` работает по firstName, lastName, email
- ✅ `STUDENT` получает 403
- ✅ Unit-тесты: 2 сценария, зелёные
- ✅ Интеграционные тесты: 3 сценария, зелёные
- ✅ PR открыт на ветке `feature/CCCRM-0055`
