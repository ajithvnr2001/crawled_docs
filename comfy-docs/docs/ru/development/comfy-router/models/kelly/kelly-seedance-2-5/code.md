---
url: https://docs.comfy.org/ru/development/comfy-router/models/kelly/kelly-seedance-2-5/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kelly Seedance 2.5 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:44.193578+00:00
---

# Использовать Kelly Seedance 2.5 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kelly/kelly-seedance-2-5/code/

## На этой странице

Наверх

  * Настройка запроса
  * Схема
    * Входы
    * Выходы
  * Перед публикацией



Kelly

# Использовать Kelly Seedance 2.5 с Comfy Router

Копировать страницуКопировать страницу

Вызов kelly/kelly-seedance-2.5 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `kelly/kelly-seedance-2.5`, предоставляемого Comfy Router от Kelly. **Вход:** текст, изображение, видео, аудио · **Выход:** видео + аудио

## Настройка запроса

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Для Python выполните `pip install comfy-sdk`. Для TypeScript выполните `npm install @comfyorg/sdk`. cURL использует необработанный HTTP. **ID модели:** `kelly/kelly-seedance-2.5` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kelly/kelly-seedance-2.5`

Router не опубликовал авторскую схему входов для этой модели, поэтому нет примера запроса, из которого можно было бы сгенерировать фрагмент кода. Router передаёт тело запроса в Kelly без изменений: составьте его по документации API самой Kelly, а затем отправьте с помощью [краткого руководства по Router](https://docs.comfy.org/ru/development/comfy-router/quickstart).

## Схема

### Входы

Router пока не опубликовал авторскую схему входов для этой модели: `GET /v2/models/kelly/kelly-seedance-2.5/openapi.json` возвращает открытый объект с `x-comfy-input-schema-authored: false`. Router передаёт тело запроса в Kelly без изменений, поэтому документация API самой Kelly является авторитетной для полей запроса, и Router не выполняет валидацию входов, специфичную для модели. Валидация провайдера при этом по-прежнему применяется.

### Выходы

_Эта схема не объявляет именованных свойств._

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kelly/kelly-seedance-2-5/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kelly/kelly-seedance-2-5/code)

[Kelly Seedance 2.0](https://docs.comfy.org/ru/development/comfy-router/models/kelly/kelly-seedance-2-0/code)[Kling 3.0 Turbo](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-3-0-turbo/code)
