---
url: https://docs.comfy.org/ru/development/comfy-router/models/higgsfield/higgsfield-kling-3-pro/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Higgsfield Kling 3 Pro \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:42.624600+00:00
---

# Использовать Higgsfield Kling 3 Pro с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/higgsfield/higgsfield-kling-3-pro/code/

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



Higgsfield

# Использовать Higgsfield Kling 3 Pro с Comfy Router

Копировать страницуКопировать страницу

Вызов higgsfield/higgsfield-kling-3-pro через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `higgsfield/higgsfield-kling-3-pro`, предоставляемый Comfy Router от Higgsfield. **Вход:** текст · **Выход:** видео + аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Примеры для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); пример cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `higgsfield/higgsfield-kling-3-pro` **Эндпоинт:** `POST https://api.comfy.org/v2/models/higgsfield/higgsfield-kling-3-pro`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "higgsfield/higgsfield-kling-3-pro",
            {
                "aspect_ratio": "16:9",
                "cfg_scale": 0.5,
                "duration": 5,
                "prompt": "A cinematic glass pavilion in a misty pine forest at sunrise",
                "sound": "on",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("higgsfield/higgsfield-kling-3-pro", {
      aspect_ratio: "16:9",
      cfg_scale: 0.5,
      duration: 5,
      prompt: "A cinematic glass pavilion in a misty pine forest at sunrise",
      sound: "on",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/higgsfield/higgsfield-kling-3-pro \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"cfg_scale\": 0.5, \"duration\": 5, \"prompt\": \"A cinematic glass pavilion in a misty pine forest at sunrise\", \"sound\": \"on\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/higgsfield/higgsfield-kling-3-pro/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, как только он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "higgsfield/higgsfield-kling-3-pro",
                {
                    "aspect_ratio": "16:9",
                    "cfg_scale": 0.5,
                    "duration": 5,
                    "prompt": "A cinematic glass pavilion in a misty pine forest at sunrise",
                    "sound": "on",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("higgsfield/higgsfield-kling-3-pro", {
      aspect_ratio: "16:9",
      cfg_scale: 0.5,
      duration: 5,
      prompt: "A cinematic glass pavilion in a misty pine forest at sunrise",
      sound: "on",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправить. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/higgsfield/higgsfield-kling-3-pro/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"cfg_scale\": 0.5, \"duration\": 5, \"prompt\": \"A cinematic glass pavilion in a misty pine forest at sunrise\", \"sound\": \"on\"}"
    
    # 2. Опрашивать, пока статус не станет COMPLETED, выдерживая количество секунд Retry-After, указанное в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/higgsfield/higgsfield-kling-3-pro/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Забрать. 200 с исходным выводом модели, 202 с телом статуса, пока он ещё выполняется.
    curl https://api.comfy.org/v2/models/higgsfield/higgsfield-kling-3-pro/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"16:9\""

Соотношение сторон выходного видео.Возможные значения: `16:9`, `9:16`, `1:1`

cfg_scale

number

по умолчанию:"0.5"

Насколько строго генерация следует промпту. Higgsfield документирует диапазон 0-1 с шагом 0.01, но здесь объявлена только граница 0-1: `multipleOf: 0.01` вычислялся бы в двоичной плавающей точке и отклонял бы обычные значения, например 0.3, поэтому более мелкое значение ПРИНИМАЕТСЯ и передаётся дальше, а не отклоняется, так же как `prompt` оговаривает свой необъявленный потолок длины.Диапазон: от `0` до `1`

duration

integer

по умолчанию:"5"

Длительность выходного видео в секундах. Поддерживаемый диапазон: 3-15.Диапазон: от `3` до `15`

elements

string[]

Переиспользуемые идентификаторы элементов Kling для согласованности субъекта между генерациями.

multi_prompt

object[]

Упорядоченные определения кадров, используются, когда `multi_shots` имеет значение true. От 1 до 6 кадров; длительности отдельных кадров ограничены общей длительностью самой задачи, что здесь выразить нельзя.

multi_prompt[].duration

integer

Длительность этого кадра в секундах, 1-15. Сумма по всем кадрам не должна превышать общую длительность задачи, что JSON Schema выразить не может; это проверяет Higgsfield.Диапазон: от `1` до `15`

multi_prompt[].prompt

string

Промпт для этого кадра. Higgsfield документирует потолок в 512 символов.

multi_shots

boolean

по умолчанию:"false"

Включить последовательность из нескольких кадров. Если true, `multi_prompt` содержит определения отдельных кадров.

prompt

string

Промпт, описывающий желаемый результат. Higgsfield документирует, что Kling использует только первые 2,500 символов и обрезает всё сверх этого, поэтому maxLength не объявлен: более длинное тело запроса принимается, а не отклоняется.

sound

string

по умолчанию:"\"on\""

Включить или отключить сгенерированный звук.Возможные значения: `on`, `off`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/higgsfield/higgsfield-kling-3-pro/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос достигнет провайдера.

### Выходы

cancel_url

string

Абсолютный URL для отмены запроса до начала обработки.

error

string

Детали сбоя, заполняется, когда `status` имеет значение `failed`.

request_id

string

обязательно

Стабильный идентификатор для опроса, отмены и обращения в поддержку.

status

string

обязательно

Текущее состояние запроса.Возможные значения: `queued`, `in_progress`, `nsfw`, `failed`, `completed`, `canceled`

status_url

string

Абсолютный URL для опроса, пока запрос не достигнет терминального состояния.

video

object

Один медиа-выход Higgsfield.

video.url

string

обязательно

URL для скачивания сгенерированного медиа.

## Примеры

### Входы
    
    
    {
      "aspect_ratio": "16:9",
      "cfg_scale": 0.5,
      "duration": 5,
      "prompt": "A cinematic glass pavilion in a misty pine forest at sunrise",
      "sound": "on"
    }
    

### Выходы
    
    
    {
      "cancel_url": "https://api.higgsfield.ai/requests/d7e6c0f3-6699-4f6c-bb45-2ad7fd9158ff/cancel",
      "request_id": "d7e6c0f3-6699-4f6c-bb45-2ad7fd9158ff",
      "status": "completed",
      "status_url": "https://api.higgsfield.ai/requests/d7e6c0f3-6699-4f6c-bb45-2ad7fd9158ff/status",
      "video": {
        "url": "https://example.invalid/higgsfield/higgsfield-kling-3-pro/generated.mp4"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/higgsfield/higgsfield-kling-3-pro/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/higgsfield/higgsfield-kling-3-pro/code)

[Higgsfield Kling 3.4k](https://docs.comfy.org/ru/development/comfy-router/models/higgsfield/higgsfield-kling-3-4k/code)[Ideogram 4.5](https://docs.comfy.org/ru/development/comfy-router/models/ideogram/ideogram-4-5/code)
