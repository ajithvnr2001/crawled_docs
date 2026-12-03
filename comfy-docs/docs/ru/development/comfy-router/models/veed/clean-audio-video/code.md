---
url: https://docs.comfy.org/ru/development/comfy-router/models/veed/clean-audio-video/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Clean Audio Video \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:00.367518+00:00
---

# Использовать Clean Audio Video с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/veed/clean-audio-video/code/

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

# Использовать Clean Audio Video с Comfy Router

Копировать страницуКопировать страницу

Вызов veed/clean-audio-video через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `veed/clean-audio-video`, предоставляемого Comfy Router от Veed. **Вход:** видео · **Выход:** видео + аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL это тот же вызов через обычный HTTP. **ID модели:** `veed/clean-audio-video` **Эндпоинт:** `POST https://api.comfy.org/v2/models/veed/clean-audio-video`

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
            "veed/clean-audio-video",
            {
                "normalize_loudness": True,
                "strength": 0.874,
                "target_lufs": -19,
                "video_url": "https://static-assets.veed.io/api-examples/clean-audio-video-input.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("veed/clean-audio-video", {
      normalize_loudness: true,
      strength: 0.874,
      target_lufs: -19,
      video_url: "https://static-assets.veed.io/api-examples/clean-audio-video-input.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/veed/clean-audio-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"normalize_loudness\": true, \"strength\": 0.874, \"target_lufs\": -19, \"video_url\": \"https://static-assets.veed.io/api-examples/clean-audio-video-input.mp4\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/veed/clean-audio-video/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "veed/clean-audio-video",
                {
                    "normalize_loudness": True,
                    "strength": 0.874,
                    "target_lufs": -19,
                    "video_url": "https://static-assets.veed.io/api-examples/clean-audio-video-input.mp4",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("veed/clean-audio-video", {
      normalize_loudness: true,
      strength: 0.874,
      target_lufs: -19,
      video_url: "https://static-assets.veed.io/api-examples/clean-audio-video-input.mp4",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/veed/clean-audio-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"normalize_loudness\": true, \"strength\": 0.874, \"target_lufs\": -19, \"video_url\": \"https://static-assets.veed.io/api-examples/clean-audio-video-input.mp4\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veed/clean-audio-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/veed/clean-audio-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

normalize_loudness

boolean

по умолчанию:"true"

Установите false, чтобы сохранить исходную громкость входа.

strength

number

по умолчанию:"0.874"

Насколько сильно удаляется фоновый шум под речью.Диапазон: от `0` до `1`

target_lufs

number

по умолчанию:"-19"

Громкость выходного аудио в LUFS. Игнорируется, если `normalize_loudness` равно false.Диапазон: от `-40` до `-8`

video_url

string

обязательно

Публичный http(s) URL видео для очистки, длительностью до 30 минут.

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/veed/clean-audio-video/openapi.json`: по этому же документу он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

data

object

data.credits_charged

integer

Кредиты, которые VEED списал за задачу. Присутствует, когда задача в статусе COMPLETED.

data.credits_estimated

integer

Кредиты, которые VEED указал до запуска задачи. Присутствует только в ответе на отправку.

data.error

object

Информация об ошибке. Присутствует, когда задача завершилась со статусом FAILED.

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

ID задачи, по которому запрашивается статус.

data.result

object

Созданные медиафайлы. Присутствует, когда задача в статусе COMPLETED. Видео-маршруты возвращают `video`, Clean Audio возвращает `audio`, а Video Background Removal возвращает `files`.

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

Результат Video Background Removal. Один WebM с альфа-каналом для `vp9` либо RGB-видео и альфа-мат для `h264`.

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
      "normalize_loudness": true,
      "strength": 0.874,
      "target_lufs": -19,
      "video_url": "https://static-assets.veed.io/api-examples/clean-audio-video-input.mp4"
    }
    

### Выходы
    
    
    {
      "data": {
        "credits_charged": 31,
        "job_id": "33250068-033e-4aa6-a4b5-a0de6e3bdc95",
        "result": {
          "video": {
            "content_type": "video/mp4",
            "url": "https://example.invalid/veed/video.mp4"
          }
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/veed/clean-audio-video/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/veed/clean-audio-video/code)

[Jev 1.14.0](https://docs.comfy.org/ru/development/comfy-router/models/typesafe/jev-1-14-0/code)[Clean Audio](https://docs.comfy.org/ru/development/comfy-router/models/veed/clean-audio/code)
