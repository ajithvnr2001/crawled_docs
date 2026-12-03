---
url: https://docs.comfy.org/ru/development/comfyui-server/comms_overview/
title: \u041e\u0431\u0437\u043e\u0440 \u0441\u0435\u0440\u0432\u0435\u0440\u0430 ComfyUI: REST \u0438 WebSocket API - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:07.966765+00:00
---

# Обзор сервера ComfyUI: REST и WebSocket API - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfyui-server/comms_overview/

## На этой странице

Наверх

  * Запустить сервер
  * Ключевые страницы в этом разделе
  * Использовать партнёрские узлы
  * Как работает сервер



Server API для собственного хостинга

# Обзор сервера ComfyUI: REST и WebSocket API

Копировать страницуКопировать страницу

Запустите ComfyUI как headless HTTP-сервер: отправляйте рабочие процессы, загружайте файлы, скачивайте выходы и отслеживайте прогресс по REST и WebSocket API.

Копировать страницуКопировать страницу

По умолчанию ComfyUI работает на вашей машине как HTTP-сервер. К нему можно обращаться программно, чтобы отправлять рабочие процессы, загружать файлы, скачивать выходы и отслеживать прогресс, не открывая браузер.

## Запустить сервер

При запуске ComfyUI автоматически запускается HTTP-сервер по адресу `http://127.0.0.1:8188`. Чтобы запустить ComfyUI как сервер без графического интерфейса (без браузера):
    
    
    # Запуск без открытия браузера
    python main.py --disable-auto-launch
    
    
    
    # Указать пользовательский порт
    python main.py --port 8288
    
    
    
    # Прослушивать все сетевые интерфейсы (для удалённого доступа)
    python main.py --listen 0.0.0.0
    

Полный список флагов запуска можно получить, выполнив `python main.py --help`, или см. [Справочник по флагам запуска](https://docs.comfy.org/ru/development/comfyui-server/startup-flags).

## Ключевые страницы в этом разделе

## Флаги запуска

Полный справочник по всем аргументам командной строки main.py.

## Маршруты API

Доступные HTTP-эндпоинты для отправки рабочих процессов, загрузки файлов и запроса статуса.

## Примеры API

Примеры кода для вызова API: HTTP-only, WebSocket + History и SaveImageWebsocket.

## Сообщения сервера

Типы сообщений WebSocket, которые сервер отправляет клиенту во время выполнения.

## Инверсия модели выполнения

Расширенный: инвертировать выполнение для пользовательских потоков управления.

## Использовать партнёрские узлы

Если ваш рабочий процесс содержит платные партнёрские узлы, вы можете указать свой API-ключ в payload. Подробности приведены в руководстве [Partner Node API Integration](https://docs.comfy.org/ru/development/comfyui-server/api-key-integration).

* * *

## Как работает сервер

Сервер Comfy работает на основе [фреймворка aiohttp](https://docs.aiohttp.org/), который, в свою очередь, использует [asyncio](https://pypi.org/project/asyncio/). Сообщения от сервера клиенту отправляются через сообщения сокета с помощью метода `send_sync` сервера, который является экземпляром `PromptServer` (определён в `server.py`). Они обрабатываются обработчиком событий сокета, зарегистрированным в `api.js`. См. [сообщения](https://docs.comfy.org/ru/development/comfyui-server/comms_messages). Сообщения от клиента серверу отправляются методом `api.fetchApi()`, определённым в `api.js`, и обрабатываются HTTP-маршрутами, определёнными сервером. См. [маршруты](https://docs.comfy.org/ru/development/comfyui-server/comms_routes).

Клиент отправляет весь рабочий процесс (вместе со значениями виджетов и всем остальным), когда вы ставите запрос в очередь. Сервер не получает никаких изменений, которые вы вносите после отправки запроса в очередь. Если вы хотите изменить поведение сервера во время выполнения, вам понадобятся маршруты.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfyui-server/comms_overview.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfyui-server/comms_overview)

[Варианты хостинга](https://docs.comfy.org/ru/development/deploy/self-hosting)[Примеры API](https://docs.comfy.org/ru/development/comfyui-server/api-examples)
