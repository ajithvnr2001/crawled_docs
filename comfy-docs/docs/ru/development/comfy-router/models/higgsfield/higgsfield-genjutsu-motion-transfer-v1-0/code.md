---
url: https://docs.comfy.org/ru/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Higgsfield Genjutsu Motion Transfer V1.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:42.006217+00:00
---

# Использовать Higgsfield Genjutsu Motion Transfer V1.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code/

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

# Использовать Higgsfield Genjutsu Motion Transfer V1.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов higgsfield/higgsfield-genjutsu-motion-transfer-v1.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `higgsfield/higgsfield-genjutsu-motion-transfer-v1.0`, предоставляемый Comfy Router от Higgsfield. **Вход:** Видео, Изображение, Текст · **Выход:** Видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `higgsfield/higgsfield-genjutsu-motion-transfer-v1.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "higgsfield/higgsfield-genjutsu-motion-transfer-v1.0",
            {
                "image_urls": ["https://cdn.example.com/character.jpg"],
                "prompt": "Keep the camera move and recast the dancer as the character in the reference image",
                "resolution": "720p",
                "video_url": "https://cdn.example.com/source.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("higgsfield/higgsfield-genjutsu-motion-transfer-v1.0", {
      image_urls: ["https://cdn.example.com/character.jpg"],
      prompt: "Keep the camera move and recast the dancer as the character in the reference image",
      resolution: "720p",
      video_url: "https://cdn.example.com/source.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_urls\": [\"https://cdn.example.com/character.jpg\"], \"prompt\": \"Keep the camera move and recast the dancer as the character in the reference image\", \"resolution\": \"720p\", \"video_url\": \"https://cdn.example.com/source.mp4\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "higgsfield/higgsfield-genjutsu-motion-transfer-v1.0",
                {
                    "image_urls": ["https://cdn.example.com/character.jpg"],
                    "prompt": "Keep the camera move and recast the dancer as the character in the reference image",
                    "resolution": "720p",
                    "video_url": "https://cdn.example.com/source.mp4",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("higgsfield/higgsfield-genjutsu-motion-transfer-v1.0", {
      image_urls: ["https://cdn.example.com/character.jpg"],
      prompt: "Keep the camera move and recast the dancer as the character in the reference image",
      resolution: "720p",
      video_url: "https://cdn.example.com/source.mp4",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_urls\": [\"https://cdn.example.com/character.jpg\"], \"prompt\": \"Keep the camera move and recast the dancer as the character in the reference image\", \"resolution\": \"720p\", \"video_url\": \"https://cdn.example.com/source.mp4\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

image_urls

string[]

обязательно

URL от 1 до 8 референсных изображений для персонажей, локации и стиля.

prompt

string

Необязательные указания по замене персонажей.

resolution

string

по умолчанию:"\"720p\""

Разрешение выходного видео: 480p, 720p или 1080p.

video_url

string

обязательно

URL исходного видео, движение, камера и тайминг которого сохраняются. Минимум 4 секунды; более длинное видео обрезается до 30 секунд.

Схема сгенерирована из документа, который Router отдаёт по адресу `GET /v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос достигает провайдера.

### Выходы

cancel_url

string

Абсолютный URL для отмены запроса до начала обработки.

error

string

Описание ошибки, заполняется, когда `status` имеет значение `failed`.

request_id

string

обязательно

Постоянный идентификатор для опроса статуса, отмены и обращения в поддержку.

status

string

обязательно

Текущее состояние запроса.Возможные значения: `queued`, `in_progress`, `nsfw`, `failed`, `completed`, `canceled`

status_url

string

Абсолютный URL для опроса, пока запрос не достигнет конечного состояния.

video

object

Один медиафайл на выходе Higgsfield.

video.url

string

обязательно

URL для скачивания сгенерированного медиафайла.

## Примеры

### Входы
    
    
    {
      "image_urls": [
        "https://cdn.example.com/character.jpg"
      ],
      "prompt": "Keep the camera move and recast the dancer as the character in the reference image",
      "resolution": "720p",
      "video_url": "https://cdn.example.com/source.mp4"
    }
    

### Выходы
    
    
    {
      "cancel_url": "https://api.higgsfield.ai/requests/2e9b7c44-81d3-4f0a-a6e5-3b9d0c71f5a8/cancel",
      "request_id": "2e9b7c44-81d3-4f0a-a6e5-3b9d0c71f5a8",
      "status": "completed",
      "status_url": "https://api.higgsfield.ai/requests/2e9b7c44-81d3-4f0a-a6e5-3b9d0c71f5a8/status",
      "video": {
        "url": "https://example.invalid/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0/generated.mp4"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code)

[Starfish](https://docs.comfy.org/ru/development/comfy-router/models/heygen/starfish/code)[Higgsfield Kling 3.4k](https://docs.comfy.org/ru/development/comfy-router/models/higgsfield/higgsfield-kling-3-4k/code)
