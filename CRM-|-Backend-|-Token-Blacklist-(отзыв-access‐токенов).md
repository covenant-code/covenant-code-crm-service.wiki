# Техническое задание: CRM | Backend | Token Blacklist (отзыв access-токенов)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Проблема и решение](#2-проблема-и-решение)
3. [Архитектура](#3-архитектура)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры поведения](#5-примеры-поведения)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Реализовать механизм мгновенного отзыва access-токенов через Redis-блэклист. После logout пользователь не сможет использовать даже ещё не истёкший access-токен.

**Контекст:** задача выполняется после CCCRM-0065 (logout уже есть). Сейчас при logout удаляется только refresh-токен — access-токен остаётся валидным ещё до 24 часов. Эта задача закрывает эту дыру.

**Перед началом убедись, что CCCRM-0064 и CCCRM-0065 выполнены.**

---

## 2. Проблема и решение

### Фундаментальная проблема JWT

JWT — это **stateless** токен. После его выдачи сервер не хранит никакого состояния. Валидация происходит только по криптографической подписи. Это значит:

```
Пользователь вышел (logout) → refresh удалён из Redis
Но access-токен ещё живёт 24 часа → злоумышленник продолжает его использовать
Сервер принимает его как валидный — подпись верна!
```

### Решение: Token Blacklist

```
Logout:
  1. Удалить refresh-токен из Redis (CCCRM-0065, уже сделано)
  2. Добавить access-токен в блэклист Redis с TTL = оставшееся время жизни токена

Каждый запрос (JwtAuthenticationFilter):
  1. Проверить подпись JWT — ок
  2. Проверить, нет ли токена в блэклисте → если есть: отклонить (401)
```

**Ключевой принцип TTL:** access-токен после истечения `expiration` перестаёт работать сам по себе. Нет смысла хранить его в блэклисте дольше этого времени. Redis автоматически удалит ключ, когда токен и так стал бы невалидным — никакой ручной чистки не нужно.

---

## 3. Архитектура

### 3.1 Добавить jti-клейм в токены

`jti` (JWT ID) — стандартный клейм RFC 7519 для уникальной идентификации токена. Без него нет способа однозначно идентифицировать конкретный токен в блэклисте.

В `JwtService.buildToken(...)` добавить:
```java
.id(UUID.randomUUID().toString())   // ← jti клейм
```

Добавить метод для извлечения jti:
```java
public String extractTokenId(String token) {
    return extractClaim(token, Claims::getId);
}
```

### 3.2 Структура ключей в Redis

| Ключ | Значение | TTL |
|------|---------|-----|
| `blacklist:{jti}` | `"1"` | `оставшееся время жизни access-токена` |

**Пример:**
```
blacklist:550e8400-e29b-41d4-a716-446655440000  →  "1"  (TTL: 82340s)
```

### 3.3 Новые компоненты

| Компонент | Путь | Описание |
|-----------|------|---------|
| `TokenBlacklistService` | `service/TokenBlacklistService.java` | Интерфейс |
| `TokenBlacklistServiceImpl` | `service/impl/TokenBlacklistServiceImpl.java` | Redis-операции |

### 3.4 Изменения в существующих компонентах

| Компонент | Что изменить |
|-----------|-------------|
| `JwtService` | Добавить `jti` в `buildToken()`, добавить `extractTokenId(token)`, добавить `getRemainingTtl(token)` |
| `AuthServiceImpl.logout(...)` | После удаления refresh → добавить access-токен в блэклист |
| `JwtAuthenticationFilter` | После проверки подписи → проверить блэклист |

---

## 4. Алгоритм выполнения

### 4.1 Обновить JwtService

Добавить в `buildToken(...)`:
```java
return Jwts.builder()
    .claims(extraClaims)
    .subject(userDetails.getUsername())
    .id(UUID.randomUUID().toString())   // ← добавить
    .issuedAt(new Date(now))
    .expiration(new Date(now + ttlMillis))
    .signWith(getSigningKey())
    .compact();
```

Добавить вспомогательные методы:
```java
public String extractTokenId(String token) {
    return extractClaim(token, Claims::getId);
}

public long getRemainingTtlSeconds(String token) {
    Date expiration = extractClaim(token, Claims::getExpiration);
    long remainingMs = expiration.getTime() - System.currentTimeMillis();
    return Math.max(0, remainingMs / 1000);
}
```

### 4.2 TokenBlacklistServiceImpl

```
Константа: KEY_PREFIX = "blacklist:"

add(jti, ttlSeconds):
    если ttlSeconds <= 0: не добавлять (токен уже истёк)
    redisTemplate.opsForValue().set(KEY_PREFIX + jti, "1", Duration.ofSeconds(ttlSeconds))

isBlacklisted(jti):
    return redisTemplate.hasKey(KEY_PREFIX + jti)
```

### 4.3 AuthServiceImpl.logout(...) — расширить

```
1. Удалить refresh из Redis (уже есть из CCCRM-0065)
2. Добавить access-токен в блэклист:
   String jti = jwtService.extractTokenId(accessToken)
   long ttl   = jwtService.getRemainingTtlSeconds(accessToken)
   tokenBlacklistService.add(jti, ttl)
```

**Откуда взять accessToken в logout:**
- Он приходит в Authorization-заголовке: `Bearer <token>`
- В контроллере: `@RequestHeader("Authorization") String authHeader`
- Извлечь: `authHeader.substring(7)` (убрать "Bearer ")

### 4.4 JwtAuthenticationFilter — добавить проверку блэклиста

Найти в `JwtAuthenticationFilter` место, где токен уже прошёл проверку подписи. После этой проверки добавить:

```java
// Проверить блэклист
String tokenId = jwtService.extractTokenId(token);
if (tokenBlacklistService.isBlacklisted(tokenId)) {
    // Токен отозван — не устанавливать SecurityContext
    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
    return;
}
```

> **Влияние на производительность:** каждый запрос делает один `GET` к Redis (~0.1 мс). Это приемлемо — намного лучше, чем запрос к PostgreSQL. При масштабировании можно добавить in-process Bloom Filter для сокращения обращений к Redis, но это оптимизация уровня «мы обрабатываем миллионы RPS».

---

## 5. Примеры поведения

### 5.1 Нормальный logout с мгновенным отзывом

```
1. POST /auth/login → получить access + refresh
2. POST /auth/logout (Authorization: Bearer <access>) + { refreshToken }
   → 204 No Content
   → в Redis: refresh:{userId} удалён, blacklist:{jti} = "1" (TTL 24h)
3. GET /api/v1/leads (Authorization: Bearer <тот же access>)
   → 401 Unauthorized ← токен в блэклисте!
```

### 5.2 Проверка Redis после logout

```bash
# Проверить блэклист
docker exec -it crm-redis-dev redis-cli KEYS "blacklist:*"
# [1] "blacklist:550e8400-e29b-41d4-a716-446655440000"

docker exec -it crm-redis-dev redis-cli TTL "blacklist:550e8400-..."
# 82340 (оставшееся время в секундах)

# После истечения TTL ключ исчезает автоматически
```

---

## 6. Требования к тестам

### 6.1 Unit-тесты (`TokenBlacklistServiceImplTest`)

**Тест 1:** `add(jti, ttl)` → `isBlacklisted(jti)` → true  
**Тест 2:** `isBlacklisted` для несуществующего jti → false  
**Тест 3:** `add` с `ttl = 0` → ключ не создаётся → `isBlacklisted` → false  

### 6.2 Unit-тесты (`JwtServiceTest`)

**Тест 4:** `generateToken` → два разных вызова → разные `jti`  
**Тест 5:** `getRemainingTtlSeconds` → возвращает положительное значение (< expiration)  

### 6.3 Интеграционный тест

**Тест 1: полный flow с блэклистом**
1. POST /auth/login → access-токен
2. POST /auth/logout → 204
3. GET /api/v1/courses с тем же access-токеном → **401** (был бы 200 без блэклиста)

**Тест 2: токен без logout → работает до истечения**
1. POST /auth/login → access-токен
2. GET /api/v1/courses → 200 (токен не в блэклисте)

---

## 7. Критерии успеха

- ✅ Каждый JWT содержит уникальный `jti` клейм
- ✅ После logout access-токен добавляется в блэклист Redis с правильным TTL
- ✅ `JwtAuthenticationFilter` проверяет блэклист на каждый запрос
- ✅ Использование отозванного access-токена возвращает 401
- ✅ Блэклист-ключ автоматически удаляется из Redis после истечения TTL токена
- ✅ Unit-тесты: 5 сценариев, зелёные
- ✅ Интеграционные тесты: 2 сценария, зелёные
- ✅ PR открыт на ветке `feature/CCCRM-0066`