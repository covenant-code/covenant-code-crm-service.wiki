# Техническое задание: CRM | Backend | Интеграция с Telegram (уведомления менеджерам)

> ⚠️ **Важно для порядка выполнения:** эта задача реализует Telegram-уведомления **синхронно** — прямым вызовом `TelegramNotificationService` из сервисного слоя. Это осознанное решение: сначала освоить основную механику, потом усложнить архитектуру.
>
> После выполнения блока RabbitMQ (CCCRM-0068–0071) прямые вызовы будут заменены на публикацию доменных событий в очередь. `TelegramNotificationService` останется без изменений — изменится только то, **кто** и **когда** его вызывает: не сервис напрямую, а асинхронный консьюмер RabbitMQ.

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура](#3-архитектура)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры сообщений](#5-примеры-сообщений)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Реализовать отправку Telegram-уведомлений менеджерам и администраторам при ключевых событиях в CRM. Уведомления помогают команде моментально реагировать на новые лиды и изменения в статусе — без необходимости держать интерфейс CRM постоянно открытым.

**Уведомляемые события:**

| Событие | Получатели | Когда |
|---------|-----------|-------|
| Новый лид создан | Все менеджеры и администраторы | После `POST /api/v1/leads` |
| Статус лида изменился | Назначенный менеджер (или все, если не назначен) | После `PATCH /api/v1/leads/{id}/status` |
| Лид конвертирован в студента | Назначенный менеджер | После `POST /api/v1/leads/{id}/convert` |
| Новый студент создан | Все менеджеры и администраторы | После `POST /api/v1/students` |

**Подход:** Telegram Bot API. Бот отправляет сообщения в чат менеджера или в общий групповой чат команды. Каждый пользователь системы может указать свой Telegram Chat ID в профиле (поле `telegramChatId` в сущности `User`). Если Chat ID задан — уведомление отправляется напрямую пользователю; если нет — в общий командный чат (настраивается через `application.yml`).

**Ограничения:** уведомления — это вспомогательная функция. Ошибка при отправке уведомления (Telegram недоступен, неверный Chat ID) **не должна** прерывать основную бизнес-операцию. Все ошибки отправки логируются, но не пробрасываются наверх.

---

## 2. Контракт API

### 2.1 Новый эндпоинт: привязка Telegram Chat ID

| Параметр | Значение |
|---------|---------|
| Метод | `PATCH` |
| URL | `/api/v1/users/{id}/telegram` |
| Content-Type | `application/json` |
| Аутентификация | Bearer JWT |
| Авторизация | `ADMIN` может привязать любому; `MANAGER`/`TEACHER`/`STUDENT` — только себе |

**Request body:**
```json
{ "telegramChatId": "123456789" }
```

**Response (200 OK):** обновлённый `UserResponse` (с добавленным полем `telegramChatId`).

**Response (404):** пользователь с `id` не найден.

**Response (403):** попытка привязать чужой аккаунт.

> Уведомления — это внутренняя механика сервисного слоя. Отдельного API для отправки нет: они инициируются автоматически при бизнес-событиях.

---

## 3. Архитектура

### 3.1 Зависимость

Добавить в `pom.xml`:
```xml
<dependency>
    <groupId>org.telegram</groupId>
    <artifactId>telegrambots-springboot-longpolling-starter</artifactId>
    <version>7.x</version>
</dependency>
<dependency>
    <groupId>org.telegram</groupId>
    <artifactId>telegrambots-client</artifactId>
    <version>7.x</version>
</dependency>
```

### 3.2 Конфигурация (`application.yml`)

```yaml
telegram:
  bot-token: ${TELEGRAM_BOT_TOKEN:}          # токен от @BotFather
  default-chat-id: ${TELEGRAM_DEFAULT_CHAT_ID:}  # ID общего чата команды (необязательно)
  enabled: ${TELEGRAM_ENABLED:false}         # false по умолчанию, чтобы не ломать dev-среду
```

В `application-dev.yml` оставить `enabled: false`. В `application-prod.yml` включать через env-переменные.

### 3.3 Новые компоненты

| Компонент | Путь | Описание |
|-----------|------|---------|
| `TelegramProperties` | `config/TelegramProperties.java` | `@ConfigurationProperties(prefix = "telegram")` |
| `TelegramConfig` | `config/TelegramConfig.java` | Создаёт `TelegramClient` бин, условно — если `enabled=true` |
| `TelegramNotificationService` | `service/TelegramNotificationService.java` | Интерфейс для отправки уведомлений |
| `TelegramNotificationServiceImpl` | `service/impl/TelegramNotificationServiceImpl.java` | Реализация через Telegram Bot API |
| `TelegramChatIdUpdateRequest` | `dto/user/TelegramChatIdUpdateRequest.java` | DTO для привязки Chat ID |
| Flyway миграция | `db/migration/V10__add_telegram_chat_id.sql` | `ALTER TABLE users ADD COLUMN telegram_chat_id VARCHAR(50)` |

### 3.4 Изменения в существующих компонентах

| Компонент | Что изменить |
|-----------|-------------|
| `User` (entity) | Добавить поле `telegramChatId` (`@Column(name = "telegram_chat_id")`) |
| `UserResponse` | Добавить поле `telegramChatId` |
| `UserController` | Добавить `PATCH /users/{id}/telegram` |
| `UserService` | Добавить метод `updateTelegramChatId(Long id, String chatId, User currentUser)` |
| `LeadServiceImpl` | После создания/изменения лида вызывать `telegramNotificationService.notifyLeadCreated(lead)` |
| `StudentServiceImpl` | После создания студента вызывать `telegramNotificationService.notifyStudentCreated(student)` |

### 3.5 Интерфейс `TelegramNotificationService`

```java
void notifyLeadCreated(Lead lead);
void notifyLeadStatusChanged(Lead lead, LeadStatus oldStatus);
void notifyLeadConverted(Lead lead, Student student);
void notifyStudentCreated(Student student);
```

### 3.6 Поиск получателей

`TelegramNotificationServiceImpl` инжектирует `UserRepository` для поиска получателей:
- Для событий по лиду с назначенным менеджером: отправить назначенному менеджеру (если есть `telegramChatId`).
- Для событий без конкретного получателя: найти всех пользователей с ролями `ADMIN`/`MANAGER` и ненулевым `telegramChatId` — отправить каждому. Если никому не настроен Chat ID — отправить в `defaultChatId` (если задан).

---

## 4. Алгоритм выполнения

### 4.1 Добавить миграцию V10

Создай файл `V10__add_telegram_chat_id.sql`:
```sql
ALTER TABLE users ADD COLUMN IF NOT EXISTS telegram_chat_id VARCHAR(50);
```

### 4.2 Обновить сущность и DTO

Добавь поле `telegramChatId` в `User` и `UserResponse`. Маппер MapStruct подхватит автоматически (имена совпадают).

### 4.3 Реализовать `TelegramConfig`

Создай `@Configuration` класс. Если `telegram.enabled=true` — зарегистрируй бин `TelegramClient`. Если `false` — зарегистрируй `NoOpTelegramNotificationServiceImpl` (пустая реализация, только логирует "Telegram disabled"). Это позволит не ломать dev-среду и не требовать реального бота для разработки.

Используй `@ConditionalOnProperty(name = "telegram.enabled", havingValue = "true")` для условной регистрации.

### 4.4 Реализовать `TelegramNotificationServiceImpl`

Для каждого события формируй текстовое сообщение с Markdown-разметкой (Telegram поддерживает `*жирный*`, `_курсив_`). Отправляй через `TelegramClient.execute(SendMessage)`.

Оборачивай каждую отправку в `try-catch(Exception e)` — логируй ошибку через `log.warn(...)`, но не пробрасывай.

**Формат сообщения для нового лида:**
```
🔔 *Новый лид*
Имя: Иван Петров
Телефон: +79161234567
Курс: Java Backend
Статус: NEW
```

### 4.5 Добавить вызовы в сервисы

В `LeadServiceImpl.create()` после `leadRepository.save()` добавь:
```java
telegramNotificationService.notifyLeadCreated(savedLead);
```

Аналогично в `updateStatus()`, `convert()` и `StudentServiceImpl.create()`.

Вызовы уведомлений — последнее действие в методе, после успешного сохранения.

### 4.6 Реализовать PATCH `/users/{id}/telegram`

В `UserController` добавь метод. В сервисе: найди пользователя, проверь права (ADMIN или владелец), сохрани `telegramChatId`, верни обновлённый `UserResponse`.

---

## 5. Примеры сообщений

### Новый лид
```
🔔 *Новый лид*
👤 Имя: Иван Петров
📞 Телефон: +79161234567
📧 Email: ivan@example.com
📚 Курс: Java Backend
📋 Статус: NEW
🕐 Создан: 25.06.2026 10:30
```

### Смена статуса лида
```
🔄 *Статус лида изменён*
👤 Лид: Иван Петров
📋 Было: IN_PROGRESS → Стало: CONTACTED
🕐 Изменено: 25.06.2026 14:00
```

### Конвертация в студента
```
🎉 *Лид конвертирован в студента*
👤 Лид: Иван Петров
🎓 Студент ID: 42
🕐 Конвертирован: 25.06.2026 15:00
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты (`TelegramNotificationServiceImplTest`)

**Тест 1: `notifyLeadCreated` — сообщение отправлено менеджеру с telegramChatId**
- Мок `UserRepository.findByRoleNameIn(...)` → список из одного менеджера с chatId `"123"`
- Мок `TelegramClient.execute(any(SendMessage.class))`
- Проверить: `execute` вызван один раз

**Тест 2: ошибка при отправке — исключение не выбрасывается**
- Мок `TelegramClient.execute(...)` → бросает `TelegramApiException`
- Проверить: метод завершается без исключения

**Тест 3: нет получателей с chatId и нет defaultChatId — ничего не отправляется**
- Мок: пользователи без telegramChatId, defaultChatId не задан
- Проверить: `execute` не вызван

### 6.2 Интеграционные тесты (`UserControllerIntegrationTest` — новый тест)

**Тест: привязка telegramChatId**
- PATCH `/api/v1/users/{id}/telegram` с телом `{"telegramChatId": "123456789"}`
- Проверить: HTTP 200, `$.telegramChatId = "123456789"`
- Проверить: значение сохранено в БД

> Тесты сервисного слоя используют моки TelegramClient — реального бота поднимать не нужно.

---

## 7. Критерии успеха

- ✅ `telegram.enabled: false` — уведомления не ломают dev-среду
- ✅ `telegram.enabled: true` — уведомления отправляются при создании лида, смене статуса, конвертации, создании студента
- ✅ Ошибка при отправке не прерывает основную операцию
- ✅ `PATCH /api/v1/users/{id}/telegram` сохраняет Chat ID; ADMIN — любому, остальные — только себе
- ✅ Миграция `V10__add_telegram_chat_id.sql` применена
- ✅ Unit-тесты: 3 сценария, все зелёные
- ✅ Интеграционный тест привязки: зелёный
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0047`, прошёл код-ревью