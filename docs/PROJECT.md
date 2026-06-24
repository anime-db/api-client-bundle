---
tags: [api-client-bundle, project, structure]
created: 2026-06-25
---

# Структура и устройство проекта

Описание того, как организован `anime-db/api-client-bundle` и как он работает.
Технические детали реализации — в [TECHNICAL.md](TECHNICAL.md).

## Назначение

Бандл предоставляет приложению на Symfony готовый сервис-клиент к REST API сайта
[anime-db.org](http://anime-db.org). Через него desktop-приложение AnimeDB
(см. компонент `anime-db` в воркспейсе) получает данные с сайта: список плагинов,
информацию о конкретном плагине, а также строит ссылки на страницы сайта с учётом
локали.

## Дерево файлов

```
api-client-bundle/
├── composer.json                 # метаданные пакета и зависимости
├── composer.lock                 # зафиксированные версии (см. BUGS.md)
├── phpunit.xml                   # конфиг тестов
├── LICENSE                       # GPL-3.0
├── README.md                     # описание (бейджи + 1 строка)
├── .travis.yml                   # CI (Travis, устар.)
├── .scrutinizer.yml              # внешнее покрытие кода
├── .gitignore                    # /vendor/
├── src/
│   ├── AnimeDbApiClientBundle.php # класс бандла (пустой)
│   ├── DependencyInjection/
│   │   └── AnimeDbApiClientExtension.php  # загрузчик конфигов
│   ├── Resources/config/
│   │   ├── parameters.yml         # дефолтные параметры (host, prefix, version, locales)
│   │   └── services.yml           # определение сервисов
│   └── Service/
│       └── Client.php             # ★ основной сервис-клиент
└── tests/
    ├── bootstrap.php
    ├── Service/ClientTest.php
    └── DependencyInjection/AnimeDbApiClientExtensionTest.php
```

## Компоненты и их роли

| Класс / файл                                                                            | Роль                                                                 |
|-----------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| [`AnimeDbApiClientBundle`](../src/AnimeDbApiClientBundle.php)                           | Точка регистрации бандла в ядре Symfony. Без логики.                 |
| [`AnimeDbApiClientExtension`](../src/DependencyInjection/AnimeDbApiClientExtension.php) | DI-расширение: грузит `parameters.yml` и `services.yml` в контейнер. |
| [`Client`](../src/Service/Client.php)                                                   | Сервис-клиент: запросы к API и построение URL.                       |
| [`parameters.yml`](../src/Resources/config/parameters.yml)                              | Дефолты: хосты, префикс, версия API, список локалей.                 |
| [`services.yml`](../src/Resources/config/services.yml)                                  | Сборка `Client` и приватного Guzzle-клиента из параметров.           |

## Публичный API сервиса `Client`

| Метод                          | Назначение                                                   |
|--------------------------------|--------------------------------------------------------------|
| `getHost()`                    | Возвращает хост сайта.                                       |
| `getLocale()`                  | Текущая локаль (2 буквы).                                    |
| `setLocale($locale)`           | Устанавливает локаль, если она в списке доступных; → `bool`. |
| `getPlugins()`                 | `GET /api/v{version}/{locale}/plugin/` — список плагинов.    |
| `getPlugin($vendor, $package)` | `GET .../plugin/{vendor}/{package}/` — данные плагина.       |
| `getSiteUrl($path)`            | Строит абсолютный URL страницы сайта с учётом локали.        |

## Поток данных (запрос к API)

```
Приложение
   │  $client->getPlugins()
   ▼
Client::get('/plugin/')
   │  собирает путь: prefix + '/v' + version + '/' + locale + request
   │  → "/api/v1/en/plugin/"
   ▼
Guzzle\Http\Client  (base_url = anime_db.api.host)
   │  GET http://anime-db.org/api/v1/en/plugin/
   ▼
Ответ → isError()? ─ да ─► RuntimeException
   │ нет
   ▼
json_decode($body, true) → array  ► Приложение
```

## Конфигурация (параметры)

Значения из [`parameters.yml`](../src/Resources/config/parameters.yml), переопределяемы
в приложении-потребителе:

| Параметр               | Дефолт                | Назначение                      |
|------------------------|-----------------------|---------------------------------|
| `anime_db.site.host`   | `http://anime-db.org` | Хост для построения URL страниц |
| `anime_db.api.host`    | `http://anime-db.org` | Базовый URL для Guzzle (API)    |
| `anime_db.api.prefix`  | `/api`                | Префикс пути API                |
| `anime_db.api.version` | `1`                   | Версия API (в путь `/v1/`)      |
| `anime_db.api.locales` | `[en, ru]`            | Список разрешённых локалей      |
| `%locale%` (внешний)   | —                     | Глобальная локаль приложения    |

> Различение `site.host` и `api.host` — **намеренное** и корректное: API-запросы
> идут через Guzzle с базой `api.host`, а `getSiteUrl()`/`getHost()` используют
> `site.host`. По умолчанию совпадают, но могут быть разведены.

## Положение в экосистеме AnimeDB

Это один из компонентов desktop-приложения AnimeDB (каталогизатор аниме). Бандл —
клиентская сторона; серверный API живёт на самом сайте anime-db.org. Соседние
компоненты воркспейса: `anime-db` (ядро), `app-bundle`, `catalog-bundle`.
