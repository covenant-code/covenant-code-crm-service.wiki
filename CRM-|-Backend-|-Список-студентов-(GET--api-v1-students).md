# Техническое задание: CRM | Backend | Список студентов (GET /api/v1/students)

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

Реализовать эндпоинт для получения постраничного списка студентов с возможностью поиска по нескольким полям одновременно. Менеджер или администратор должны иметь возможность быстро находить студентов по имени, фамилии, телефону или email, используя одну строку поиска.

**Контекст:** задача опирается на инфраструктуру, созданную в CCCRM-0024: `StudentRepository`, `StudentResponse`, `StudentMapper`, `StudentService`, `StudentController`. Ничего из этого создавать заново не нужно — только расширять существующие компоненты.

---

## 2. Контракт API

### 2.1 Эндпоинт

| Параметр | Значение |
|---------|---------|
| Метод | `GET` |
| URL | `/api/v1/students` |
| Аутентификация | Bearer JWT |
| Доступные роли | `ADMIN`, `MANAGER` |

### 2.2 Query-параметры

| Параметр | Тип | Обязательный | По умолчанию | Описание |
|---------|-----|-------------|-------------|---------|
| `search` | String | нет | — | Поиск по `firstName`, `lastName`, `phone`, `email` (без учёта регистра, частичное совпадение) |
| `page` | int | нет | `0` | Номер страницы (начиная с 0) |
| `size` | int | нет | `20` | Количество элементов на странице |

### 2.3 Выходные данные — успех HTTP 200

Возвращает объект `Page<StudentResponse>` со стандартными полями пагинации Spring: `content`, `totalElements`, `totalPages`, `number`, `size`.

### 2.4 Ошибочные ответы

| Ситуация | HTTP | Описание |
|---------|------|---------|
| Нет авторизации | 401 | — |
| Нет прав доступа | 403 | Роли `TEACHER` и `STUDENT` не имеют доступа |

---

## 3. Архитектура

### 3.1 Расширяемые компоненты (изменить)

| Компонент | Путь | Что добавить |
|-----------|------|-------------|
| `StudentRepository` | `repository/StudentRepository.java` | Расширить от `JpaSpecificationExecutor<Student>` |
| `StudentService` | `service/StudentService.java` | Новый метод `getAll(String search, Pageable)` |
| `StudentServiceImpl` | `service/impl/StudentServiceImpl.java` | Реализация метода `getAll` |
| `StudentController` | `controller/StudentController.java` | Новый метод `GET /` |

### 3.2 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `StudentSpecifications` | `repository/spec/StudentSpecifications.java` (или внутри сервиса) | Набор JPA Specification для фильтрации |

### 3.3 Существующие компоненты — использовать без изменений

| Компонент | Путь | Зачем нужен |
|-----------|------|-------------|
| `StudentResponse` | `dto/student/StudentResponse.java` | DTO элемента списка |
| `StudentMapper` | `mapper/StudentMapper.java` | Маппинг `Student` → `StudentResponse` |

### 3.4 Поток данных

```
GET /api/v1/students?search=Смир&page=0&size=20
           │
           ▼
  StudentController.getAll(search, pageable)
           │
           ▼
  StudentServiceImpl.getAll(search, pageable)
           │
           ├── если search != null && !blank:
           │       └── собрать Specification из LIKE-условий по 4 полям
           │               (firstName, lastName, phone, email)
           │
           ├── studentRepository.findAll(spec, pageable)
           │
           └── page.map(studentMapper::toResponse)
           │
           ▼
  HTTP 200 OK  Page<StudentResponse>
```

---

## 4. Алгоритм выполнения

### 4.1 Расширить `StudentRepository` интерфейсом `JpaSpecificationExecutor`

Открой существующий `StudentRepository` и добавь к нему второй родительский интерфейс — `JpaSpecificationExecutor<Student>`. Это даёт доступ к методу `findAll(Specification<T>, Pageable)`, который позволяет динамически строить SQL-запросы прямо в Java-коде без написания JPQL-строк вручную.

Разберись в концепции: `Specification<T>` — это функциональный интерфейс, который принимает корень запроса (`Root`), построитель (`CriteriaBuilder`) и условие (`CriteriaQuery`), и возвращает `Predicate` (условие WHERE). Несколько спецификаций можно объединять через `Specification.where(...).and(...)`.

### 4.2 Реализовать поисковую спецификацию

Реализуй спецификацию для поиска по строке `search`. Логика следующая: строка `search` должна искаться во всех четырёх полях одновременно — `firstName`, `lastName`, `phone`, `email`. Совпадение должно быть частичным (LIKE `%search%`) и без учёта регистра.

Технически это реализуется через OR-объединение четырёх LIKE-предикатов. Используй `CriteriaBuilder.like(CriteriaBuilder.lower(root.get("поле")), "%значение%")` — это обеспечит регистронезависимый поиск.

