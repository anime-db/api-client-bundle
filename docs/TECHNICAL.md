---
tags: [api-client-bundle, technical]
created: 2026-06-25
---

# Техническая информация

Глубокий технический разбор `anime-db/api-client-bundle`. Обзор структуры —
в [PROJECT.md](PROJECT.md); дефекты — в [BUGS.md](BUGS.md).

## Стек

| Технология                       | Версия (требуется)                | Статус на 2026-06      |
|----------------------------------|-----------------------------------|------------------------|
| PHP                              | `>=5.4.0`                         | 🔴 EOL (5.4 с 2015)    |
| Symfony DI / Config / HttpKernel | `2.3.*` / `2.6.*`                 | 🔴 EOL                 |
| Guzzle                           | `>=3.7.0` (lock: `dev-master`)    | 🔴 EOL (3.x abandoned) |
| PHPUnit                          | `PHPUnit_Framework_TestCase` (<6) | 🔴 EOL                 |
| CI                               | Travis CI (.org)                  | 🔴 Сервис закрыт       |

### Зависимости

`composer.json` (рантайм):

```json
"require": {
    "php": ">=5.4.0",
    "guzzle/guzzle": ">=3.7.0"
},
"minimum-stability": "dev"
```

Проблемы:
- `minimum-stability: dev` **без** `prefer-stable: true` → Composer тянет dev-версии.
- `composer.lock` фиксирует `guzzle/guzzle` как `dev-master` — **движущаяся цель**,
  сборка невоспроизводима, безопасность непредсказуема.
- `guzzle/guzzle` (Guzzle 3) заброшен; преемник — `guzzlehttp/guzzle` (6/7).

## Разбор `Client`

Файл: [`src/Service/Client.php`](../src/Service/Client.php).

### Конструктор

```php
public function __construct(Guzzle $client, $host, $prefix, $version, array $locales, $locale) {
    $this->client = $client;
    $this->host = $host;
    $this->locales = $locales;
    $this->prefix = $prefix.'/v'.$version.'/';
    $this->setLocale($locale);
}
```

- Префикс пути собирается один раз: `'/api'.'/v'.'1'.'/'` → `'/api/v1/'`.
- `setLocale()` вызывается в конструкторе; его возврат игнорируется — при
  недопустимой локали объект молча остаётся на `DEFAULT_LOCALE = 'en'`.
- Несогласованность сигнатуры: `$host` приходит из `anime_db.site.host` (а не api),
  что корректно, но неочевидно из имени параметра.

### Построение запроса

```php
protected function get($request) {
    $response = $this->client->get($this->prefix.$this->getLocale().$request)->send();
    if ($response->isError()) {
        throw new \RuntimeException(
            'Failed execute request "'.$request.'" to the server "'.$this->client->getBaseUrl().'"'
        );
    }
    return json_decode($response->getBody(true), true);
}
```

- Итоговый относительный путь: `/api/v1/` + `en` + `/plugin/` = `/api/v1/en/plugin/`;
  абсолютный URL формирует Guzzle через `base_url = anime_db.api.host`.
- `json_decode(..., true)` **без проверки** `json_last_error()` — битый/пустой ответ
  даёт `null` без исключения (см. [BUGS.md](BUGS.md#b4)).
- Ошибка определяется по `Response::isError()` (HTTP 4xx/5xx). Сетевые исключения
  Guzzle не перехватываются — пробрасываются как есть.

### Локали

```php
public function setLocale($locale) {
    $locale = substr($locale, 0, 2);
    if (in_array($locale, $this->locales)) {
        $this->locale = $locale;
        return true;
    }
    return false;
}
```

- Жёсткое усечение до 2 символов → несовместимо с кодами вида `zh-Hans`, `pt-BR`.
- `in_array` нестрогий (без `true` третьим аргументом) — для строк не критично.
- Edge-case: если в `$locales` нет `'en'`, а переданная локаль недопустима, объект
  остаётся на невалидной `'en'`.

### Построение URL сайта

```php
public function getSiteUrl($path) {
    return $this->host.'/'.$this->locale.$path;
}
```

- `http://anime-db.org` + `/` + `en` + `/foo/` = `http://anime-db.org/en/foo/`.
- Хрупко к конечному слэшу в `host` (двойной `//`) и к `$path` без ведущего `/`.

## DI и сервисы

[`AnimeDbApiClientExtension`](../src/DependencyInjection/AnimeDbApiClientExtension.php)
просто грузит два YAML-файла. Нет класса `Configuration`, нет валидации, нет
semantic-конфигурации (`anime_db_api_client: { ... }`).

[`services.yml`](../src/Resources/config/services.yml):

```yaml
services:
    anime_db.api.client:
        class: AnimeDb\Bundle\ApiClientBundle\Service\Client
        arguments:
            - @anime_db.api.client.client
            - %anime_db.site.host%
            - %anime_db.api.prefix%
            - %anime_db.api.version%
            - %anime_db.api.locales%
            - %locale%            # ← скрытая зависимость от глобального параметра

    anime_db.api.client.client:
        class: Guzzle\Http\Client
        arguments: [ %anime_db.api.host% ]
        public: false
```

- Синтаксис `@service` / `%param%` без кавычек — устаревший; в Symfony ≥3.3
  требует `'@...'` / `'%...%'`.
- `%locale%` — внешний параметр; если приложение его не определяет, контейнер
  не скомпилируется. Жёсткая связанность с хост-приложением.

## Тесты

| Тест                                | Покрывает                             |
|-------------------------------------|---------------------------------------|
| `ClientTest::testGetHost`           | `getHost()`                           |
| `ClientTest::testLocale` (dataprov) | `setLocale()`/`getLocale()`, 6 кейсов |
| `ClientTest::testMethods`           | `getPlugins()`, `getPlugin()` — успех |
| `ClientTest::testMethodsFail`       | те же — ветка `RuntimeException`      |
| `ClientTest::testGetSiteUrl`        | `getSiteUrl()` для ru/en              |
| `AnimeDbApiClientExtensionTest`     | `load()` — формально, без ассертов    |

Пробелы: нет теста на битый JSON, на конструктор с недопустимой локалью, на
усечение длинных кодов локали; DI-тест ничего не проверяет (нет assert).

Запуск (в среде с установленными dev-зависимостями):

```bash
composer install --dev
phpunit
```

## Лицензия и заголовки

GPL-3.0. Все PHP-файлы содержат шапку с копирайтом и ссылкой на лицензию —
соответствует требованиям воркспейса.

## Замеченные косметические дефекты

- PHPDoc класса `Client` озаглавлен `Browser` — артефакт copy-paste.
- Нет `.gitattributes` с `export-ignore` → tests/CI попадают в dist-архив пакета.
- `composer.json`: `homepage` и авторские ссылки на `http://` (не TLS).
