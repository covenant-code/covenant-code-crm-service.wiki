# Техническое задание: CRM | Backend | Spring Cache (кэширование данных)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Что и зачем кэшировать](#2-что-и-зачем-кэшировать)
3. [Архитектура кэша](#3-архитектура-кэша)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры поведения](#5-примеры-поведения)
6. [Инвалидация кэша — главный вызов](#6-инвалидация-кэша--главный-вызов)
7. [Требования к тестам](#7-требования-к-тестам)
8. [Критерии успеха](#8-критерии-успеха)

---

## 1. Цель задачи

Подключить Spring Cache с Redis-бэкендом и кэшировать данные, которые часто читаются и редко меняются: список курсов, карточки курсов, список преподавателей.

**После выполнения:**
- Повторные запросы к `GET /courses` не ходят в PostgreSQL — данные отдаются из Redis за ~0.1 мс
- При создании/изменении/удалении курса или преподавателя кэш автоматически инвалидируется
- Время отклика `GET /courses` при cache hit: ~2–5 мс (против ~20–100 мс с запросом к БД)

**Контекст:** задача выполняется после CCCRM-0064 (Redis готов). `@EnableCaching` добавляется в конфигурацию; `CacheManager` настраивается с Redis как бэкендом.

---

## 2. Что и зачем кэшировать

### Правило выбора кандидатов для кэширования

Кэш имеет смысл когда выполняются **все три условия**:
1. **Данные читаются часто** — десятки/сотни запросов в минуту
2. **Данные меняются редко** — раз в час/день, а не каждую секунду
3. **Запрос к БД ощутимо дорог** — JOIN, агрегация, полнотекстовый поиск

### Что кэшируем в CRM

| Данные | Кэш | TTL | Обоснование |
|--------|-----|-----|------------|
| Список курсов | `courses` | 10 мин | Менеджеры просматривают список постоянно при работе с лидами; курсы меняются редко |
| Курс по ID | `course:{id}` | 10 мин | Используется в LeadsPage dropdown, в карточке лида |
| Список преподавателей | `teachers` | 5 мин | Отображается в форме создания группы |
| Преподаватель по ID | `teacher:{id}` | 5 мин | Карточка преподавателя |

### Что НЕ кэшируем и почему

| Данные | Причина |
|--------|---------|
| Лиды | Меняются часто (статусы, комментарии) — кэш устаревает быстро |
| Студенты | Персональные данные + активные изменения |
| Занятия | Расписание меняется, устаревший кэш создаст путаницу |
| Пользователи | Данные авторизации — staleness недопустим |

---

## 3. Архитектура кэша

### 3.1 Конфигурация — CacheConfig.java

**Путь:** `src/main/java/com/covenantcode/crm/config/CacheConfig.java`

```java
@Configuration
@EnableCaching
public class CacheConfig {

    public static final String CACHE_COURSES  = "courses";
    public static final String CACHE_TEACHERS = "teachers";

    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory factory) {
        // Дефолтная конфигурация для всех кэшей
        RedisCacheConfiguration defaultConfig = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .serializeKeysWith(
                RedisSerializationContext.SerializationPair.fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(
                RedisSerializationContext.SerializationPair.fromSerializer(
                    new GenericJackson2JsonRedisSerializer()));  // JSON, не JDK-сериализация

        // Кастомный TTL для конкретных кэшей
        Map<String, RedisCacheConfiguration> configs = new HashMap<>();
        configs.put(CACHE_COURSES,  defaultConfig.entryTtl(Duration.ofMinutes(10)));
        configs.put(CACHE_TEACHERS, defaultConfig.entryTtl(Duration.ofMinutes(5)));

        return RedisCacheManager.builder(factory)
            .cacheDefaults(defaultConfig)
            .withInitialCacheConfigurations(configs)
            .build();
    }
}
```

**Почему `GenericJackson2JsonRedisSerializer`:**
- Сохраняет данные как JSON — читаемо в Redis CLI
- Включает информацию о типе класса (`@class`), что позволяет десериализовать обратно в правильный DTO
- Не зависит от версии Java/класса (в отличие от JDK-сериализации)

### 3.2 Ключи кэша в Redis

Spring Cache автоматически формирует ключи по схеме: `{cacheName}::{key}`:

| Метод | Ключ в Redis | Пример |
|-------|-------------|--------|
| `getAll()` | `courses::SimpleKey []` | при вызове без параметров |
| `getById(5L)` | `courses::5` | |
| `getAll()` (teacher) | `teachers::SimpleKey []` | |
| `getById(3L)` (teacher) | `teachers::3` | |

---

## 4. Алгоритм выполнения

### 4.1 Добавить аннотации в CourseServiceImpl

```java
@Cacheable(value = CacheConfig.CACHE_COURSES, key = "'all'")
@Transactional(readOnly = true)
public Page<CourseResponse> getAll(String search, CourseStatus status, Pageable pageable) {
    // ... существующая логика
}

@Cacheable(value = CacheConfig.CACHE_COURSES, key = "#id")
@Transactional(readOnly = true)
public CourseResponse getById(Long id) {
    // ... существующая логика
}

@CacheEvict(value = CacheConfig.CACHE_COURSES, allEntries = true)
@Transactional
public CourseResponse create(CourseCreateRequest request) {
    // ... существующая логика
}

@CacheEvict(value = CacheConfig.CACHE_COURSES, allEntries = true)
@Transactional
public CourseResponse update(Long id, CourseUpdateRequest request) {
    // ... существующая логика
}

@CacheEvict(value = CacheConfig.CACHE_COURSES, allEntries = true)
@Transactional
public void delete(Long id) {
    // ... существующая логика
}
```

**Зачем `allEntries = true` при eviction:**
- `getAll()` кэшируется с ключом `all` — при изменении любого курса этот ключ устаревает
- `getById(id)` кэшируется с ключом `{id}` — при изменении одного курса устаревает только его ключ
- Для простоты: при любой записи сбрасываем весь кэш `courses`. В high-load системах можно оптимизировать: при `update(id)` — только `@CacheEvict(key = "#id")` + отдельный evict `all`.

### 4.2 Добавить аннотации в TeacherServiceImpl

По аналогии с курсами:

```java
@Cacheable(value = CacheConfig.CACHE_TEACHERS, key = "'all'")
public Page<TeacherResponse> getAll(String search, Pageable pageable) { ... }

@Cacheable(value = CacheConfig.CACHE_TEACHERS, key = "#id")
public TeacherResponse getById(Long id) { ... }

@CacheEvict(value = CacheConfig.CACHE_TEACHERS, allEntries = true)
public TeacherResponse create(TeacherCreateRequest request) { ... }

@CacheEvict(value = CacheConfig.CACHE_TEACHERS, allEntries = true)
public TeacherResponse update(Long id, TeacherUpdateRequest request) { ... }

@CacheEvict(value = CacheConfig.CACHE_TEACHERS, allEntries = true)
public void delete(Long id) { ... }
```

### 4.3 Важная оговорка: кэш и параметры запроса

`@Cacheable` кэширует результат по ключу. Если `getAll()` принимает `search` и `status` параметры, нужно включать их в ключ:

```java
@Cacheable(value = CacheConfig.CACHE_COURSES,
           key = "#search + '_' + #status + '_' + #pageable.pageNumber")
```

**Проблема:** каждая комбинация параметров — отдельный ключ. При `@CacheEvict(allEntries = true)` все они сбросятся одновременно.

**Альтернатива:** не кэшировать `getAll()` с фильтрами, кэшировать только без фильтров (первая страница, без search). Это проще и покрывает 80% случаев. Выбор — на усмотрение разработчика.

---

## 5. Примеры поведения

### 5.1 Cache Hit vs Cache Miss

```
Первый запрос GET /courses:
  → CourseServiceImpl.getAll() вызван
  → SQL запрос к PostgreSQL (~25 мс)
  → Результат сохранён в Redis с ключом "courses::all", TTL 10 мин
  → Ответ клиенту

Второй запрос GET /courses (в течение 10 минут):
  → Spring Cache перехватывает вызов
  → Redis GET "courses::all" (~0.1 мс)
  → CourseServiceImpl.getAll() НЕ вызывается
  → Ответ клиенту (в ~250 раз быстрее)

POST /courses (создание нового курса):
  → CourseServiceImpl.create() вызван
  → SQL INSERT
  → @CacheEvict: Redis DEL "courses::*" — кэш сброшен
  → Следующий GET /courses: снова пойдёт в БД (cache miss)
```

### 5.2 Проверка через Redis CLI

```bash
# Посмотреть все ключи кэша
docker exec -it crm-redis-dev redis-cli KEYS "courses::*"
# [1] "courses::all"
# [2] "courses::5"

# Посмотреть содержимое
docker exec -it crm-redis-dev redis-cli GET "courses::all"
# {"@class":"org.springframework.data.domain.PageImpl","content":[...]}

# Проверить TTL
docker exec -it crm-redis-dev redis-cli TTL "courses::all"
# 547 (оставшихся секунд)
```

---

## 6. Инвалидация кэша — главный вызов

Инвалидация кэша — одна из двух по-настоящему сложных проблем в computer science. Вот типичные ловушки:

### Ловушка 1: Устаревший кэш при параллельных обновлениях

**Сценарий:** два запроса одновременно обновляют один курс. Оба видят `courses::5` в кэше, оба делают eviction, оба сохраняют новый кэш — но в разном порядке. Один из результатов потерян.

**В нашем случае:** `@CacheEvict` с `allEntries = true` достаточен — мы не делаем `@CachePut` (не записываем новое значение в кэш при update, только чистим). Следующий read заполнит кэш свежими данными из БД.

### Ловушка 2: Self-invocation (@Cacheable не работает)

```java
// Внутри CourseServiceImpl:
public CourseResponse update(Long id, ...) {
    ...
    return this.getById(id);   // ← вызов через `this` — @Cacheable НЕ сработает!
}
```

Spring Cache работает через AOP-прокси. Вызов метода через `this` обходит прокси. Решение: использовать `@CacheEvict` (убрать кэш) вместо `@CachePut` (записать в кэш), и не вызывать `getById` из `update`.

### Ловушка 3: Кэш несовместим с пагинацией

`Page<T>` содержит `Pageable` объект, который не всегда корректно сериализуется. Если при запуске появляются ошибки десериализации — добавить кастомный Jackson-модуль или использовать `List<T>` вместо `Page<T>` для кэшируемых методов.

---

## 7. Требования к тестам

### 7.1 Unit-тесты с mock CacheManager (`CourseServiceCacheTest`)

**Тест 1:** второй вызов `getAll()` не вызывает репозиторий  
- Мок `courseRepository.findAll(...)` → список
- Вызвать `courseService.getAll(...)` дважды
- Проверить: репозиторий вызван **ровно 1 раз** (Mockito `verify times(1)`)

**Тест 2:** `create()` инвалидирует кэш  
- Вызвать `getAll()` (cache miss → репозиторий вызван)
- Вызвать `create(...)` → evict
- Вызвать `getAll()` снова → репозиторий вызван снова (cache miss, т.к. evict)
- Итого репозиторий вызван 2 раза

> Для этих тестов использовать `@SpringBootTest` с `TestRedisCacheManager` или `SimpleCacheManager` — не нужен реальный Redis.

### 7.2 Интеграционный тест (с реальным Redis через Testcontainers)

**Тест 1:** GET /courses дважды → второй раз значительно быстрее (или: в Redis есть ключ `courses::all`)  
**Тест 2:** POST /courses → GET /courses → данные обновлены (кэш не вернул устаревшее)

---

## 8. Критерии успеха

- ✅ `@EnableCaching` добавлен, `RedisCacheManager` настроен с JSON-сериализацией
- ✅ `CourseServiceImpl.getAll()` и `getById()` аннотированы `@Cacheable`
- ✅ `TeacherServiceImpl.getAll()` и `getById()` аннотированы `@Cacheable`
- ✅ Все write-методы (create/update/delete) аннотированы `@CacheEvict`
- ✅ После GET /courses в Redis появляется ключ `courses::*`
- ✅ После POST /courses ключи `courses::*` удаляются из Redis
- ✅ TTL: курсы — 10 мин, преподаватели — 5 мин
- ✅ Unit-тесты: 2 сценария, зелёные
- ✅ Интеграционные тесты: 2 сценария, зелёные
- ✅ PR открыт на ветке `feature/CCCRM-0067`