---
url: https://docs.comfy.org/ru/development/comfy-router/models/veed/video-background-removal-green-screen/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Video Background Removal Green Screen \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:01.011979+00:00
---

# Использовать Video Background Removal Green Screen с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/veed/video-background-removal-green-screen/code/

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



Veed

# Использовать Video Background Removal Green Screen с Comfy Router

Копировать страницуКопировать страницу

Вызовите veed/video-background-removal-green-screen через Comfy Router: эндпоинт, структура запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `veed/video-background-removal-green-screen`, предоставляемый Comfy Router от Veed. **Вход:** Видео · **Выход:** Видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов напрямую по HTTP. **ID модели:** `veed/video-background-removal-green-screen` **Эндпоинт:** `POST https://api.comfy.org/v2/models/veed/video-background-removal-green-screen`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и повторно использует его для автоматических повторных попыток.
    with Comfy() as client:
        result = client.models.run(
            "veed/video-background-removal-green-screen",
            {
                "output_codec": "vp9",
                "spill_suppression_strength": 0.8,
                "video_url": "https://static-assets.veed.io/api-examples/green-screen-input.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и повторно использует его для автоматических повторных попыток.
    const { data } = await comfy.models.run("veed/video-background-removal-green-screen", {
      output_codec: "vp9",
      spill_suppression_strength: 0.8,
      video_url: "https://static-assets.veed.io/api-examples/green-screen-input.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/veed/video-background-removal-green-screen \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"output_codec\": \"vp9\", \"spill_suppression_strength\": 0.8, \"video_url\": \"https://static-assets.veed.io/api-examples/green-screen-input.mp4\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/veed/video-background-removal-green-screen/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или другого. Раздел [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и повторно использует его для автоматических повторных попыток.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "veed/video-background-removal-green-screen",
                {
                    "output_codec": "vp9",
                    "spill_suppression_strength": 0.8,
                    "video_url": "https://static-assets.veed.io/api-examples/green-screen-input.mp4",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, ожидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и повторно использует его для автоматических повторных попыток.
    const handle = await comfy.models.submit("veed/video-background-removal-green-screen", {
      output_codec: "vp9",
      spill_suppression_strength: 0.8,
      video_url: "https://static-assets.veed.io/api-examples/green-screen-input.mp4",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, ожидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, будет отклонён здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправьте запрос. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/veed/video-background-removal-green-screen/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"output_codec\": \"vp9\", \"spill_suppression_strength\": 0.8, \"video_url\": \"https://static-assets.veed.io/api-examples/green-screen-input.mp4\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая указанное в каждом ответе число секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veed/video-background-removal-green-screen/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Заберите результат. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/veed/video-background-removal-green-screen/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

output_codec

string

по умолчанию:"\"vp9\""

Кодировка выходного файла: vp9 (один WebM с альфа-каналом) или h264 (RGB-видео и альфа-матка).

spill_suppression_strength

number

по умолчанию:"0.8"

Насколько сильно зелёный оттенок удаляется с объекта.Диапазон: от `0` до `1`

video_url

string

обязательно

Публичный http(s) URL исходного видео, снятого на зелёном экране.

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/veed/video-background-removal-green-screen/openapi.json`, того же документа, по которому он проверяет вызов перед тем, как запрос дойдёт до провайдера.

### Выходы

data

object

data.credits_charged

integer

Кредиты, списанные VEED за задачу. Присутствует, когда задача COMPLETED.

data.credits_estimated

integer

Кредиты, которые VEED оценил до запуска задачи. Присутствует только в ответе на отправку.

data.error

object

Информация об ошибке. Присутствует, когда задача получила статус FAILED.

data.error.code

string

Машиночитаемый код ошибки.

data.error.details

object[]

data.error.message

string

Понятное человеку сообщение об ошибке.

data.job_id

string

ID задачи, используемый для опроса статуса.

data.result

object

Созданные медиафайлы. Присутствует, когда задача COMPLETED. Маршруты для видео возвращают `video`, Clean Audio возвращает `audio`, а Video Background Removal возвращает `files`.

data.result.audio

object

data.result.audio.content_type

string

MIME-тип файла.

data.result.audio.file_name

string

Имя файла.

data.result.audio.file_size

integer

Размер файла в байтах.Формат: `int64`

data.result.audio.url

string

URL, по которому можно скачать файл.

data.result.files

object[]

Результат Video Background Removal. Один WebM с альфа-каналом для `vp9` или RGB-видео и альфа-матка для `h264`.

data.result.files[].content_type

string

MIME-тип файла.

data.result.files[].file_name

string

Имя файла.

data.result.files[].file_size

integer

Размер файла в байтах.Формат: `int64`

data.result.files[].url

string

URL, по которому можно скачать файл.

data.result.video

object

data.result.video.content_type

string

MIME-тип файла.

data.result.video.file_name

string

Имя файла.

data.result.video.file_size

integer

Размер файла в байтах.Формат: `int64`

data.result.video.url

string

URL, по которому можно скачать файл.

data.status

string

Статус задачи: PROCESSING, COMPLETED, FAILED или CANCELLED.

## Примеры

### Входы
    
    
    {
      "output_codec": "vp9",
      "spill_suppression_strength": 0.8,
      "video_url": "https://static-assets.veed.io/api-examples/green-screen-input.mp4"
    }
    

### Выходы
    
    
    {
      "data": {
        "credits_charged": 23,
        "job_id": "2a8065b6-9f4e-4132-bb7f-e99db65726bd",
        "result": {
          "files": [
            {
              "content_type": "application/octet-stream",
              "url": "https://example.invalid/veed/foreground.webm"
            }
          ]
        },
        "status": "COMPLETED"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/veed/video-background-removal-green-screen/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/veed/video-background-removal-green-screen/code)

[Video Background Removal Fast](https://docs.comfy.org/ru/development/comfy-router/models/veed/video-background-removal-fast/code)[Video Background Removal](https://docs.comfy.org/ru/development/comfy-router/models/veed/video-background-removal/code)
