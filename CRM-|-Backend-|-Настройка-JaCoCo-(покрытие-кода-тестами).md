# Техническое задание: CRM | Backend | Настройка JaCoCo (покрытие кода тестами)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Что нужно сделать](#2-что-нужно-сделать)
3. [Конфигурация плагина](#3-конфигурация-плагина)
4. [Исключения из покрытия](#4-исключения-из-покрытия)
5. [Пороговые значения](#5-пороговые-значения)
6. [Проверка результата](#6-проверка-результата)
7. [Критерии успеха](#7-критерии-успеха)

---

## 1. Цель задачи

Подключить и настроить **JaCoCo** (Java Code Coverage Library) для измерения покрытия кода тестами. После выполнения задачи:

- `mvn verify` генерирует HTML-отчёт по покрытию
- сборка **падает**, если покрытие опускается ниже установленного порога
- CI (GitHub Actions, `pr-check.yml`) автоматически проверяет покрытие в каждом PR

**Контекст:** в проекте уже есть unit-тесты (Mockito) и интеграционные тесты (Testcontainers). JaCoCo агрегирует результаты обоих видов тестов в единый отчёт.

**Перед началом:** задача не требует написания нового кода приложения — только изменения в `pom.xml`.

---

## 2. Что нужно сделать

1. Добавить плагин `jacoco-maven-plugin` в секцию `<build><plugins>` файла `pom.xml`.
2. Настроить три фазы:
   - `prepare-agent` — инструментирует байткод перед запуском тестов
   - `report` — генерирует HTML/XML/CSV отчёт после тестов
   - `check` — проверяет соответствие порогам и падает, если покрытие ниже нормы
3. Задать список исключений (классы, которые не нужно мерить).
4. Установить минимальные пороги покрытия.
5. Убедиться, что отчёт генерируется и CI его видит.

---

## 3. Конфигурация плагина

Добавить в `pom.xml` после блока `maven-compiler-plugin`:

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.12</version>
    <configuration>
        <excludes>
            <!-- сгенерированный код и инфраструктура — см. раздел 4 -->
            <exclude>**/entity/**</exclude>
            <exclude>**/dto/**</exclude>
            <exclude>**/mapper/**</exclude>
            <exclude>**/config/**</exclude>
            <exclude>**/exception/**</exclude>
            <exclude>**/*Application.class</exclude>
        </excludes>
    </configuration>
    <executions>

        <!-- 1. Перед тестами: инструментировать байткод, задать путь к файлу данных -->
        <execution>
            <id>prepare-agent</id>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>

        <!-- 2. После тестов (фаза verify): сгенерировать отчёт -->
        <execution>
            <id>report</id>
            <phase>verify</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>

        <!-- 3. После отчёта: проверить пороги -->
        <execution>
            <id>check</id>
            <phase>verify</phase>
            <goals>
                <goal>check</goal>
            </goals>
            <configuration>
                <rules>
                    <rule>
                        <element>BUNDLE</element>
                        <limits>
                            <limit>
                                <counter>LINE</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.70</minimum>
                            </limit>
                            <limit>
                                <counter>BRANCH</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.60</minimum>
                            </limit>
                        </limits>
                    </rule>
                </rules>
            </configuration>
        </execution>

    </executions>
</plugin>
```

---

## 4. Исключения из покрытия

Следующие классы **не должны влиять на метрику** — они либо генерируются автоматически, либо являются инфраструктурным клеем без бизнес-логики:

| Паттерн | Причина исключения |
|---------|-------------------|
| `**/entity/**` | JPA-сущности: геттеры/сеттеры генерирует Lombok, бизнес-логики нет |
| `**/dto/**` | DTO-классы: аналогично Lombok, тестировать нечего |
| `**/mapper/**` | MapStruct генерирует реализацию в compile-time, исходный интерфейс пуст |
| `**/config/**` | Spring-конфигурация: `SecurityConfig`, `OpenApiConfig` — декларативный клей |
| `**/exception/**` | Классы исключений: простые POJO без ветвлений |
| `**/*Application.class` | Точка входа Spring Boot — не тестируется unit-тестами |

> **Что остаётся под измерением:** `service/`, `controller/`, `repository/`, `security/` — именно там живёт бизнес-логика, которую нужно покрывать тестами.

---

## 5. Пороговые значения

| Метрика | Порог | Обоснование |
|---------|-------|-------------|
| **LINE** (строки кода) | **70%** | Достижимо при наличии unit + integration тестов по каждой задаче |
| **BRANCH** (ветки условий) | **60%** | Ветвления в `if/else`, `switch` — их покрыть сложнее, но 60% реалистично |

**Как повышать пороги со временем:** после реализации каждого нового модуля (CCCRM-0045+) тесты добавляются по ТЗ — покрытие будет расти. Пересмотреть пороги в сторону повышения (до 75/65) после завершения основных модулей.

> Если сборка падает из-за низкого покрытия — это сигнал, что в текущем PR не хватает тестов, а не повод снижать порог.

---

## 6. Проверка результата

### Локальная проверка

```bash
mvn clean verify
```

После выполнения:
- Отчёт находится в `target/site/jacoco/index.html` — открыть в браузере
- В консоли будет строка вида:
  ```
  [INFO] All coverage checks have been met.
  ```
  или ошибка:
  ```
  [ERROR] Rule violated for bundle crm-service:
          lines covered ratio is 0.65, but expected minimum is 0.70
  ```

### Что смотреть в отчёте

- Зелёный — строка покрыта тестом
- Красный — строка не выполнялась ни в одном тесте
- Жёлтый — ветка покрыта частично (например, `if` есть, но `else` не тестировался)

Открыть пакет `service/impl/` — именно там должно быть наибольшее покрытие.

### CI/CD

`pr-check.yml` запускает `mvn clean install`, который включает фазу `verify`. JaCoCo-проверка выполняется автоматически — PR не пройдёт CI, если покрытие ниже порога.

Добавить шаг публикации отчёта в `pr-check.yml` (опционально):

```yaml
- name: Upload JaCoCo report
  uses: actions/upload-artifact@v4
  if: always()
  with:
    name: jacoco-report
    path: target/site/jacoco/
```

Это позволит скачивать HTML-отчёт прямо из GitHub Actions UI.

---

## 7. Критерии успеха

- ✅ Плагин `jacoco-maven-plugin` добавлен в `pom.xml`
- ✅ `mvn clean verify` завершается успешно и генерирует `target/site/jacoco/index.html`
- ✅ Исключения настроены: entity, dto, mapper, config, exception, Application не влияют на метрику
- ✅ Сборка падает с понятным сообщением, если LINE < 70% или BRANCH < 60%
- ✅ CI (`pr-check.yml`) автоматически проверяет покрытие в каждом PR
- ✅ (опционально) JaCoCo-отчёт публикуется как артефакт GitHub Actions
- ✅ PR открыт на ветке `feature/CCCRM-0053`, прошёл код-ревью