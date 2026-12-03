---
url: https://docs.comfy.org/ru/development/comfy-router/models/pixverse/v3-5/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c V3.5 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:52.152737+00:00
---

# Использовать V3.5 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/pixverse/v3-5/code/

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



Pixverse

# Использовать V3.5 с Comfy Router

Копировать страницуКопировать страницу

Вызов pixverse/v3.5 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `pixverse/v3.5`, предоставляемого Comfy Router от Pixverse. **Вход:** текст · **Выход:** видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `pixverse/v3.5` **Эндпоинт:** `POST https://api.comfy.org/v2/models/pixverse/v3.5`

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
            "pixverse/v3.5",
            {
                "aspect_ratio": "16:9",
                "duration": 5,
                "prompt": "a single red maple leaf falling onto still water",
                "quality": "360p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("pixverse/v3.5", {
      aspect_ratio: "16:9",
      duration: 5,
      prompt: "a single red maple leaf falling onto still water",
      quality: "360p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pixverse/v3.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"prompt\": \"a single red maple leaf falling onto still water\", \"quality\": \"360p\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/pixverse/v3.5/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "pixverse/v3.5",
                {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "prompt": "a single red maple leaf falling onto still water",
                    "quality": "360p",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("pixverse/v3.5", {
      aspect_ratio: "16:9",
      duration: 5,
      prompt: "a single red maple leaf falling onto still water",
      quality: "360p",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/pixverse/v3.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"prompt\": \"a single red maple leaf falling onto still water\", \"quality\": \"360p\"}"
    
    # 2. Опрашивать, пока статус не станет COMPLETED, выдерживая указанное в каждом ответе число секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pixverse/v3.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/pixverse/v3.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

обязательно

Возможные значения: `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `2:3`, `3:2`, `21:9`

duration

integer

обязательно

Диапазон: от `1` до `15`

generate_audio_switch

boolean

по умолчанию:"false"

model

string

Идентификатор модели PixVerse для генерации текста в видео. На маршруте Comfy Router `POST /v2/models/pixverse/{model}` это поле подставляется из пути и может быть опущено.

motion_mode

string

Возможные значения: `normal`, `fast`

negative_prompt

string

prompt

string

обязательно

quality

string

обязательно

Возможные значения: `360p`, `540p`, `720p`, `1080p`

seed

integer

style

string

Возможные значения: `anime`, `3d_animation`, `clay`, `comic`, `cyberpunk`

template_id

integer

water_mark

boolean

Создано по схеме, которую Router отдаёт по адресу `GET /v2/models/pixverse/v3.5/openapi.json`, то есть по тому же документу, с которым он сверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

ErrCode

integer

ErrMsg

string

Resp

object

обязательно

Resp.create_time

string

Resp.credits

integer

Resp.id

integer

Resp.modify_time

string

Resp.negative_prompt

string

Resp.outputHeight

integer

Resp.outputWidth

integer

Resp.prompt

string

Resp.resolution_ratio

integer

Resp.seed

integer

Resp.size

integer

Resp.status

integer

обязательно

Возможные значения: `1`, `5`, `6`, `7`, `8`

Resp.style

string

Resp.url

string

обязательно

## Примеры

### Входы
    
    
    {
      "aspect_ratio": "16:9",
      "duration": 5,
      "prompt": "a single red maple leaf falling onto still water",
      "quality": "360p"
    }
    

### Выходы
    
    
    {
      "ErrCode": 0,
      "ErrMsg": "",
      "Resp": {
        "credits": 1,
        "id": 4242,
        "status": 1,
        "url": "https://example.invalid/pixverse/v6/out.mp4"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/pixverse/v3-5/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/pixverse/v3-5/code)

[Pika Soundtrack](https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-soundtrack/code)[V6 Max](https://docs.comfy.org/ru/development/comfy-router/models/pixverse/v6-max/code)