Создай статический метод (или отдельный класс со статическими методами), который принимает строку поиска и возвращает готовую `Specification<Student>`. Посмотри, как аналогичный подход применяется в задаче CCCRM-0017 по лидам — там та же техника.

### 4.3 Добавить метод `getAll` в сервис

Добавь метод `getAll(String search, Pageable pageable)` в интерфейс `StudentService` и реализуй его в `StudentServiceImpl`.

В реализации: если параметр `search` передан и не является пустой строкой, применяй спецификацию поиска при запросе к репозиторию. Если `search` пуст или не передан — запрашивай все записи без фильтра. Для этого можно использовать условное построение спецификации: начни с `Specification.where(null)` и добавляй условия по необходимости.

После получения страницы сущностей преобразуй каждый элемент в `StudentResponse` с помощью маппера. Метод `Page.map(...)` позволяет сделать это без явного цикла.

### 4.4 Добавить метод `GET /` в контроллер

Добавь в `StudentController` новый метод для обработки `GET /api/v1/students`. Метод принимает необязательный параметр `search` через `@RequestParam(required = false)` и объект `Pageable` — Spring автоматически создаёт `Pageable` из query-параметров `page`, `size`, `sort`. Метод возвращает HTTP 200 с телом `Page<StudentResponse>`.

Защити метод через `@PreAuthorize` для ролей `ADMIN` и `MANAGER`.

Добавь Swagger-документацию с описанием параметра поиска и кодов ответов 200 и 403.

---

## 5. Примеры запросов и ответов

### 5.1 Список всех студентов (без поиска)

**Request:**
```http
GET /api/v1/students?page=0&size=20
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 1,
      "firstName": "Алиса",
      "lastName": "Смирнова",
      "phone": "+79161234567",
      "email": "alice@example.com",
      "birthDate": "2005-03-15",
      "userId": null,
      "createdAt": "2026-05-19T10:00:00",
      "updatedAt": "2026-05-19T10:00:00"
    },
    {
      "id": 2,
      "firstName": "Борис",
      "lastName": "Иванов",
      "phone": null,
      "email": null,
      "birthDate": null,
      "userId": 5,
      "createdAt": "2026-05-19T10:05:00",
      "updatedAt": "2026-05-19T10:05:00"
    }
  ],
  "totalElements": 2,
  "totalPages": 1,
  "number": 0,
  "size": 20
}
```

### 5.2 Поиск по частичному имени

**Request:**
```http
GET /api/v1/students?search=Смир&page=0&size=20
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 1,
      "firstName": "Алиса",
      "lastName": "Смирнова",
      ...
    }
  ],
  "totalElements": 1,
  "totalPages": 1,
  "number": 0,
  "size": 20
}
```

### 5.3 Поиск по номеру телефона

**Request:**
```http
GET /api/v1/students?search=7916&page=0&size=20
Authorization: Bearer {token}
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты сервиса (`StudentServiceImplTest`)

**Тест 1: список всех студентов без поиска**
- `studentRepository.findAll(any(Specification.class), any(Pageable.class))` → страница с двумя студентами
- Проверить: `response.getTotalElements() = 2`
- Проверить: все элементы присутствуют в `content`

**Тест 2: поиск по строке**
- Передать `search = "Смир"`
- Проверить: `studentRepository.findAll` вызывается со спецификацией (не null)
- Проверить: возвращённые студенты присутствуют в ответе

**Тест 3: пустой список**
- `studentRepository.findAll(...)` → пустая страница
- Проверить: `response.getContent()` — пустой список
- Проверить: `response.getTotalElements() = 0`

### 6.2 Интеграционные тесты (`StudentControllerIntegrationTest`)

> Дополнить существующий тестовый класс новыми методами.

**Тест 1: список всех студентов (200)**
- Создать 3 студентов в БД
- Отправить GET без параметров
- Проверить: HTTP 200
- Проверить: `$.totalElements = 3`

**Тест 2: поиск по частичному имени**
- Создать студентов с разными именами
- Отправить GET с `search=Смир`
- Проверить: в ответе только студенты с "Смир" в имени/фамилии

**Тест 3: поиск по телефону**
- Создать студента с телефоном `+79161234567`
- Отправить GET с `search=7916`
- Проверить: студент найден

**Тест 4: TEACHER не имеет доступа (403)**
- Отправить GET с токеном пользователя роли `TEACHER`
- Проверить: HTTP 403

---

## 7. Критерии успеха

- ✅ Эндпоинт возвращает постраничный список студентов
- ✅ Параметр `search` фильтрует по `firstName`, `lastName`, `phone`, `email` одновременно
- ✅ Поиск без учёта регистра и по частичному совпадению
- ✅ Без параметра `search` возвращаются все студенты
- ✅ Пагинация работает корректно (параметры `page`, `size`)
- ✅ Роли `TEACHER` и `STUDENT` получают HTTP 403
- ✅ Swagger UI отображает эндпоинт с описанием параметров
- ✅ Unit-тесты: 3 сценария, все зелёные
- ✅ Интеграционные тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0025`, прошёл код-ревью

---