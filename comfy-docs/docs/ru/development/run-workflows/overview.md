---
url: https://docs.comfy.org/ru/development/run-workflows/overview/
title: \u0417\u0430\u043f\u0443\u0441\u043a \u0440\u0430\u0431\u043e\u0447\u0438\u0445 \u043f\u0440\u043e\u0446\u0435\u0441\u0441\u043e\u0432 ComfyUI: SDK \u0438 \u0441\u0435\u0440\u0432\u0435\u0440\u043d\u044b\u0435 API - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:08.844507+00:00
---

# Запуск рабочих процессов ComfyUI: SDK и серверные API - ComfyUI

> Source: https://docs.comfy.org/ru/development/run-workflows/overview/

## На этой странице

Наверх

  * Начните здесь: Comfy SDKs
  * Что с чем работает
  * Какой API использовать?
  * Начало работы
  * Предварительные требования



Запуск рабочих процессов

# Запуск рабочих процессов ComfyUI: SDK и серверные API

Копировать страницуКопировать страницу

Каким клиентом запускать рабочие процессы ComfyUI: Python и TypeScript SDK или прямой server API, и что каждый покрывает при развёртывании.

Копировать страницуКопировать страницу

После того как ComfyUI [развернут](https://docs.comfy.org/ru/development/deploy/overview), ваше приложение запускает на нём рабочие процессы: отправляет рабочий процесс, ожидает выполнения и скачивает выходы. На этой странице описано, какой клиент использовать для каждого варианта развёртывания.

## Начните здесь: Comfy SDKs

Для новой интеграции используйте официальные **Comfy SDKs** (Python и TypeScript) и [Comfy API v2](https://docs.comfy.org/ru/api-reference/v2/overview), к которому они обращаются. Один и тот же код работает с каждой целью развёртывания; меняется только базовый URL.

## Comfy SDKs

Установите SDK, чтобы отправлять рабочие процессы и скачивать выходы с помощью Python или TypeScript.

## Что с чем работает

Развёртывание| Comfy SDKs / API v2| Примечания  
---|---|---  
**Развёртывание Comfy API**|  Да| Укажите в `COMFY_BASE_URL` адрес `https://<deployment>.run.comfy.app` и передайте свой API-ключ  
**Comfy Cloud**|  Да| Базовый URL по умолчанию. Требует API-ключ и платную подписку  
**Собственный хостинг**|  Да, через [API Proxy](https://docs.comfy.org/ru/development/comfyui-server/api-proxy)| Небольшой сервис рядом с ComfyUI предоставляет API v2  
  
Инстансы на собственном хостинге могут также вовсе обойтись без SDK и использовать напрямую [ComfyUI Server API](https://docs.comfy.org/ru/development/comfyui-server/comms_overview) (REST + WebSocket). Он открывает весь локальный функционал, включая очередь и информацию о нодах, но совместимость между релизами не гарантируется.

## Какой API использовать?

| Comfy API v2 + SDK| v1 Cloud API| ComfyUI Server API  
---|---|---|---  
**Где работает**|  Развёртывания Comfy API, Comfy Cloud или собственный сервер через API Proxy| Только Comfy Cloud| Только при самостоятельном размещении  
**Совместимость**|  Версионирование, в пределах v2 только добавляющие изменения| Устаревший, может меняться без предупреждения| Гарантий совместимости между релизами нет  
**Аутентификация**| `Authorization: Bearer` в Comfy Cloud и развёртываниях Comfy API. Самостоятельное размещение: по умолчанию без аутентификации, опционально статический bearer-токен| Заголовок `X-API-Key` (аккаунт Comfy Cloud)| Нет (локально) или API-ключ для Партнёрских узлов  
**Официальные клиенты**|  SDK для Python и TypeScript| Нет, вызовы по HTTP| Нет, вызовы по HTTP  
**Протокол**|  REST + SSE| REST + WebSocket| REST + WebSocket  
**Область применения**|  Запуск рабочего процесса и получение результатов| Полный функционал Cloud, включая модели и аккаунт| Полный локальный функционал, включая очередь и информацию об узлах  
**Лучше всего подходит для**|  Новых интеграций, которые должны продолжать работать| Существующих интеграций и функций Cloud, которые v2 пока не покрывает| Полного контроля и собственных инструментов для своего экземпляра  
  
Все они принимают один и тот же формат рабочего процесса ([формат API](https://docs.comfy.org/ru/development/api-development/workflow-api-format)), поэтому вы можете разрабатывать и тестировать рабочие процессы локально и без изменений переносить их в другое развёртывание.

## Начало работы

## Comfy SDKs

Запускайте рабочие процессы из Python или TypeScript для любой цели развёртывания.

## API-прокси для собственного хостинга

Разместите API v2 перед своим ComfyUI, чтобы SDK могли к нему обращаться.

## Формат API рабочего процесса

Экспортируйте рабочие процессы в формате JSON, который принимают API.

## API сервера ComfyUI

Необработанный REST- и WebSocket-API собственного экземпляра.

## Предварительные требования

  * [API-ключ](https://docs.comfy.org/ru/development/api-development/getting-an-api-key) для всего, что связано с Comfy Cloud, развёртыванием Comfy API или партнёрскими узлами. Чисто локальному ComfyUI он не нужен.
  * Рабочий процесс, экспортированный в [формате API](https://docs.comfy.org/ru/development/api-development/workflow-api-format).



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/run-workflows/overview.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/run-workflows/overview)

[Интеграция API-ключа](https://docs.comfy.org/ru/development/comfyui-server/api-key-integration)[Первый рабочий процесс](https://docs.comfy.org/ru/development/api-development/quickstart)
