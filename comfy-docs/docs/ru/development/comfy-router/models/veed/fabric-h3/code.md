---
url: https://docs.comfy.org/ru/development/comfy-router/models/veed/fabric-h3/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Fabric H3 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:01.127948+00:00
---

# Использовать Fabric H3 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/veed/fabric-h3/code/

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

# Использовать Fabric H3 с Comfy Router

Копировать страницуКопировать страницу

Вызов veed/fabric-h3 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `veed/fabric-h3`, предоставляется Comfy Router от Veed. **Вход:** изображение, аудио, текст · **Выход:** видео + аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL представляет собой тот же вызов напрямую по HTTP. **ID модели:** `veed/fabric-h3` **Эндпоинт:** `POST https://api.comfy.org/v2/models/veed/fabric-h3`

  * Дождаться результата

  * Поставить в очередь и получить позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "veed/fabric-h3",
            {
                "audio_url": "https://static-assets.veed.io/api-examples/fabric-input.mp3",
                "image_url": "https://static-assets.veed.io/api-examples/fabric-input.png",
                "prompt": "Speaks warmly to camera. Static camera.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("veed/fabric-h3", {
      audio_url: "https://static-assets.veed.io/api-examples/fabric-input.mp3",
      image_url: "https://static-assets.veed.io/api-examples/fabric-input.png",
      prompt: "Speaks warmly to camera. Static camera.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/veed/fabric-h3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_url\": \"https://static-assets.veed.io/api-examples/fabric-input.mp3\", \"image_url\": \"https://static-assets.veed.io/api-examples/fabric-input.png\", \"prompt\": \"Speaks warmly to camera. Static camera.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/veed/fabric-h3/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. Раздел [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "veed/fabric-h3",
                {
                    "audio_url": "https://static-assets.veed.io/api-examples/fabric-input.mp3",
                    "image_url": "https://static-assets.veed.io/api-examples/fabric-input.png",
                    "prompt": "Speaks warmly to camera. Static camera.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("veed/fabric-h3", {
      audio_url: "https://static-assets.veed.io/api-examples/fabric-input.mp3",
      image_url: "https://static-assets.veed.io/api-examples/fabric-input.png",
      prompt: "Speaks warmly to camera. Static camera.",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/veed/fabric-h3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_url\": \"https://static-assets.veed.io/api-examples/fabric-input.mp3\", \"image_url\": \"https://static-assets.veed.io/api-examples/fabric-input.png\", \"prompt\": \"Speaks warmly to camera. Static camera.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veed/fabric-h3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/veed/fabric-h3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

audio_url

string

обязательно

Публичный URL http(s) речевой дорожки для синхронизации губ. Видео длится столько же, сколько аудио, но не более 14 секунд; для более длинной дорожки VEED завершает задачу с ошибкой `audio_too_long` и ничего не списывает.

image_url

string

обязательно

Публичный URL http(s) изображения для анимации.

prompt

string

Необязательный текст, который задаёт обращение с объектами, эмоции и движение камеры.

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/veed/fabric-h3/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

data

object

data.credits_charged

integer

Кредиты, списанные VEED за задачу. Присутствует, когда задача в статусе COMPLETED.

data.credits_estimated

integer

Кредиты, которые VEED оценил до запуска задачи. Присутствует только в ответе на отправку.

data.error

object

Сведения об ошибке. Присутствует, когда задача завершилась со статусом FAILED.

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

Созданные медиафайлы. Присутствует, когда задача в статусе COMPLETED. Маршруты для видео возвращают `video`, Clean Audio возвращает `audio`, а Video Background Removal возвращает `files`.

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

Результат Video Background Removal. Один WebM с альфа-каналом для `vp9` или RGB-видео и альфа-мат в случае `h264`.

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
      "audio_url": "https://static-assets.veed.io/api-examples/fabric-input.mp3",
      "image_url": "https://static-assets.veed.io/api-examples/fabric-input.png",
      "prompt": "Speaks warmly to camera. Static camera."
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/veed/fabric-h3/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/veed/fabric-h3/code)

[Fabric 1.0](https://docs.comfy.org/ru/development/comfy-router/models/veed/fabric-1-0/code)[Lipsync 2.0](https://docs.comfy.org/ru/development/comfy-router/models/veed/lipsync-2-0/code)
