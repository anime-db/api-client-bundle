[![Latest Stable Version](https://poser.pugx.org/anime-db/api-client-bundle/v/stable.png)](https://packagist.org/packages/anime-db/api-client-bundle)
[![Latest Unstable Version](https://poser.pugx.org/anime-db/api-client-bundle/v/unstable.png)](https://packagist.org/packages/anime-db/api-client-bundle)
[![Build Status](https://travis-ci.org/anime-db/api-client-bundle.svg?branch=master)](https://travis-ci.org/anime-db/api-client-bundle)
[![Code Coverage](https://scrutinizer-ci.com/g/anime-db/api-client-bundle/badges/coverage.png?b=master)](https://scrutinizer-ci.com/g/anime-db/api-client-bundle/?branch=master)
[![SensioLabsInsight](https://insight.sensiolabs.com/projects/27ee4d12-92b9-4438-baee-c9d4917199ce/mini.png)](https://insight.sensiolabs.com/projects/27ee4d12-92b9-4438-baee-c9d4917199ce)
[![License](https://poser.pugx.org/anime-db/api-client-bundle/license.png)](https://packagist.org/packages/anime-db/api-client-bundle)


api-client-bundle
=================

API client bundle for Anime DB

## Описание

`anime-db/api-client-bundle` — небольшой бандл для Symfony, предоставляющий
сервис-клиент к REST API сайта [anime-db.org](http://anime-db.org). Через него
desktop-приложение AnimeDB (каталогизатор аниме) получает данные с сайта: список
плагинов и информацию о конкретном плагине, а также строит ссылки на страницы
сайта с учётом текущей локали.

Бандл — это тонкая обёртка над HTTP-клиентом Guzzle: вся содержательная логика
сосредоточена в одном сервисе `Client` (`src/Service/Client.php`).

## Возможности

- `getPlugins()` — список доступных плагинов.
- `getPlugin($vendor, $package)` — данные конкретного плагина.
- `getSiteUrl($path)` — построение абсолютного URL страницы сайта с учётом локали.
- `setLocale()` / `getLocale()` — управление локалью (поддерживаются `en`, `ru`).

## Установка

```bash
composer require anime-db/api-client-bundle
```

Зарегистрируйте бандл в ядре приложения (`app/AppKernel.php`):

```php
$bundles[] = new AnimeDb\Bundle\ApiClientBundle\AnimeDbApiClientBundle();
```

## Использование

```php
$client = $container->get('anime_db.api.client');
$plugins = $client->getPlugins();
$plugin  = $client->getPlugin('vendor', 'package');
$url     = $client->getSiteUrl('/catalog/');
```

## Конфигурация

Параметры по умолчанию (`src/Resources/config/parameters.yml`) можно переопределить
в приложении: хост сайта/API, префикс и версия API, список локалей. Подробнее —
в [docs/PROJECT.md](docs/PROJECT.md).

## Статус

Проект использует устаревший стек (PHP 5.4, Symfony 2.x, Guzzle 3). Результаты
аудита, известные проблемы и рекомендации — в каталоге [docs/](docs/AUDIT.md).

## Лицензия

[GPL-3.0](LICENSE).
