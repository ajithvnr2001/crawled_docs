---
url: https://docs.comfy.org/ru/development/comfy-router/models/veed/video-background-removal-fast/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Video Background Removal Fast \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:01.966463+00:00
---

# Использовать Video Background Removal Fast с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/veed/video-background-removal-fast/code/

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

# Использовать Video Background Removal Fast с Comfy Router

Копировать страницуКопировать страницу

Вызов veed/video-background-removal-fast через Comfy Router: эндпоинт, форма запроса и ответ, возвращаемый Router.

Копировать страницуКопировать страницу

Справочник по API для `veed/video-background-removal-fast`, предоставляемый Comfy Router от Veed. **Вход:** Видео · **Выход:** Видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Во фрагментах Python и TypeScript используются Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `veed/video-background-removal-fast` **Эндпоинт:** `POST https://api.comfy.org/v2/models/veed/video-background-removal-fast`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "veed/video-background-removal-fast",
            {
                "output_codec": "vp9",
                "refine_foreground_edges": True,
                "subject_is_person": True,
                "video_url": "https://static-assets.veed.io/api-examples/bg-v2v-input.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("veed/video-background-removal-fast", {
      output_codec: "vp9",
      refine_foreground_edges: true,
      subject_is_person: true,
      video_url: "https://static-assets.veed.io/api-examples/bg-v2v-input.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/veed/video-background-removal-fast \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"output_codec\": \"vp9\", \"refine_foreground_edges\": true, \"subject_is_person\": true, \"video_url\": \"https://static-assets.veed.io/api-examples/bg-v2v-input.mp4\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/veed/video-background-removal-fast/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка из очереди](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "veed/video-background-removal-fast",
                {
                    "output_codec": "vp9",
                    "refine_foreground_edges": True,
                    "subject_is_person": True,
                    "video_url": "https://static-assets.veed.io/api-examples/bg-v2v-input.mp4",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("veed/video-background-removal-fast", {
      output_codec: "vp9",
      refine_foreground_edges: true,
      subject_is_person: true,
      video_url: "https://static-assets.veed.io/api-examples/bg-v2v-input.mp4",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправьте. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/veed/video-background-removal-fast/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"output_codec\": \"vp9\", \"refine_foreground_edges\": true, \"subject_is_person\": true, \"video_url\": \"https://static-assets.veed.io/api-examples/bg-v2v-input.mp4\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veed/video-background-removal-fast/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Заберите результат. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/veed/video-background-removal-fast/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

output_codec

string

по умолчанию:"\"vp9\""

Кодирование выходного файла: vp9 (один WebM с альфа-каналом) или h264 (RGB-видео и альфа-матка).

refine_foreground_edges

boolean

по умолчанию:"true"

Улучшает качество рёбер объекта.

subject_is_person

boolean

по умолчанию:"true"

Установите false, если субъект не является человеком.

video_url

string

обязательно

Публичный http(s) URL исходного видео.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/veed/video-background-removal-fast/openapi.json`. По этому же документу проверяется вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

data

object

data.credits_charged

integer

Кредиты, которые VEED списал за задачу. Присутствует, когда задача находится в состоянии COMPLETED.

data.credits_estimated

integer

Кредиты, которые VEED оценил до запуска задачи. Присутствует только в ответе на отправку.

data.error

object

Информация об ошибке. Присутствует, когда задача завершилась с ошибкой (FAILED).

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

Созданные медиафайлы. Присутствует, когда задача находится в состоянии COMPLETED. Видеомаршруты возвращают `video`, Clean Audio возвращает `audio`, а Video Background Removal возвращает `files`.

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

Результат Video Background Removal. Один WebM с альфа-каналом для `vp9` либо RGB-видео и альфа-матка для `h264`.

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
      "refine_foreground_edges": true,
      "subject_is_person": true,
      "video_url": "https://static-assets.veed.io/api-examples/bg-v2v-input.mp4"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/veed/video-background-removal-fast/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/veed/video-background-removal-fast/code)

[Lipsync 2.0](https://docs.comfy.org/ru/development/comfy-router/models/veed/lipsync-2-0/code)[Video Background Removal Green Screen](https://docs.comfy.org/ru/development/comfy-router/models/veed/video-background-removal-green-screen/code)
