# Техническое задание: CRM | Backend | Refresh Token в Redis + Logout

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Проблема и решение](#2-проблема-и-решение)
3. [Контракт API](#3-контракт-api)
4. [Архитектура](#4-архитектура)
5. [Алгоритм выполнения](#5-алгоритм-выполнения)
6. [Примеры запросов и ответов](#6-примеры-запросов-и-ответов)
7. [Требования к тестам](#7-требования-к-тестам)
8. [Критерии успеха](#8-критерии-успеха)

---

## 1. Цель задачи

Реализовать хранение refresh-токенов в Redis и два новых эндпоинта: обновление access-токена (`POST /auth/refresh`) и выход (`POST /auth/logout`).

**После выполнения:**
- Refresh-токены хранятся в Redis с TTL 7 дней — их можно отозвать в любой момент
- `POST /auth/refresh` позволяет получить новый access-токен без повторного логина
- `POST /auth/logout` мгновенно инвалидирует сессию пользователя

**Контекст:** задача выполняется после CCCRM-0064 (Redis готов). `JwtService.generateRefreshToken()` уже существует, но refresh-токены нигде не хранятся — они просто выдаются клиенту, и нет способа их отозвать.

---

## 2. Проблема и решение

### Текущее состояние (проблема)

```
Логин → выдать access (24ч) + refresh (7д) → хранить нигде не нужно
POST /auth/refresh → нет такого эндпоинта
Logout → нет такого эндпоинта
```

Если access-токен украден — он действителен ещё 24 часа. Нет никакого способа принудительно завершить сессию.

### После реализации (решение)

```
Логин → выдать access (24ч) + refresh (7д)
      → сохранить refresh в Redis: ключ "refresh:{userId}" → токен, TTL 7д

POST /auth/refresh → проверить refresh в Redis → выдать новый access
                  → ротировать: удалить старый refresh, сохранить новый

POST /auth/logout  → удалить refresh из Redis → сессия завершена
```

**Почему Redis, а не PostgreSQL:**
- Refresh-токен — это временные данные с жёстким сроком жизни
- Redis поддерживает TTL нативно: ключ удаляется автоматически через 7 дней без cron-задач
- Операции SET/GET/DEL в Redis занимают ~0.1 мс против 5–50 мс для PostgreSQL

**Ротация refresh-токенов:** при каждом `/auth/refresh` выдаётся новый refresh-токен, а старый удаляется. Это позволяет обнаружить кражу: если злоумышленник использовал refresh-токен, следующая попытка легитимного пользователя завершится ошибкой.

---

## 3. Контракт API

### 3.1 POST /api/v1/auth/refresh

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/auth/refresh` |
| Аутентификация | Нет (публичный) |

**Запрос:**
```json
{ "refreshToken": "eyJhbGci..." }
```

**Ответ — 200 OK:**
```json
{
  "accessToken": "eyJhbGci...",
  "refreshToken": "eyJhbGci..."
}
```

**Ошибки:**

| Ситуация | HTTP | `type` | `detail` |
|---------|------|--------|---------|
| Невалидная JWT-подпись | 401 | `unauthorized` | `"Refresh token недействителен"` |
| Токен истёк | 401 | `unauthorized` | `"Refresh token истёк"` |
| Токен не найден в Redis | 401 | `unauthorized` | `"Сессия завершена. Выполните вход повторно."` |

### 3.2 POST /api/v1/auth/logout

| Параметр | Значение |
|---------|---------|
| Метод | `POST` |
| URL | `/api/v1/auth/logout` |
| Аутентификация | Bearer JWT (обязательна) |

**Запрос:**
```json
{ "refreshToken": "eyJhbGci..." }
```

**Ответ — 204 No Content** (пустое тело).

---

## 4. Архитектура

### 4.1 Новые компоненты

| Компонент | Путь | Описание |
|-----------|------|---------|
| `RefreshTokenService` | `service/RefreshTokenService.java` | Интерфейс |
| `RefreshTokenServiceImpl` | `service/impl/RefreshTokenServiceImpl.java` | Операции с Redis |
| `RefreshRequest` | `dto/auth/RefreshRequest.java` | `{ refreshToken: String }` |
| `LogoutRequest` | `dto/auth/LogoutRequest.java` | `{ refreshToken: String }` |

### 4.2 Изменения в существующих компонентах

| Компонент | Что изменить |
|-----------|-------------|
| `AuthService` | Добавить методы `refresh(RefreshRequest)`, `logout(LogoutRequest, String accessToken)` |
| `AuthServiceImpl` | Реализовать; при логине сохранять refresh в Redis |
| `AuthController` | Добавить `POST /refresh` и `POST /logout` |
| `SecurityConfig` | Добавить `/api/v1/auth/refresh` в публичные эндпоинты |
| `AuthResponse` | Убедиться, что возвращает оба токена |

### 4.3 Структура ключей в Redis

| Ключ | Значение | TTL |
|------|---------|-----|
| `refresh:{userId}` | строка refresh-токена | 7 дней (604800 секунд) |

**Пример:**
```
refresh:42  →  "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."  (TTL: 604800s)
```

Один пользователь = один активный refresh-токен. При повторном логине с другого устройства старый токен перезаписывается. Это намеренное ограничение для простоты; мультисессионность — отдельная задача.

---

## 5. Алгоритм выполнения

### 5.1 RefreshTokenServiceImpl

**Зависимость:** `RedisTemplate<String, String>` из CCCRM-0064.

```
Константа: KEY_PREFIX = "refresh:"
Константа: TTL = 7 дней

save(userId, refreshToken):
    redisTemplate.opsForValue().set(KEY_PREFIX + userId, refreshToken, TTL)

get(userId):
    return redisTemplate.opsForValue().get(KEY_PREFIX + userId)
    // null если ключ не существует или истёк TTL

delete(userId):
    redisTemplate.delete(KEY_PREFIX + userId)

isValid(userId, refreshToken):
    stored = get(userId)
    return stored != null && stored.equals(refreshToken)
```

### 5.2 AuthServiceImpl.login(...) — изменить

После генерации токенов добавить:
```
User user = найти по email
...генерировать токены...
refreshTokenService.save(user.getId(), refreshToken)   // ← добавить
return AuthResponse(accessToken, refreshToken)
```

### 5.3 AuthServiceImpl.refresh(RefreshRequest)

```
1. Провалидировать JWT-подпись и срок refresh-токена через JwtService
   → если невалиден: throw UnauthorizedException("Refresh token недействителен")

2. Извлечь email из токена → найти User → получить userId

3. Проверить наличие в Redis: refreshTokenService.isValid(userId, request.refreshToken)
   → если не найден или не совпадает: throw UnauthorizedException("Сессия завершена...")

4. Ротация: refreshTokenService.delete(userId)

5. Сгенерировать новые access + refresh токены
   refreshTokenService.save(userId, newRefreshToken)

6. Вернуть AuthResponse(newAccessToken, newRefreshToken)
```

### 5.4 AuthServiceImpl.logout(LogoutRequest, userId)

```
1. Удалить refresh-токен из Redis: refreshTokenService.delete(userId)
2. Вернуть void (204)
```

> Access-токен при logout не отзывается в этой задаче — он остаётся валидным до истечения TTL (24 ч). Для мгновенного отзыва access-токенов — см. CCCRM-0066 (Token Blacklist).

### 5.5 AuthController

```java
@PostMapping("/refresh")
public ResponseEntity<AuthResponse> refresh(@Valid @RequestBody RefreshRequest request)

@PostMapping("/logout")
@PreAuthorize("isAuthenticated()")
public ResponseEntity<Void> logout(@Valid @RequestBody LogoutRequest request,
                                   Authentication authentication)
```

В logout получить `userId` из `authentication.getName()` → найти пользователя → `refreshTokenService.delete(userId)`.

---

## 6. Примеры запросов и ответов

### 6.1 Обновление токена

```http
POST /api/v1/auth/refresh
Content-Type: application/json

{ "refreshToken": "eyJhbGci..." }
```

```json
HTTP 200 OK
{
  "accessToken": "eyJhbGci...новый...",
  "refreshToken": "eyJhbGci...новый..."
}
```

### 6.2 Logout

```http
POST /api/v1/auth/logout
Authorization: Bearer eyJhbGci...
Content-Type: application/json

{ "refreshToken": "eyJhbGci..." }
```

```
HTTP 204 No Content
```

После logout попытка использовать тот же refresh-токен:
```json
HTTP 401 Unauthorized
{
  "type": "unauthorized",
  "detail": "Сессия завершена. Выполните вход повторно."
}
```

---

## 7. Требования к тестам

### 7.1 Unit-тесты (`RefreshTokenServiceImplTest`)

**Тест 1:** `save` → `get` → возвращает сохранённый токен  
**Тест 2:** `save` → `delete` → `get` → возвращает null  
**Тест 3:** `isValid` с правильным токеном → true  
**Тест 4:** `isValid` с неправильным токеном → false  

> Использовать `EmbeddedRedis` или мок `RedisTemplate` через Mockito.

### 7.2 Интеграционные тесты (`AuthControllerIntegrationTest`)

**Тест 1: полный flow — login → refresh → logout**
1. POST /auth/login → получить access + refresh
2. POST /auth/refresh с refresh-токеном → получить новые токены
3. POST /auth/logout → 204
4. POST /auth/refresh со старым refresh-токеном → 401

**Тест 2: refresh с невалидным токеном → 401**  
**Тест 3: logout без аутентификации → 401**

> Тест 1 проверяет полный жизненный цикл сессии.

---

## 8. Критерии успеха

- ✅ При логине refresh-токен сохраняется в Redis (`redis-cli GET refresh:{userId}` возвращает токен)
- ✅ `POST /auth/refresh` возвращает новые access + refresh токены
- ✅ Ротация: после refresh старый refresh-токен больше не работает
- ✅ `POST /auth/logout` удаляет refresh-токен из Redis; повторный `/auth/refresh` → 401
- ✅ TTL ключа в Redis = 7 дней (`redis-cli TTL refresh:{userId}` ≈ 604800)
- ✅ Unit-тесты: 4 сценария, зелёные
- ✅ Интеграционные тесты: 3 сценария, зелёные
- ✅ PR открыт на ветке `feature/CCCRM-0065`