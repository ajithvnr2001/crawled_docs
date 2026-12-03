---
url: https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-2-5-text-to-video/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Pika 2.5 Text To Video \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:51.249988+00:00
---

# Использовать Pika 2.5 Text To Video с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-2-5-text-to-video/code/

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

# Использовать Pika 2.5 Text To Video с Comfy Router

Копировать страницуКопировать страницу

Вызов pika/pika-2.5-text-to-video через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `pika/pika-2.5-text-to-video`, предоставляемый Comfy Router от Pika. **Вход:** Текст · **Выход:** Видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. В примерах на Python и TypeScript используются SDK Comfy (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); пример cURL это тот же вызов по чистому HTTP. **ID модели:** `pika/pika-2.5-text-to-video` **Эндпоинт:** `POST https://api.comfy.org/v2/models/pika/pika-2.5-text-to-video`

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
            "pika/pika-2.5-text-to-video",
            {
                "duration_s": 5,
                "prompt": "A paper boat drifting down a rain-soaked city street at dusk",
                "resolution": "720p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("pika/pika-2.5-text-to-video", {
      duration_s: 5,
      prompt: "A paper boat drifting down a rain-soaked city street at dusk",
      resolution: "720p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pika/pika-2.5-text-to-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_s\": 5, \"prompt\": \"A paper boat drifting down a rain-soaked city street at dusk\", \"resolution\": \"720p\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/pika/pika-2.5-text-to-video/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "pika/pika-2.5-text-to-video",
                {
                    "duration_s": 5,
                    "prompt": "A paper boat drifting down a rain-soaked city street at dusk",
                    "resolution": "720p",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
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
    const handle = await comfy.models.submit("pika/pika-2.5-text-to-video", {
      duration_s: 5,
      prompt: "A paper boat drifting down a rain-soaked city street at dusk",
      resolution: "720p",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/pika/pika-2.5-text-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_s\": 5, \"prompt\": \"A paper boat drifting down a rain-soaked city street at dusk\", \"resolution\": \"720p\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая указанные в каждом ответе секунды Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pika/pika-2.5-text-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/pika/pika-2.5-text-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

duration_s

integer

по умолчанию:"5"

Длина видео в секундах. Функция текст в видео создаёт только пятисекундные клипы.Возможные значения: `5`

negative_prompt

string

Текст, описывающий, чего следует избегать в видео.

prompt

string

обязательно

Текстовый промпт с описанием видео для генерации.

resolution

string

по умолчанию:"\"1080p\""

Разрешение выходного видео.Возможные значения: `720p`, `1080p`

seed

integer

Seed для воспроизводимой генерации. Не указывайте его (или отправьте null), чтобы получить случайный seed.

Схема сгенерирована из документа, который Router предоставляет по адресу `GET /v2/models/pika/pika-2.5-text-to-video/openapi.json`; этот же документ используется для проверки вызова перед тем, как запрос достигнет провайдера.

### Выходы

error

object

Структурированная запись ошибки Pika, устанавливаемая для задачи со статусом `failed`. Router отвечает на задачу со статусом `failed` собственным ответом об ошибке, поэтому тело, которое возвращает Router, её не содержит. Поле объявлено, потому что является частью документа задачи Pika.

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

ID задачи Pika.

model_id

string

Запись каталога Pika, по которой выполнялась задача.

output

object

Медиафайлы завершённой задачи, устанавливаются, когда `status` равен `completed`. Поле `media_type` указывает, в каком поле они находятся: `image` заполняет `images`, `video` заполняет `video`, а `videos` заполняет `videos`.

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

Seed, который фактически использовала задача генерации видео, если он сообщается.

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

Сгенерированные видео, когда результатом является несколько видео.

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

Сколько секунд заняла генерация, от запуска до завершения. Значение приблизительное; может быть null.

status

string

обязательно

Состояние жизненного цикла. В теле, которое возвращает Router, всегда указано `completed`; для задачи со статусом `failed` вместо этого возвращается ответ об ошибке Router.Возможные значения: `queued`, `running`, `completed`, `failed`

usage

object

Единицы, сообщённые провайдером для задачи. Ключи неполные: присутствуют только те единицы, которые сообщает задача.

## Примеры

### Вход
    
    
    {
      "duration_s": 5,
      "prompt": "A paper boat drifting down a rain-soaked city street at dusk",
      "resolution": "720p"
    }
    

### Выход
    
    
    {
      "id": "6f1c2a9e-3b47-4d8a-9e21-7c5b0f4d8a13",
      "model_id": "pika/pika-2.5/text-to-video",
      "output": {
        "media_type": "video",
        "seed": 42,
        "video": {
          "content_type": "video/mp4",
          "height": 720,
          "url": "https://example.invalid/pika/pika-2.5-text-to-video/generated.mp4",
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/pika/pika-2-5-text-to-video/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/pika/pika-2-5-text-to-video/code)

[Pika 2.5 Image To Video](https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-2-5-image-to-video/code)[Pika H3 Flex Image To Video](https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-h3-flex-image-to-video/code)
