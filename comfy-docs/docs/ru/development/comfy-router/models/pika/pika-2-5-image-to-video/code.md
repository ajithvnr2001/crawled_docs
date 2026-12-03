---
url: https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-2-5-image-to-video/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Pika 2.5 Image To Video \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:51.103651+00:00
---

# Использовать Pika 2.5 Image To Video с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-2-5-image-to-video/code/

## На этой странице

Наверх

  * Быстрый старт
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Вход
    * Выход
  * Перед публикацией



Pika

# Использовать Pika 2.5 Image To Video с Comfy Router

Копировать страницуКопировать страницу

Вызов pika/pika-2.5-image-to-video через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `pika/pika-2.5-image-to-video`, предоставляемый Comfy Router от Pika. **Вход:** текст, изображение · **Выход:** видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `pika/pika-2.5-image-to-video` **Эндпоинт:** `POST https://api.comfy.org/v2/models/pika/pika-2.5-image-to-video`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и использует его повторно при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "pika/pika-2.5-image-to-video",
            {
                "duration_s": 5,
                "image": "https://example.invalid/pika/source.png",
                "prompt": "The camera slowly pushes in as the leaves begin to sway",
                "resolution": "720p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и использует его повторно при автоматических повторах.
    const { data } = await comfy.models.run("pika/pika-2.5-image-to-video", {
      duration_s: 5,
      image: "https://example.invalid/pika/source.png",
      prompt: "The camera slowly pushes in as the leaves begin to sway",
      resolution: "720p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pika/pika-2.5-image-to-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_s\": 5, \"image\": \"https://example.invalid/pika/source.png\", \"prompt\": \"The camera slowly pushes in as the leaves begin to sway\", \"resolution\": \"720p\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/pika/pika-2.5-image-to-video/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из текущего процесса или другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и использует его повторно при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "pika/pika-2.5-image-to-video",
                {
                    "duration_s": 5,
                    "image": "https://example.invalid/pika/source.png",
                    "prompt": "The camera slowly pushes in as the leaves begin to sway",
                    "resolution": "720p",
                },
            )
            print("request_id:", handle.request_id)  # с ID модели другому процессу больше ничего не нужно
    
            # Опрашивайте, пока запрос не завершится, выжидая указанный сервером Retry-After.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственная полезная нагрузка провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и использует его повторно при автоматических повторах.
    const handle = await comfy.models.submit("pika/pika-2.5-image-to-video", {
      duration_s: 5,
      image: "https://example.invalid/pika/source.png",
      prompt: "The camera slowly pushes in as the leaves begin to sway",
      resolution: "720p",
    });
    console.log("requestId:", handle.requestId); // с ID модели другому процессу больше ничего не нужно
    
    // Опрашивайте, пока запрос не завершится, выжидая указанный сервером Retry-After.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, который завершился ошибкой или был отменён, будет отклонён здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправить. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/pika/pika-2.5-image-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_s\": 5, \"image\": \"https://example.invalid/pika/source.png\", \"prompt\": \"The camera slowly pushes in as the leaves begin to sway\", \"resolution\": \"720p\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая указанное в каждом ответе количество секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pika/pika-2.5-image-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Забрать. 200 с собственным выводом модели, 202 с телом статуса, пока он всё ещё выполняется.
    curl https://api.comfy.org/v2/models/pika/pika-2.5-image-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

duration_s

integer

по умолчанию:"5"

Длительность видео в секундах.Возможные значения: `5`, `10`

image

string

обязательно

Публичный https-URL исходного изображения, которое нужно анимировать. Субъект задаётся изображением. Простой `http://` отклоняется: Pika загружает URL по запросу, отправленному под ключом Comfy.

negative_prompt

string

Текст, описывающий, чего следует избегать в видео.

prompt

string

Текстовый промпт, задающий движение.

resolution

string

по умолчанию:"\"1080p\""

Разрешение выходного видео.Возможные значения: `720p`, `1080p`

seed

integer

Сид для воспроизводимой генерации. Пропустите его (или отправьте null), чтобы получить случайный сид.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/pika/pika-2.5-image-to-video/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

error

object

Структурированная запись об ошибке от Pika, устанавливается для задачи со статусом `failed`. Router отвечает на задачу со статусом `failed` собственным ответом об ошибке, поэтому тело, которое возвращает Router, её не содержит; поле объявлено, так как является частью документа задачи Pika.

error.code

string

обязательно

Возможные значения: `invalid_input`, `content_moderation`, `provider_error`, `provider_timeout`, `provider_unavailable`, `rate_limited`, `insufficient_balance`, `membership_required`, `cycle_limit_exceeded`, `admission_suspended`, `usage_limit_exceeded`, `timed_out`, `internal`

error.message

string

обязательно

id

string

обязательно

ID задачи в Pika.

model_id

string

Запись каталога Pika, по которой выполнялась задача.

output

object

Медиафайлы завершённой задачи, устанавливаются, когда `status` равен `completed`. `media_type` указывает, в каком поле они находятся: `image` заполняет `images`, `video` заполняет `video`, а `videos` заполняет `videos`.

output.images

object[]

Сгенерированные изображения для модели изображений.

output.images[].content_type

string

MIME-тип файла.

output.images[].height

integer

Высота в пикселях.

output.images[].url

string

URL для скачивания сгенерированного файла.

output.images[].width

integer

Ширина в пикселях.

output.media_type

string

Возможные значения: `image`, `video`, `videos`

output.seed

integer

Сид, который фактически использовала задача видео, если он сообщается.

output.video

object

Один сгенерированный медиафайл.

output.video.content_type

string

MIME-тип файла.

output.video.height

integer

Высота в пикселях.

output.video.url

string

URL для скачивания сгенерированного файла.

output.video.width

integer

Ширина в пикселях.

output.videos

object[]

Сгенерированные видео для доставки нескольких видео.

output.videos[].content_type

string

MIME-тип файла.

output.videos[].height

integer

Высота в пикселях.

output.videos[].url

string

URL для скачивания сгенерированного файла.

output.videos[].width

integer

Ширина в пикселях.

runtime_s

number

Сколько секунд заняла генерация, от отправки до завершения. Значение приблизительное; может быть null.

status

string

обязательно

Состояние жизненного цикла. Тело, которое возвращает Router, всегда содержит `completed`; на задачу со статусом `failed` отвечает ответ об ошибке Router.Возможные значения: `queued`, `running`, `completed`, `failed`

usage

object

Единицы использования, сообщаемые провайдером для задачи. Ключи разрежены: присутствуют только те единицы, которые сообщает задача.

## Примеры

### Вход
    
    
    {
      "duration_s": 5,
      "image": "https://example.invalid/pika/source.png",
      "prompt": "The camera slowly pushes in as the leaves begin to sway",
      "resolution": "720p"
    }
    

### Выход
    
    
    {
      "id": "2d8e4b71-9c05-4f3a-b6d2-81e7a5c09f44",
      "model_id": "pika/pika-2.5/image-to-video",
      "output": {
        "media_type": "video",
        "seed": 42,
        "video": {
          "content_type": "video/mp4",
          "height": 720,
          "url": "https://example.invalid/pika/pika-2.5-image-to-video/generated.mp4",
          "width": 1280
        }
      },
      "status": "completed"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/pika/pika-2-5-image-to-video/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/pika/pika-2-5-image-to-video/code)

[Изображения](https://docs.comfy.org/ru/development/comfy-router/models/openrouter/images/code)[Pika 2.5 Text To Video](https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-2-5-text-to-video/code)
