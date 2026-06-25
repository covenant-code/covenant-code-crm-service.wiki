# Техническое задание: CRM | Backend | Публичный Telegram-бот для сбора лидов

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Пользовательский сценарий](#2-пользовательский-сценарий)
3. [Архитектура](#3-архитектура)
4. [Меню и команды бота](#4-меню-и-команды-бота)
5. [Алгоритм выполнения](#5-алгоритм-выполнения)
6. [Примеры диалогов](#6-примеры-диалогов)
7. [Требования к тестам](#7-требования-к-тестам)
8. [Критерии успеха](#8-критерии-успеха)

---

## 1. Цель задачи

Реализовать **публичного Telegram-бота** для образовательного центра. Бот выполняет две роли:

1. **Контент-канал** — регулярно (или по запросу) отправляет подписчикам полезные материалы для начинающих разработчиков: советы, мини-уроки, ссылки на ресурсы.
2. **Воронка лидов** — через встроенное меню пользователь оставляет заявку на обучение. Заявка автоматически создаётся в CRM как лид с источником `TELEGRAM_BOT`.

**Отличие от CCCRM-0047:** тот бот — внутренний (отправляет уведомления сотрудникам). Этот бот — внешний (публичный, для потенциальных студентов).

**Бизнес-ценность:** автоматический сбор лидов 24/7 без участия менеджера. Потенциальный студент находит бота, читает полезный контент, проникается доверием — и оставляет заявку прямо в Telegram.

---

## 2. Пользовательский сценарий

```
Потенциальный студент находит бота (через поиск / реферальную ссылку)
           │
           ▼
  Нажимает /start → приветствие + главное меню
           │
           ├── 📚 Полезное сегодня   → бот присылает тематический пост
           ├── 🎓 Наши курсы         → список актуальных курсов из CRM
           ├── 📝 Оставить заявку    → диалог сбора данных (конверсия в лид)
           └── ❓ FAQ                → ответы на частые вопросы
                    │
         [Оставить заявку]
                    │
           Бот спрашивает имя → фамилию → телефон → интересующий курс
                    │
                    ▼
           POST /api/v1/leads (source=TELEGRAM_BOT)
                    │
                    ▼
           Лид появляется в CRM → менеджер получает уведомление (CCCRM-0047)
```

---

## 3. Архитектура

### 3.1 Подход: Long Polling через отдельный Spring компонент

Бот работает в том же Spring Boot приложении через `telegrambots-springboot-longpolling-starter`. Это упрощает деплой: один Docker-контейнер, один процесс.

Альтернатива — Webhook (бот получает обновления через HTTP-вызов от Telegram). Webhook быстрее при высокой нагрузке, но требует публичного HTTPS-эндпоинта. Для старта подходит Long Polling.

### 3.2 Зависимости (добавить в `pom.xml`)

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

> Если CCCRM-0047 уже реализована, зависимости уже добавлены.

### 3.3 Конфигурация (`application.yml`)

```yaml
telegram:
  lead-bot-token: ${TELEGRAM_LEAD_BOT_TOKEN:}      # токен публичного бота от @BotFather
  lead-bot-username: ${TELEGRAM_LEAD_BOT_USERNAME:} # @username бота
  lead-bot-enabled: ${TELEGRAM_LEAD_BOT_ENABLED:false}
```

### 3.4 Хранение состояния диалога

Бот ведёт пошаговый диалог («wizard»): спрашивает имя, потом фамилию, потом телефон. Между шагами нужно помнить, на каком шаге находится пользователь и что он уже ввёл.

Хранить состояние — в `ConcurrentHashMap<Long, LeadBotSession>` в памяти (ключ — Telegram `chatId`). Это приемлемо для старта. При масштабировании на несколько реплик — заменить на Redis (вынесено за рамки задачи).

**`LeadBotSession`:**
```java
@Data
class LeadBotSession {
    BotStep step;         // AWAITING_FIRST_NAME, AWAITING_LAST_NAME, AWAITING_PHONE, AWAITING_COURSE
    String firstName;
    String lastName;
    String phone;
    String courseName;
    Long chatId;
}

enum BotStep {
    IDLE,
    AWAITING_FIRST_NAME,
    AWAITING_LAST_NAME,
    AWAITING_PHONE,
    AWAITING_COURSE
}
```

### 3.5 Новые компоненты

| Компонент | Путь | Описание |
|-----------|------|---------|
| `LeadBotConfig` | `config/LeadBotConfig.java` | Регистрирует бота в Spring, `@ConditionalOnProperty(lead-bot-enabled=true)` |
| `LeadTelegramBot` | `telegram/LeadTelegramBot.java` | Основной класс бота: `implements LongPollingSingleThreadUpdateConsumer` |
| `LeadBotSession` | `telegram/LeadBotSession.java` | POJO состояния диалога |
| `BotStep` | `telegram/BotStep.java` | Enum шагов диалога |
| `BotContentService` | `telegram/BotContentService.java` | Возвращает контентные посты (советы, FAQ) |

### 3.6 Связь с CRM

`LeadTelegramBot` инжектирует `LeadService` и вызывает `leadService.create(request)` после завершения диалога. `LeadCreateRequest.source` = `"TELEGRAM_BOT"`.

> Добавить `TELEGRAM_BOT` в допустимые значения поля `source` у лида (если `source` — свободная строка, ничего менять не нужно).

---

## 4. Меню и команды бота

### Команды (регистрируются через @BotFather)

| Команда | Описание |
|---------|---------|
| `/start` | Приветствие + главное меню |
| `/courses` | Список актуальных курсов |
| `/apply` | Оставить заявку |
| `/tip` | Получить случайный совет |
| `/faq` | Часто задаваемые вопросы |
| `/cancel` | Отменить текущий диалог |

### Inline-кнопки главного меню (ReplyKeyboardMarkup)

```
┌─────────────────────┬───────────────────┐
│ 📚 Совет дня        │ 🎓 Наши курсы     │
├─────────────────────┼───────────────────┤
│ 📝 Оставить заявку  │ ❓ FAQ             │
└─────────────────────┴───────────────────┘
```

### Контентные посты (примеры советов)

Хранятся в `BotContentService` как список строк (для MVP — хардкод, потом можно вынести в БД или файл). Примеры:

```
💡 Совет #1: Изучи Git с первого дня.
Даже если проект небольшой — коммить каждое изменение.
Команды: git init, git add, git commit, git log

💡 Совет #2: Читаемый код важнее умного кода.
Назови переменную так, чтобы через год не пришлось гадать, что она значит.

💡 Совет #3: Не учи сразу всё.
Выбери один язык, один фреймворк — и дойди до первого рабочего проекта.
```

Метод `BotContentService.getRandomTip()` возвращает случайный совет из списка.

### Список курсов

`BotContentService.formatCourses()` вызывает `CourseRepository.findAllByStatus(ACTIVE, Pageable.unpaged())` и форматирует результат в читаемый текст:

```
🎓 Наши курсы:

1. Java Backend — 16 недель, 45 000 ₽
2. English Speaking — 8 недель, бесплатно

Чтобы записаться → /apply
```

---

## 5. Алгоритм выполнения

### 5.1 Создать `LeadTelegramBot`

Класс аннотируется `@Component`, реализует `LongPollingSingleThreadUpdateConsumer`. Метод `consume(Update update)` — точка входа для всех событий от Telegram.

**Логика обработки:**

```
consume(update):
    если update.hasMessage() && message.hasText():
        text = message.getText()
        chatId = message.getChatId()
        session = sessions.getOrDefault(chatId, новая IDLE сессия)

        если text == "/start" или text == "главное меню" → showMainMenu(chatId)
        если text == "/cancel"                           → cancelDialog(chatId)
        если text == "/tip" или "📚 Совет дня"           → sendRandomTip(chatId)
        если text == "/courses" или "🎓 Наши курсы"      → sendCourseList(chatId)
        если text == "/faq" или "❓ FAQ"                 → sendFaq(chatId)
        если text == "/apply" или "📝 Оставить заявку"   → startLeadDialog(chatId)
        иначе если session.step != IDLE                  → handleDialogStep(chatId, text, session)
        иначе                                            → sendUnknownCommand(chatId)
```

### 5.2 Диалог сбора лида

```
startLeadDialog(chatId):
    sessions.put(chatId, new LeadBotSession(step=AWAITING_FIRST_NAME))
    sendMessage(chatId, "Как вас зовут? Введите имя:")

handleDialogStep(chatId, text, session):
    switch session.step:
        AWAITING_FIRST_NAME:
            session.firstName = text
            session.step = AWAITING_LAST_NAME
            sendMessage(chatId, "Введите фамилию:")

        AWAITING_LAST_NAME:
            session.lastName = text
            session.step = AWAITING_PHONE
            sendMessage(chatId, "Укажите номер телефона для связи:")

        AWAITING_PHONE:
            session.phone = text
            session.step = AWAITING_COURSE
            // Показать inline-кнопки с актуальными курсами
            sendCourseButtons(chatId)

        AWAITING_COURSE:
            session.courseName = text
            session.step = IDLE
            createLead(session)   // POST в CRM
            sessions.remove(chatId)
            sendMessage(chatId, "✅ Заявка принята! Наш менеджер свяжется с вами в ближайшее время.")
            showMainMenu(chatId)
```

### 5.3 Создание лида в CRM

```java
private void createLead(LeadBotSession session) {
    LeadCreateRequest request = LeadCreateRequest.builder()
        .firstName(session.getFirstName())
        .lastName(session.getLastName())
        .phone(session.getPhone())
        .interestedCourseName(session.getCourseName())
        .source("TELEGRAM_BOT")
        .build();
    leadService.create(request);
}
```

Оборачивать в try-catch — если CRM недоступна, уведомить пользователя: «Произошла ошибка. Попробуйте позже или позвоните нам.»

### 5.4 FAQ

Хардкод в `BotContentService.getFaq()`:

```
❓ Часто задаваемые вопросы:

Q: Нужен ли опыт программирования?
A: Нет, курс рассчитан на полных новичков.

Q: Как проходят занятия?
A: Онлайн, 2 раза в неделю по 2 часа.

Q: Можно ли учиться совмещая с работой?
A: Да, занятия в вечернее время.

Q: Есть ли трудоустройство?
A: Помогаем с резюме и даём рекомендации, но не гарантируем трудоустройство.
```

---

## 6. Примеры диалогов

### Стартовое меню

```
Бот: 👋 Привет! Я бот учебного центра Covenant Code.

Здесь ты найдёшь:
• 💡 Полезные советы для начинающих разработчиков
• 🎓 Информацию о наших курсах
• 📝 Возможность оставить заявку на обучение

[📚 Совет дня]   [🎓 Наши курсы]
[📝 Оставить заявку]  [❓ FAQ]
```

### Диалог заявки

```
Пользователь: 📝 Оставить заявку
Бот: Отлично! Давайте оформим заявку. Как вас зовут? Введите имя:

Пользователь: Иван
Бот: Введите фамилию:

Пользователь: Петров
Бот: Укажите номер телефона для связи:

Пользователь: +79161234567
Бот: Какой курс вас интересует?
[Java Backend]  [English Speaking]  [Другой курс]

Пользователь: Java Backend
Бот: ✅ Заявка принята! Наш менеджер свяжется с вами в ближайшее время.
     Спасибо, Иван!
```

### Совет дня

```
Пользователь: 📚 Совет дня
Бот: 💡 Совет дня:

Изучи Git с первого дня.
Даже если проект небольшой — коммить каждое изменение.

git init → git add . → git commit -m "первый коммит"

Это навык №1 для любого разработчика. 🚀
```

---

## 7. Требования к тестам

### 7.1 Unit-тесты (`LeadTelegramBotTest`)

**Тест 1: /apply → диалог стартует, сессия создаётся**
- Мок `Update` с текстом `/apply`
- Проверить: в `sessions` появилась запись с `step = AWAITING_FIRST_NAME`
- Проверить: `TelegramClient.execute(SendMessage)` вызван с текстом «Как вас зовут?»

**Тест 2: полный диалог → lLeadService.create вызван**
- Прогнать через `consume` 4 сообщения: имя → фамилия → телефон → курс
- Проверить: `leadService.create(any())` вызван один раз
- Проверить: сессия удалена из `sessions`

**Тест 3: /cancel во время диалога → сессия сброшена**
- Начать диалог (step = AWAITING_LAST_NAME)
- Отправить `/cancel`
- Проверить: сессия удалена, `leadService.create` не вызван

**Тест 4: ошибка при создании лида → пользователь получает сообщение об ошибке**
- `leadService.create(any())` бросает `RuntimeException`
- Проверить: `TelegramClient.execute` вызван с текстом об ошибке
- Проверить: исключение не пробрасывается наверх

### 7.2 Интеграционный тест

Полноценный интеграционный тест с реальным Telegram невозможен без живого бота. Достаточно unit-тестов с моком `TelegramClient`.

---

## 8. Критерии успеха

- ✅ Бот не запускается при `telegram.lead-bot-enabled=false` — не ломает dev-среду
- ✅ `/start` показывает приветствие и меню с 4 кнопками
- ✅ Диалог `/apply` проходит 4 шага и создаёт лид в CRM с `source = "TELEGRAM_BOT"`
- ✅ `/cancel` в любой момент сбрасывает диалог
- ✅ `/tip` возвращает случайный совет
- ✅ `/courses` показывает актуальные курсы из БД
- ✅ Ошибка при создании лида не крашит бота
- ✅ Лид виден в CRM: `GET /api/v1/leads` возвращает его с `source = "TELEGRAM_BOT"`
- ✅ Unit-тесты: 4 сценария, все зелёные
- ✅ `mvn test` проходит без ошибок
- ✅ PR открыт на ветке `feature/CCCRM-0052`, прошёл код-ревью
