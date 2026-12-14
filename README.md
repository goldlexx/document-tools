<div align="center">

# DOCUMENTS · публикация PDF-инструментов

**Репозиторий конфигурации GitHub Actions для сборки и публикации DOCUMENTS из основного проекта Goldlexx Tools.**

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Deployment-2088FF?logo=githubactions&logoColor=white)
![Source](https://img.shields.io/badge/Source-goldlexx%2Fgoldlexx--tools-181717?logo=github)

[DOCUMENTS](https://docs.goldlexx.ru/) · [Основной исходный код](https://github.com/goldlexx/goldlexx-tools)

</div>

## Назначение

Репозиторий содержит workflow публикации документного направления Goldlexx Tools. Исходный код интерфейса, PDF-операций, движков и тестов находится в [goldlexx/goldlexx-tools](https://github.com/goldlexx/goldlexx-tools).

Публикационный процесс собирает отдельный артефакт DOCUMENTS и размещает его на домене [docs.goldlexx.ru](https://docs.goldlexx.ru/).

## Как работает публикация

1. Запуск workflow через **Actions → Deploy DOCUMENTS to GitHub Pages**.
2. Передача полного 40-символьного SHA исходного коммита из `goldlexx/goldlexx-tools`.
3. Проверка формата SHA и обязательный контроль успешных `CI` и `Fast feedback` на этом же коммите.
4. Проверка совпадения checkout-коммита, origin `https://docs.goldlexx.ru` и корневого base path GitHub Pages.
5. Установка Node.js 24 и зависимостей исходного проекта.
6. Сборка направления DOCUMENTS и подготовка лицензионных материалов.
7. Проверка release-артефакта и публикация через GitHub Pages.
8. Постпубликационная проверка RU/EN, PDF-инструмента, canonical, sitemap, robots.txt, Service Worker и точного source SHA.

Workflow находится в [`.github/workflows/pages.yml`](.github/workflows/pages.yml).

## Важные ограничения

- В этом репозитории нет исходников приложения.
- Изменения функций и интерфейса вносятся в `goldlexx/goldlexx-tools`.
- Для публикации указывается конкретный commit SHA после проверки CI.
- Workflow проверяет соответствие домена и корневого пути GitHub Pages.
- Секреты и пользовательские PDF в репозиторий не помещаются.

## Статус

DOCUMENTS публикуется на отдельном домене, но использует ту же проверенную кодовую базу, что и основной портал и PHOTO.

Последний подготовленный источник: `465dccfb9eb11930df9a2d212f8bcbfc155daad4`.
- [CI исходного коммита](https://github.com/goldlexx/goldlexx-tools/actions/runs/49312007109) — PASS.
- [Fast feedback исходного коммита](https://github.com/goldlexx/goldlexx-tools/actions/runs/49312007112) — PASS.
- Перед каждым deployment workflow повторно проверяет оба результата для переданного SHA.
- После публикации отдельный job проверяет ключевые публичные маршруты и соответствие build-info точному SHA.
