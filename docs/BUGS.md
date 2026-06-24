---
tags: [api-client-bundle, bugs, defects]
created: 2026-06-25
---

# Найденные баги и дефекты

Список дефектов с приоритетами и рекомендациями по исправлению. Стратегические
улучшения — в [RECOMMENDATIONS.md](RECOMMENDATIONS.md). Технический контекст —
в [TECHNICAL.md](TECHNICAL.md).

Шкала: 🔴 критично · 🟠 высоко · 🟡 средне · ⚪ низко/косметика.

---

## 🔴 B1. Невоспроизводимая сборка: `dev-master` в lock

**Где:** [`composer.json`](../composer.json), [`composer.lock`](../composer.lock).

`minimum-stability: dev` без `prefer-stable`; lock фиксирует `guzzle/guzzle` на
`dev-master`. Сборка зависит от состояния ветки upstream в момент `composer install`
— невоспроизводима, потенциально втягивает несовместимые/уязвимые изменения.

**Исправление:** перейти на `guzzlehttp/guzzle` с семантическим ограничением
(`^7.0`), добавить `"prefer-stable": true`, убрать `minimum-stability: dev` или
сменить на `stable`, перегенерировать lock.

---

## 🔴 B2. Незащищённый транспорт (HTTP без TLS)

**Где:** [`parameters.yml`](../src/Resources/config/parameters.yml),
[`Client::getSiteUrl()`](../src/Service/Client.php).

`anime_db.api.host` и `anime_db.site.host` = `http://anime-db.org`. Запросы к API
и генерируемые URL идут по незашифрованному каналу — риск перехвата/подмены (MITM),
особенно для данных плагинов, которые приложение затем исполняет.

**Исправление:** перевести дефолты на `https://`. Проверить, что сайт обслуживает
HTTPS; добавить редирект-политику/проверку сертификата на стороне клиента.

---

## 🔴 B3. Устаревший стек зависимостей (EOL)

**Где:** [`composer.json`](../composer.json), [`.travis.yml`](../.travis.yml).

PHP `>=5.4`, Symfony 2.3/2.6, Guzzle 3, PHPUnit <6, Travis CI — всё снято с
поддержки и не получает патчей безопасности. См. [TECHNICAL.md](TECHNICAL.md#стек).

**Исправление:** см. план миграции в [RECOMMENDATIONS.md](RECOMMENDATIONS.md#миграция-стека).

---

## 🟠 B4. Нет обработки ошибок JSON в `get()`  {#b4}

**Где:** [`Client::get()`](../src/Service/Client.php) (строка ~158).

```php
return json_decode($response->getBody(true), true);
```

При пустом или некорректном теле ответа (HTTP 200, но не-JSON) `json_decode`
вернёт `null` **без исключения**. Вызывающий код получит `null` вместо массива и,
вероятно, упадёт позже с менее информативной ошибкой.

**Исправление:**

```php
$data = json_decode($response->getBody(true), true);
if (json_last_error() !== JSON_ERROR_NONE) {
    throw new \RuntimeException('Invalid JSON in response for "'.$request.'": '.json_last_error_msg());
}
return $data;
```

---

## 🟠 B5. Нет экранирования параметров URL в `getPlugin()`

**Где:** [`Client::getPlugin()`](../src/Service/Client.php).

```php
return $this->get('/plugin/'.$vendor.'/'.$package.'/');
```

`$vendor` и `$package` подставляются в путь без `rawurlencode()`. Значения со
слэшами, точками-сегментами (`..`) или спецсимволами ломают путь или позволяют
манипулировать маршрутом запроса.

**Исправление:**

```php
return $this->get('/plugin/'.rawurlencode($vendor).'/'.rawurlencode($package).'/');
```

---

## 🟡 B6. Скрытая зависимость от глобального `%locale%`

**Где:** [`services.yml`](../src/Resources/config/services.yml).

Сервис требует параметр `%locale%`, определяемый хост-приложением. Если он не
задан — контейнер не скомпилируется. Зависимость неочевидна и не задокументирована.

**Исправление:** ввести собственный параметр `anime_db.api.locale` с дефолтом, либо
явно задокументировать требование; рассмотреть semantic-конфигурацию (см.
[RECOMMENDATIONS.md](RECOMMENDATIONS.md#semantic-config)).

---

## 🟡 B7. Молчаливый откат локали + жёсткое усечение до 2 символов

**Где:** [`Client::setLocale()`](../src/Service/Client.php), конструктор.

- `substr($locale, 0, 2)` исключает коды вида `zh-Hans`, `pt-BR`.
- Конструктор игнорирует результат `setLocale()` — при недопустимой локали объект
  молча остаётся на `'en'`. Если `'en'` нет в `$locales`, состояние невалидно.

**Исправление:** не усекать вслепую (нормализовать через сопоставление со списком);
в конструкторе — бросать исключение либо логировать откол на дефолт; гарантировать,
что текущая локаль всегда присутствует в `$locales`.

---

## 🟡 B8. Хрупкое построение URL к конечным/ведущим слэшам

**Где:** [`Client::getSiteUrl()`](../src/Service/Client.php).

`$this->host.'/'.$this->locale.$path` ломается, если `host` оканчивается на `/`
(двойной слэш) или `$path` не начинается с `/`. Нет нормализации.

**Исправление:** `rtrim($this->host, '/').'/'.$this->locale.'/'.ltrim($path, '/')`
(с согласованием на тесты).

---

## ⚪ B9. Тривиальный DI-тест без ассертов

**Где:** [`AnimeDbApiClientExtensionTest`](../tests/DependencyInjection/AnimeDbApiClientExtensionTest.php).

`testLoad()` вызывает `load()` и ничего не проверяет — тест проходит, даже если
сервисы не зарегистрированы. Ложное чувство покрытия.

**Исправление:** проверять, что после `load()` контейнер содержит определения
`anime_db.api.client` и параметры из `parameters.yml`.

---

## ⚪ B10. PHPDoc класса `Client` озаглавлен «Browser»

**Где:** [`Client.php`](../src/Service/Client.php), строка 16.

Артефакт copy-paste. **Исправление:** заменить на `Client`.

---

## ⚪ B11. Нет `.gitattributes` (`export-ignore`)

Тесты, CI-конфиги, `phpunit.xml` попадают в дистрибутив пакета на Packagist.

**Исправление:** добавить `.gitattributes` с `export-ignore` для `tests/`,
`.travis.yml`, `.scrutinizer.yml`, `phpunit.xml`.

---

## Сводная таблица

| ID  | Приоритет | Тема                                | Файл                          |
|-----|-----------|-------------------------------------|-------------------------------|
| B1  | 🔴        | `dev-master` в lock, нестабильность | composer.json/lock            |
| B2  | 🔴        | HTTP без TLS                        | parameters.yml / Client.php   |
| B3  | 🔴        | EOL-стек                            | composer.json / .travis.yml   |
| B4  | 🟠        | Нет проверки ошибок JSON            | Client::get()                 |
| B5  | 🟠        | Нет экранирования URL-параметров    | Client::getPlugin()           |
| B6  | 🟡        | Скрытая зависимость от `%locale%`   | services.yml                  |
| B7  | 🟡        | Молчаливый откат / усечение локали  | Client::setLocale()           |
| B8  | 🟡        | Хрупкое построение URL              | Client::getSiteUrl()          |
| B9  | ⚪         | DI-тест без ассертов                | AnimeDbApiClientExtensionTest |
| B10 | ⚪         | PHPDoc «Browser»                    | Client.php                    |
| B11 | ⚪         | Нет `.gitattributes`                | (отсутствует)                 |
