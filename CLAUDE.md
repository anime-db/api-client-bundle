# CLAUDE.md — anime-db/api-client-bundle

Инструкция для агентов Claude Code по работе с этим компонентом. Полный аудит —
в [`docs/`](docs/AUDIT.md).

## Что это

Маленький Symfony-бандл (~210 строк PHP) — клиент к REST API сайта
[anime-db.org](http://anime-db.org). Один содержательный сервис —
[`Client`](src/Service/Client.php). Часть desktop-приложения AnimeDB.

Это **клон внешнего репозитория** (`git@github.com:anime-db/api-client-bundle.git`)
внутри воркспейса. Работа над задачами компонента ведётся прямо здесь (flow
реализации задач воркспейса) — см. корневой
[`../../CLAUDE.md`](../../CLAUDE.md) воркспейса.

## Документация-индекс

- [docs/AUDIT.md](docs/AUDIT.md) — сводка аудита, вердикт, метрики
- [docs/PROJECT.md](docs/PROJECT.md) — структура, компоненты, поток данных, конфиг
- [docs/TECHNICAL.md](docs/TECHNICAL.md) — стек, разбор `Client`, DI, тесты
- [docs/BUGS.md](docs/BUGS.md) — дефекты с приоритетами (B1–B11)
- [docs/RECOMMENDATIONS.md](docs/RECOMMENDATIONS.md) — улучшения и безопасность
- [README.md](README.md) — описание для людей

## Agent docs (.claude-docs/)

Углублённая база знаний для агентов (читать по необходимости из
[.claude-docs/index.md](.claude-docs/index.md)):

| Файл                                                 | Когда читать                                                |
|------------------------------------------------------|-------------------------------------------------------------|
| [.claude-docs/index.md](.claude-docs/index.md)       | Таблица маршрутизации — начни отсюда, если не уверен        |
| [.claude-docs/gotchas.md](.claude-docs/gotchas.md)   | Перед правкой кода — нетривиальные ловушки и «так задумано» |
| [.claude-docs/glossary.md](.claude-docs/glossary.md) | Встретил непонятное имя/сервис-id/аббревиатуру              |
| [.claude-docs/context.md](.claude-docs/context.md)   | Кто вызывает сервис, модель угроз, статус легаси-решений    |

## Структура

```
src/
├── AnimeDbApiClientBundle.php             # класс бандла (пустой)
├── DependencyInjection/AnimeDbApiClientExtension.php  # грузит yml-конфиги
├── Resources/config/{parameters,services}.yml
└── Service/Client.php                     # ★ основной сервис-клиент
tests/                                     # PHPUnit (старый стиль)
```

## Команды

```bash
composer install --dev   # установить зависимости
phpunit                  # прогнать тесты (нужны dev-зависимости)
```

## Ключевые факты (gotchas)

- **Стек полностью EOL**: PHP 5.4, Symfony 2.3/2.6, Guzzle 3, PHPUnit <6. Не
  обновлять «на месте» без согласования — это сломает совместимость с приложением.
- **`composer.lock` залочен на `guzzle/guzzle: dev-master`** + `minimum-stability:
  dev` без `prefer-stable` → сборка невоспроизводима ([BUGS.md#B1](docs/BUGS.md)).
- **Два разных хоста намеренно**: `anime_db.api.host` (база Guzzle для API) и
  `anime_db.site.host` (для `getHost()`/`getSiteUrl()`). По дефолту совпадают.
- **Сервис требует внешний параметр `%locale%`** от хост-приложения
  ([BUGS.md#B6](docs/BUGS.md)).
- **`setLocale()` режет локаль до 2 символов** и молча откатывается на `'en'` при
  недопустимом значении.
- PHPDoc класса `Client` ошибочно озаглавлен «Browser» (copy-paste).

## Границы

### MUST
- Документация — на русском; шапка GPL-3.0 в каждом PHP-файле.
- Таблицы в md выровнены пробелами (`|` совпадают по вертикали).
- Изменения кода сопровождать обновлением тестов и пакета `docs/`.

### MUST NOT
- Не коммитить/пушить без явного запроса пользователя.
- Не «модернизировать» стек спонтанно — миграция Guzzle 3→7 / Symfony 2→7 это
  отдельная согласованная задача (план в [RECOMMENDATIONS.md](docs/RECOMMENDATIONS.md#миграция-стека)).
