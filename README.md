# Привет, я Артём

Пишу бэкенд на Python и FastAPI, интерфейсы делаю на React и TypeScript. Сейчас больше всего времени уходит на Jevio Sentinel.

[Telegram](https://t.me/xVerdy1337) · [Почта](mailto:artgrach86@gmail.com)

## [Jevio Sentinel](https://github.com/xVerdy1337/jevio-sentinel)

Когда падает контейнер, хочется сразу увидеть, что происходило на сервере за несколько минут до сбоя. Для этого я собрал в одной панели графики нагрузки, события Docker и логи.

Агент на Go собирает данные с Linux-серверов. API на FastAPI сохраняет инциденты в PostgreSQL. Отдельно разобрался с потерей уведомлений в Redis — [обработчик](https://github.com/xVerdy1337/jevio-sentinel/blob/main/apps/worker/sentinel_worker/main.py) находит пропущенные задания в базе.

**[Открыть демо без регистрации](https://xverdy1337.github.io/jevio-sentinel/)** · [Исходный код](https://github.com/xVerdy1337/jevio-sentinel) · [Тесты API](https://github.com/xVerdy1337/jevio-sentinel/tree/main/apps/api/tests)

[![Панель Sentinel с графиком нагрузки и активными инцидентами](./sentinel.png)](https://xverdy1337.github.io/jevio-sentinel/)

## Ещё два проекта

**[Jevio Unblocker](https://github.com/xVerdy1337/tg-proxy-android)** — Android-приложение на Kotlin. Локальный прокси для Telegram и VPN для других приложений можно включать независимо. [Релизы для Android](https://github.com/xVerdy1337/tg-proxy-android/releases/latest)

**[Tacet](https://github.com/xVerdy1337/Tacet-releases)** — музыкальный плеер для Windows с библиотекой, текстами песен и эквалайзером. Публикую [сборки и обновления](https://github.com/xVerdy1337/Tacet-releases/releases/latest), исходники закрыты.
