---
url: https://docs.comfy.org/ru/development/comfy-router/models/xai/grok-imagine-video-1-5/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Grok Imagine Video 1.5 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:06.779185+00:00
---

# Использовать Grok Imagine Video 1.5 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/xai/grok-imagine-video-1-5/code/

## На этой странице

Наверх

  * Быстрый старт
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Входы
    * Выходы
  * Перед публикацией



xAI

# Использовать Grok Imagine Video 1.5 с Comfy Router

Копировать страницуКопировать страницу

Вызов xai/grok-imagine-video-1.5 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для модели `xai/grok-imagine-video-1.5`, доступной через Comfy Router от xAI. **Вход:** текст, изображение · **Выход:** видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `xai/grok-imagine-video-1.5` **Эндпоинт:** `POST https://api.comfy.org/v2/models/xai/grok-imagine-video-1.5`

  * Дождаться результата

  * Поставить в очередь и забрать результат позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "xai/grok-imagine-video-1.5",
            {
                "duration": 4,
                "prompt": "a single red maple leaf falling onto still water, slow motion",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("xai/grok-imagine-video-1.5", {
      duration: 4,
      prompt: "a single red maple leaf falling onto still water, slow motion",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/xai/grok-imagine-video-1.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 4, \"prompt\": \"a single red maple leaf falling onto still water, slow motion\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/xai/grok-imagine-video-1.5/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "xai/grok-imagine-video-1.5",
                {
                    "duration": 4,
                    "prompt": "a single red maple leaf falling onto still water, slow motion",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("xai/grok-imagine-video-1.5", {
      duration: 4,
      prompt: "a single red maple leaf falling onto still water, slow motion",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/xai/grok-imagine-video-1.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 4, \"prompt\": \"a single red maple leaf falling onto still water, slow motion\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/xai/grok-imagine-video-1.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/xai/grok-imagine-video-1.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"16:9\""

Соотношение сторон сгенерированного видеоВозможные значения: `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `3:2`, `2:3`

duration

integer

по умолчанию:"8"

Длительность видео в секундах. Диапазон [1, 15]. По умолчанию 8.Диапазон: от `1` до `15`

image

object

Объект входного изображения для эндпоинтов xAI

image.type

string

Тип входного изображенияВозможные значения: `image_url`

image.url

string

обязательно

URL входного изображения (публичный URL или data URI с данными в кодировке base64)

model

string

Используемая модель. Поддерживаются: grok-imagine-video (по умолчанию), grok-imagine-video-1.5-preview, grok-imagine-video-1.5, grok-imagine-video-1.5-lite. Устаревший id grok-imagine-video-beta является псевдонимом grok-imagine-video.

output

object

Необязательное место вывода сгенерированного видео

prompt

string

обязательно

Промпт для генерации видео. Не более 4 096 символов.

reference_images

object[]

Одно или несколько референсных изображений, направляющих генерацию видео (режим reference-to-video). Взаимоисключающе с image. Router пересылает только application/json, и ни этот объект, ни XAIImageObject не принимают file_id, поэтому входные изображения на основе файлов на этом маршруте не поддерживаются.

reference_images[].url

string

обязательно

URL референсного изображения. Поддерживаются HTTPS-URL (публичные) или data URL в кодировке base64 (например, data:image/jpeg;base64,…).

resolution

string

Разрешение выходного видео

size

string

Размер выходного видео

user

string

Уникальный идентификатор, представляющий вашего конечного пользователя

Схема сгенерирована из документа, который Router отдаёт по адресу `GET /v2/models/xai/grok-imagine-video-1.5/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос достигает провайдера.

### Выходы

block_reason

string

В этом документе причина никогда не передаётся: непустая причина блокировки означает отказ модерации входных данных, на который Router отвечает ошибкой Comfy Router, а не этим телом ответа. Здесь поле отсутствует, равно null или пусто.

model

string

Модель, использованная для генерации видео

status

string

В этом документе отсутствует или равно `done`. `pending` это тело опроса, который Router ещё не завершил, и оно никогда не возвращается как `200`; Router допускает отсутствие статуса, когда `video.url` заполнен, поэтому вызывающая сторона не должна требовать его.Возможные значения: `done`

usage

object

Информация об использовании для запроса генерации видео

usage.cost_in_usd_ticks

integer

Стоимость этого запроса, выраженная в тиках USD. Один цент США равен 100 000 000 тиков, поэтому один доллар США равен 10 000 000 000 тиков.

video

object

обязательно

Завершённая генерация. Здесь она обязательна, в отличие от документа опроса: терминальный результат без `video.url` возвращается как ошибка Comfy Router, поэтому ответ `200` всегда содержит его.

video.duration

integer

Длительность сгенерированного видео в секундах

video.respect_moderation

boolean

Соблюдает ли видео, сгенерированное моделью, правила модерации

video.url

string

обязательно

Непустое в этом документе. Router сообщает об успехе только когда этот лист заполнен; это переразмещённый URL, подписанный Comfy, описанный выше, или собственный краткоживущий URL xAI, когда переразмещение не удалось выполнить.

## Примеры

### Входы
    
    
    {
      "duration": 4,
      "prompt": "a single red maple leaf falling onto still water, slow motion"
    }
    

### Выходы
    
    
    {
      "model": "grok-imagine-video-1.5",
      "status": "done",
      "usage": {
        "cost_in_usd_ticks": 3500000000
      },
      "video": {
        "duration": 4,
        "respect_moderation": true,
        "url": "https://example.invalid/xai/grok-imagine-video/generated.mp4"
      }
    }
    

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/xai/grok-imagine-video-1-5/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/xai/grok-imagine-video-1-5/code)

[Grok Imagine Video 1.5 Preview](https://docs.comfy.org/ru/development/comfy-router/models/xai/grok-imagine-video-1-5-preview/code)[Grok Imagine Video](https://docs.comfy.org/ru/development/comfy-router/models/xai/grok-imagine-video/code)
