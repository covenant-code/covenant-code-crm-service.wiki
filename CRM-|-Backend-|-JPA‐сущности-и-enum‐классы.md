# Техническое задание: CRM | Backend | JPA-сущности и enum-классы

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Состав сущностей](#2-состав-сущностей)
3. [Архитектура](#3-архитектура)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Схема связей](#5-схема-связей)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Создать JPA-сущности (Entity-классы), которые отображают таблицы базы данных, созданные в задаче **CCCRM-0004 (Flyway-миграции)**. Без этих классов приложение не скомпилируется — все сервисы и репозитории зависят от сущностей.

**Контекст:** Hibernate при старте приложения сравнивает структуру Java-классов со структурой таблиц в БД (`ddl-auto: validate`). Если хотя бы одно поле не совпадает с колонкой — приложение не запустится с ошибкой `SchemaManagementException`. Именно поэтому важно точно следовать схеме из CCCRM-0004.

**Особое внимание: сущность `User` должна реализовывать интерфейс `UserDetails`** из Spring Security. Это обязательное требование для работы JWT-аутентификации: `JwtAuthenticationFilter` и `UserDetailsServiceImpl` работают именно с `UserDetails`, а не с произвольным POJO.

---

## 2. Состав сущностей

### 2.1 Enum-классы

#### `RoleName`
| Значение | Описание |
|----------|---------|
| `ADMIN` | Администратор системы — полный доступ |
| `MANAGER` | Менеджер — работа с лидами, студентами, курсами |
| `TEACHER` | Преподаватель — свои группы и занятия |
| `STUDENT` | Студент — личный профиль и расписание |

#### `LeadStatus`
| Значение | Описание |
|----------|---------|
| `NEW` | Новый лид, ещё не обрабатывался |
| `IN_PROGRESS` | В работе у менеджера |
| `CONTACTED` | Контакт установлен |
| `CONVERTED_TO_STUDENT` | Конвертирован в студента |
| `REJECTED` | Отказ |

#### `CourseStatus`
| Значение | Описание |
|----------|---------|
| `ACTIVE` | Курс активен, доступен для записи |
| `ARCHIVED` | Курс архивирован |

#### `GroupStatus`
| Значение | Описание |
|----------|---------|
| `DRAFT` | Группа создана, набор не начат |
| `ACTIVE` | Группа обучается |
| `COMPLETED` | Обучение завершено |
| `CANCELLED` | Группа отменена |

---

### 2.2 Сущность `Role`

**Таблица:** `roles`

| Поле | Java-тип | JPA-аннотации | Описание |
|------|----------|---------------|---------|
| `id` | `Long` | `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` | Первичный ключ |
| `name` | `RoleName` | `@Enumerated(EnumType.STRING)`, `@Column(nullable = false, unique = true)` | Имя роли |

---

### 2.3 Сущность `User`

**Таблица:** `users` | **Реализует:** `UserDetails`

| Поле | Java-тип | JPA-аннотации | Описание |
|------|----------|---------------|---------|
| `id` | `Long` | `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` | Первичный ключ |
| `firstName` | `String` | `@Column(name = "first_name", nullable = false, length = 100)` | Имя |
| `lastName` | `String` | `@Column(name = "last_name", nullable = false, length = 100)` | Фамилия |
| `email` | `String` | `@Column(nullable = false, unique = true)` | Email — логин |
| `password` | `String` | `@Column(nullable = false)` | BCrypt-хэш |
| `phone` | `String` | `@Column(length = 20)` | Телефон (nullable) |
| `role` | `Role` | `@ManyToOne(fetch = FetchType.LAZY)`, `@JoinColumn(name = "role_id", nullable = false)` | Роль пользователя |
| `enabled` | `boolean` | `@Column(nullable = false)` | Активен ли аккаунт |
| `createdAt` | `OffsetDateTime` | `@CreationTimestamp`, `@Column(name = "created_at", nullable = false, updatable = false)` | Дата создания |
| `updatedAt` | `OffsetDateTime` | `@UpdateTimestamp`, `@Column(name = "updated_at", nullable = false)` | Дата обновления |

**Методы `UserDetails` (переопределить):**

| Метод | Возвращает | Примечание |
|-------|-----------|------------|
| `getAuthorities()` | `List.of(new SimpleGrantedAuthority("ROLE_" + role.getName().name()))` | Конвертирует роль в Spring Security GrantedAuthority |
| `getUsername()` | `email` | Spring Security использует этот метод как идентификатор |
| `getPassword()` | `password` | Возвращает хэш — Spring Security сам сравнивает |
| `isAccountNonExpired()` | `true` | Срок аккаунта не истекает |
| `isAccountNonLocked()` | `true` | Блокировка через `enabled`, не через этот метод |
| `isCredentialsNonExpired()` | `true` | Срок пароля не истекает |
| `isEnabled()` | `enabled` | Использует поле `enabled` из сущности |

---

### 2.4 Сущность `Course`

**Таблица:** `courses`

| Поле | Java-тип | JPA-аннотации | Описание |
|------|----------|---------------|---------|
| `id` | `Long` | `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` | Первичный ключ |
| `title` | `String` | `@Column(nullable = false)` | Название курса |
| `description` | `String` | `@Column(columnDefinition = "TEXT")` | Описание (nullable) |
| `durationInWeeks` | `int` | `@Column(name = "duration_in_weeks", nullable = false)` | Длительность в неделях |
| `price` | `BigDecimal` | `@Column(nullable = false, precision = 10, scale = 2)` | Стоимость |
| `status` | `CourseStatus` | `@Enumerated(EnumType.STRING)`, `@Column(nullable = false)` | Статус курса |
| `createdAt` | `OffsetDateTime` | `@CreationTimestamp`, `@Column(name = "created_at", nullable = false, updatable = false)` | Дата создания |
| `updatedAt` | `OffsetDateTime` | `@UpdateTimestamp`, `@Column(name = "updated_at", nullable = false)` | Дата обновления |

---

### 2.5 Сущность `Lead`

**Таблица:** `leads`

| Поле | Java-тип | JPA-аннотации | Описание |
|------|----------|---------------|---------|
| `id` | `Long` | `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` | Первичный ключ |
| `firstName` | `String` | `@Column(name = "first_name", nullable = false, length = 100)` | Имя |
| `lastName` | `String` | `@Column(name = "last_name", length = 100)` | Фамилия (nullable) |
| `phone` | `String` | `@Column(nullable = false, length = 20)` | Телефон |
| `email` | `String` | `@Column` | Email (nullable) |
| `source` | `String` | `@Column` | Источник лида (nullable) |
| `interestedCourse` | `Course` | `@ManyToOne(fetch = FetchType.LAZY)`, `@JoinColumn(name = "interested_course_id")` | Интересующий курс (nullable) |
| `status` | `LeadStatus` | `@Enumerated(EnumType.STRING)`, `@Column(nullable = false)` | Статус лида |
| `comment` | `String` | `@Column(columnDefinition = "TEXT")` | Комментарий (nullable) |
| `assignedManager` | `User` | `@ManyToOne(fetch = FetchType.LAZY)`, `@JoinColumn(name = "assigned_manager_id")` | Ответственный менеджер (nullable) |
| `convertedStudent` | `Student` | `@OneToOne(fetch = FetchType.LAZY)`, `@JoinColumn(name = "converted_student_id", unique = true)` | Студент после конвертации (nullable) |
| `createdAt` | `OffsetDateTime` | `@CreationTimestamp`, `@Column(name = "created_at", nullable = false, updatable = false)` | Дата создания |
| `updatedAt` | `OffsetDateTime` | `@UpdateTimestamp`, `@Column(name = "updated_at", nullable = false)` | Дата обновления |

---

### 2.6 Сущность `LeadComment`

**Таблица:** `lead_comments`

| Поле | Java-тип | JPA-аннотации | Описание |
|------|----------|---------------|---------|
| `id` | `Long` | `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` | Первичный ключ |
| `lead` | `Lead` | `@ManyToOne(fetch = FetchType.LAZY)`, `@JoinColumn(name = "lead_id", nullable = false)` | Лид-владелец |
| `author` | `User` | `@ManyToOne(fetch = FetchType.LAZY)`, `@JoinColumn(name = "author_id", nullable = false)` | Автор комментария |
| `text` | `String` | `@Column(columnDefinition = "TEXT", nullable = false)` | Текст комментария |
| `createdAt` | `OffsetDateTime` | `@CreationTimestamp`, `@Column(name = "created_at", nullable = false, updatable = false)` | Дата создания |

---

### 2.7 Сущность `Student`

**Таблица:** `students`

| Поле | Java-тип | JPA-аннотации | Описание |
|------|----------|---------------|---------|
| `id` | `Long` | `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` | Первичный ключ |
| `user` | `User` | `@OneToOne(fetch = FetchType.LAZY)`, `@JoinColumn(name = "user_id", unique = true)` | Системный аккаунт (nullable) |
| `firstName` | `String` | `@Column(name = "first_name", nullable = false, length = 100)` | Имя |
| `lastName` | `String` | `@Column(name = "last_name", nullable = false, length = 100)` | Фамилия |
| `phone` | `String` | `@Column(length = 20)` | Телефон (nullable) |
| `email` | `String` | `@Column` | Email (nullable) |
| `birthDate` | `LocalDate` | `@Column(name = "birth_date")` | Дата рождения (nullable) |
| `createdAt` | `OffsetDateTime` | `@CreationTimestamp`, `@Column(name = "created_at", nullable = false, updatable = false)` | Дата создания |
| `updatedAt` | `OffsetDateTime` | `@UpdateTimestamp`, `@Column(name = "updated_at", nullable = false)` | Дата обновления |

---

### 2.8 Сущность `StudyGroup`

**Таблица:** `study_groups`

| Поле | Java-тип | JPA-аннотации | Описание |
|------|----------|---------------|---------|
| `id` | `Long` | `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` | Первичный ключ |
| `name` | `String` | `@Column(nullable = false)` | Название группы |
| `course` | `Course` | `@ManyToOne(fetch = FetchType.LAZY)`, `@JoinColumn(name = "course_id", nullable = false)` | Курс |
| `teacher` | `User` | `@ManyToOne(fetch = FetchType.LAZY)`, `@JoinColumn(name = "teacher_id", nullable = false)` | Преподаватель |
| `students` | `Set<Student>` | `@ManyToMany`, `@JoinTable(name = "study_group_students", joinColumns = @JoinColumn(name = "study_group_id"), inverseJoinColumns = @JoinColumn(name = "student_id"))` | Студенты группы |
| `startDate` | `LocalDate` | `@Column(name = "start_date", nullable = false)` | Дата начала |
| `status` | `GroupStatus` | `@Enumerated(EnumType.STRING)`, `@Column(nullable = false)` | Статус группы |
| `createdAt` | `OffsetDateTime` | `@CreationTimestamp`, `@Column(name = "created_at", nullable = false, updatable = false)` | Дата создания |
| `updatedAt` | `OffsetDateTime` | `@UpdateTimestamp`, `@Column(name = "updated_at", nullable = false)` | Дата обновления |

---

### 2.9 Сущность `Lesson`

**Таблица:** `lessons`

| Поле | Java-тип | JPA-аннотации | Описание |
|------|----------|---------------|---------|
| `id` | `Long` | `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` | Первичный ключ |
| `studyGroup` | `StudyGroup` | `@ManyToOne(fetch = FetchType.LAZY)`, `@JoinColumn(name = "study_group_id", nullable = false)` | Учебная группа |
| `teacher` | `User` | `@ManyToOne(fetch = FetchType.LAZY)`, `@JoinColumn(name = "teacher_id", nullable = false)` | Преподаватель |
| `topic` | `String` | `@Column(nullable = false, length = 500)` | Тема занятия |
| `description` | `String` | `@Column(columnDefinition = "TEXT")` | Описание (nullable) |
| `lessonDate` | `LocalDate` | `@Column(name = "lesson_date", nullable = false)` | Дата занятия |
| `startTime` | `LocalTime` | `@Column(name = "start_time", nullable = false)` | Время начала |
| `endTime` | `LocalTime` | `@Column(name = "end_time", nullable = false)` | Время окончания |
| `createdAt` | `OffsetDateTime` | `@CreationTimestamp`, `@Column(name = "created_at", nullable = false, updatable = false)` | Дата создания |
| `updatedAt` | `OffsetDateTime` | `@UpdateTimestamp`, `@Column(name = "updated_at", nullable = false)` | Дата обновления |

---

## 3. Архитектура

### 3.1 Новые компоненты (создать)

| Компонент | Путь | Описание |
|-----------|------|---------|
| `RoleName` | `entity/enums/RoleName.java` | Enum: роли пользователей |
| `LeadStatus` | `entity/enums/LeadStatus.java` | Enum: статусы лида |
| `CourseStatus` | `entity/enums/CourseStatus.java` | Enum: статусы курса |
| `GroupStatus` | `entity/enums/GroupStatus.java` | Enum: статусы учебной группы |
| `Role` | `entity/Role.java` | Справочник ролей |
| `User` | `entity/User.java` | Пользователь системы, реализует `UserDetails` |
| `Course` | `entity/Course.java` | Учебный курс |
| `Lead` | `entity/Lead.java` | Потенциальный клиент |
| `LeadComment` | `entity/LeadComment.java` | Комментарий к лиду |
| `Student` | `entity/Student.java` | Студент учебного центра |
| `StudyGroup` | `entity/StudyGroup.java` | Учебная группа |
| `Lesson` | `entity/Lesson.java` | Отдельное занятие |

### 3.2 Существующие компоненты — изменить

В этой задаче ни один существующий файл не изменяется. Все создаваемые компоненты — новые.

### 3.3 Поток данных / цепочка зависимостей

```
Flyway-миграции (CCCRM-0004)
    ↓  создают таблицы в БД
JPA-сущности (эта задача)
    ↓  Hibernate отображает классы на таблицы; ddl-auto: validate проверяет соответствие
Репозитории (CCCRM-0006)
    ↓  Spring Data JPA строит запросы к сущностям
Сервисы (CCCRM-0006 и далее)
    ↓  бизнес-логика оперирует сущностями
Контроллеры и DTO
```

Ни один сервис, репозиторий или контроллер не может быть скомпилирован до тех пор, пока сущности не созданы. Это делает данную задачу блокирующей для всей последующей разработки.

---

## 4. Алгоритм выполнения

### 4.1 Создать четыре enum-класса

**Файлы:** `src/main/java/com/covenantcode/crm/entity/enums/RoleName.java`, `LeadStatus.java`, `CourseStatus.java`, `GroupStatus.java`

Создай отдельный пакет `entity/enums` и помести в него все четыре перечисления. Значения для каждого enum перечислены в разделе 2.1. Enum-класс в Java — самостоятельная конструкция, не требует аннотаций Spring.

Когда позже ты будешь объявлять поле enum-типа в сущности, обязательно добавь `@Enumerated(EnumType.STRING)`. Подумай, почему `STRING` предпочтительнее `ORDINAL`: что произойдёт, если кто-то добавит новое значение в середину enum-класса при использовании `ORDINAL`? Как это повлияет на уже сохранённые записи в БД?

### 4.2 Создать сущность `Role`

**Файл:** `src/main/java/com/covenantcode/crm/entity/Role.java`

Объяви класс с аннотациями `@Entity` и `@Table(name = "roles")`. Обрати внимание: без `@Table` Hibernate будет искать таблицу с именем, совпадающим с именем класса (`role`), а не `roles`. Поле `name` должно хранить значение enum-а — добавь `@Enumerated(EnumType.STRING)`.

Используй Lombok для генерации конструктора, геттеров и сеттеров — посмотри, какие аннотации используются в существующих классах проекта (например, `TestItem`).

### 4.3 Создать сущность `User` и реализовать `UserDetails`

**Файл:** `src/main/java/com/covenantcode/crm/entity/User.java`

Это самая важная сущность задачи. Помимо стандартного набора JPA-аннотаций, класс должен объявить `implements UserDetails` из пакета `org.springframework.security.core.userdetails`.

Зачем это нужно? Открой файл `src/main/java/com/covenantcode/crm/security/JwtAuthenticationFilter.java` и `UserDetailsServiceImpl.java`. Ты увидишь, что Spring Security оперирует именно объектами типа `UserDetails` — загружает их, проверяет, помещает в `SecurityContext`. Если `User` не реализует этот интерфейс, вся цепочка аутентификации сломается.

Интерфейс требует реализовать семь методов. Изучи их назначение по таблице в разделе 2.3. Особо важен `getAuthorities()` — он сообщает Spring Security, какие права есть у пользователя. Метод должен вернуть коллекцию с одним элементом: `SimpleGrantedAuthority` с префиксом `"ROLE_"` перед именем роли. Именно этот префикс ожидает `@PreAuthorize("hasRole('ADMIN')")` в контроллерах. Почему нужен именно этот префикс — изучи документацию Spring Security по `hasRole` vs `hasAuthority`.

Поле `role` — это связь `@ManyToOne`. Обязательно укажи `fetch = FetchType.LAZY`, чтобы роль подгружалась только при обращении, а не автоматически при каждом запросе пользователя.

### 4.4 Создать сущность `Course`

**Файл:** `src/main/java/com/covenantcode/crm/entity/Course.java`

Обрати внимание на поле `price` типа `BigDecimal`. Почему не `double` или `float`? Денежные значения требуют точной арифметики — типы с плавающей точкой дают погрешности при вычислениях. `BigDecimal` лишён этого недостатка.

В схеме БД (CCCRM-0004) для `price` и `duration_in_weeks` заданы CHECK-ограничения. Эти ограничения работают на уровне БД — попытка сохранить курс с отрицательной ценой будет отклонена PostgreSQL. На уровне Spring потребуется добавить аннотации валидации (`@Positive`, `@PositiveOrZero`) в DTO — но это задача следующих шагов. В сущности эти ограничения не дублируются.

### 4.5 Создать сущность `Lead`

**Файл:** `src/main/java/com/covenantcode/crm/entity/Lead.java`

Обрати особое внимание на поля `assignedManager` и `interestedCourse` — это nullable FK. В миграции (V5) они объявлены с `ON DELETE SET NULL`. Что это означает для JPA? Если связанный объект будет удалён, PostgreSQL автоматически обнулит это поле. В Java-классе это выражается тем, что в `@JoinColumn` не должно быть `nullable = false`.

Поле `convertedStudent` — это `@OneToOne`. Один лид может быть конвертирован ровно в одного студента. В `@JoinColumn` добавь `unique = true` — это соответствует UNIQUE-ограничению в схеме. Почему связь объявлена как `@OneToOne`, а не `@ManyToOne`? Что будет, если убрать `unique = true` на уровне JPA?

### 4.6 Создать сущность `LeadComment`

**Файл:** `src/main/java/com/covenantcode/crm/entity/LeadComment.java`

Заметь: у этой сущности нет поля `updatedAt`. Это сделано намеренно — комментарии к лидам являются иммутабельными: после создания их нельзя редактировать. Наличие `@UpdateTimestamp` было бы семантически неверным и могло бы ввести разработчиков в заблуждение.

Связь с `Lead` объявлена через `@ManyToOne` с `@JoinColumn(name = "lead_id", nullable = false)`. Именно из-за этой связи в миграции V5 указано `ON DELETE CASCADE` — при удалении лида все его комментарии удаляются автоматически на уровне БД.

### 4.7 Создать сущность `Student`

**Файл:** `src/main/java/com/covenantcode/crm/entity/Student.java`

Поле `user` типа `User` — это nullable `@OneToOne`. Студент может существовать в системе без привязанного аккаунта: например, менеджер только что конвертировал лида в студента, но учётная запись для доступа к системе будет создана позже. Отсутствие `nullable = false` в `@JoinColumn` — это осознанное архитектурное решение.

Поле `birthDate` имеет тип `LocalDate` (только дата, без времени). Это принципиально важно: если бы ты использовал `LocalDateTime` или `Timestamp`, при сохранении могли бы возникать проблемы с часовыми поясами. Дата рождения — это просто дата, без привязки к конкретному моменту времени.

### 4.8 Создать сущность `StudyGroup`

**Файл:** `src/main/java/com/covenantcode/crm/entity/StudyGroup.java`

Самая сложная связь в этой задаче — `@ManyToMany` для поля `students`. Один студент может учиться в нескольких группах, одна группа содержит нескольких студентов. В JPA это маппируется через промежуточную таблицу.

Аннотация `@JoinTable(name = "study_group_students", ...)` сообщает Hibernate, какая таблица хранит связи. Изучи структуру таблицы `study_group_students` из CCCRM-0004: два столбца — `study_group_id` и `student_id`. Именно эти имена и нужно указать в `joinColumns` и `inverseJoinColumns`.

Тип поля — `Set<Student>`, а не `List<Student>`. Зачем? При использовании `List` с `@ManyToMany` Hibernate может генерировать неэффективные SQL-запросы (проблема Cartesian product с `@Fetch`). `Set` гарантирует уникальность элементов и хорошо согласуется с составным PK в промежуточной таблице. Инициализируй поле сразу: `new HashSet<>()` — это предотвратит `NullPointerException` при первом обращении к коллекции.

Почему `FetchType.LAZY` критичен именно здесь? Если бы ты указал `EAGER`, каждый запрос учебной группы тянул бы за собой всех студентов. Представь, что в группе 30 студентов — и такой запрос выполняется при отображении списка из 100 групп. Это классическая проблема N+1.

### 4.9 Создать сущность `Lesson`

**Файл:** `src/main/java/com/covenantcode/crm/entity/Lesson.java`

Поля `lessonDate`, `startTime`, `endTime` используют типы из пакета `java.time`: `LocalDate` и `LocalTime`. Почему не `Date` и `Timestamp` из старого пакета `java.sql`? Классы `java.time` являются современным API (Java 8+), они иммутабельны, не содержат проблем с часовыми поясами и хорошо интегрированы с Hibernate 6.x.

`LocalDate` хранит только дату (год, месяц, день), `LocalTime` — только время (часы, минуты, секунды). Это точно соответствует типам колонок `DATE` и `TIME` в PostgreSQL. Попытка использовать `LocalDateTime` для колонки `DATE` привела бы к ошибке маппинга.

---

## 5. Схема связей

```
RoleName (enum)
    │
    │ @Enumerated(STRING)
    ▼
roles ──────────────────────────(1:N)── users
                                          │
                       ┌──────────────────┼──────────────────┐
                       │                  │                  │
                (assigned_manager)   (author_id)        (teacher_id)
                       │                  │                  │
courses ──(1:N)── leads ──(1:0..1)──  lead_comments    study_groups ──(1:N)── lessons
    │               │                                       │
    │        (converted_student_id,                  (N:M через
    │              UNIQUE)                      study_group_students)
    │               │                                       │
    └──(1:N)── study_groups                           students
                                                           │
users ──────────────────────────(1:0..1, nullable)─────────┘
                                     (user_id)
```

**Пояснение к связям:**

```
roles          ──(1:N)──  users               [users.role_id → roles.id]
users          ──(1:N)──  leads               [leads.assigned_manager_id → users.id, nullable]
courses        ──(1:N)──  leads               [leads.interested_course_id → courses.id, nullable]
leads          ──(1:0..1)── students          [leads.converted_student_id → students.id, UNIQUE]
leads          ──(1:N)──  lead_comments       [lead_comments.lead_id → leads.id, CASCADE]
users          ──(1:N)──  lead_comments       [lead_comments.author_id → users.id]
users          ──(1:0..1)── students          [students.user_id → users.id, UNIQUE, nullable]
courses        ──(1:N)──  study_groups        [study_groups.course_id → courses.id]
users          ──(1:N)──  study_groups        [study_groups.teacher_id → users.id]
students       ──(N:M)──  study_groups        [study_group_students: composite PK]
study_groups   ──(1:N)──  lessons             [lessons.study_group_id → study_groups.id, CASCADE]
users          ──(1:N)──  lessons             [lessons.teacher_id → users.id]
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты

Для JPA-сущностей unit-тесты не пишутся. Сущности — это простые POJO с аннотациями, в них нет бизнес-логики, которую нужно тестировать изолированно.

### 6.2 Проверка через запуск приложения

Запусти приложение с dev-профилем:

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

Если хотя бы одна сущность не соответствует схеме БД (неправильное имя колонки, неверный тип, отсутствующее поле), Hibernate выбросит `SchemaManagementException` или `MappingException` при старте. Приложение не запустится — это немедленная обратная связь.

### 6.3 Проверка через интеграционные тесты

```bash
mvn test
```

`BaseIntegrationTest` поднимает PostgreSQL через Testcontainers, Flyway применяет все миграции из CCCRM-0004, затем Hibernate проверяет (`ddl-auto: validate`) соответствие сущностей схеме. Если тесты проходят — сущности корректны.

---

## 7. Критерии успеха

- ✅ Созданы 4 enum-класса: `RoleName`, `LeadStatus`, `CourseStatus`, `GroupStatus`
- ✅ Созданы 8 entity-классов: `Role`, `User`, `Course`, `Lead`, `LeadComment`, `Student`, `StudyGroup`, `Lesson`
- ✅ Класс `User` реализует `UserDetails`, все 7 методов переопределены корректно
- ✅ `getAuthorities()` возвращает `SimpleGrantedAuthority` с префиксом `"ROLE_"`
- ✅ Все enum-поля аннотированы `@Enumerated(EnumType.STRING)`
- ✅ Все аудит-поля используют `@CreationTimestamp` / `@UpdateTimestamp`
- ✅ Связь `@ManyToMany` в `StudyGroup` использует `Set<Student>` с `@JoinTable`
- ✅ Все `@ManyToOne` и `@OneToOne` используют `FetchType.LAZY`
- ✅ Приложение запускается без ошибок Hibernate (`SchemaManagementException` отсутствует)
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0005`, прошёл код-ревью

---