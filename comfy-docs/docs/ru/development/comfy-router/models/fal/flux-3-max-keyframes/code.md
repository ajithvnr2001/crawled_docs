---
url: https://docs.comfy.org/ru/development/comfy-router/models/fal/flux-3-max-keyframes/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c FLUX 3 Max Keyframes \u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:35.913570+00:00
---

# Использовать FLUX 3 Max Keyframes в Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/fal/flux-3-max-keyframes/code/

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



fal

# Использовать FLUX 3 Max Keyframes в Comfy Router

Копировать страницуКопировать страницу

Вызов fal/flux-3-max-keyframes через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `fal/flux-3-max-keyframes`, предоставляемого Comfy Router от fal. **Вход:** Изображение, Текст · **Выход:** Видео + Аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. В сниппетах Python и TypeScript используются Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL выполняет тот же вызов по обычному HTTP. **ID модели:** `fal/flux-3-max-keyframes` **Эндпоинт:** `POST https://api.comfy.org/v2/models/fal/flux-3-max-keyframes`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и повторно использует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "fal/flux-3-max-keyframes",
            {
                "duration": 5,
                "keyframes": [
                    {
                        "frame_index": 0,
                        "image_url": "https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-1.jpeg",
                    },
                    {
                        "frame_index": 120,
                        "image_url": "https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-2.jpeg",
                    },
                ],
                "prompt": "The woman picks up a brown felt fedora, lifts it onto her head with both hands and adjusts the brim, smiling at the camera.",
                "resolution": "720p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и повторно использует его при автоматических повторах.
    const { data } = await comfy.models.run("fal/flux-3-max-keyframes", {
      duration: 5,
      keyframes: [
        {
          frame_index: 0,
          image_url: "https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-1.jpeg",
        },
        {
          frame_index: 120,
          image_url: "https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-2.jpeg",
        },
      ],
      prompt: "The woman picks up a brown felt fedora, lifts it onto her head with both hands and adjusts the brim, smiling at the camera.",
      resolution: "720p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/fal/flux-3-max-keyframes \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"keyframes\": [{\"frame_index\":0,\"image_url\":\"https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-1.jpeg\"},{\"frame_index\":120,\"image_url\":\"https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-2.jpeg\"}], \"prompt\": \"The woman picks up a brown felt fedora, lifts it onto her head with both hands and adjusts the brim, smiling at the camera.\", \"resolution\": \"720p\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/fal/flux-3-max-keyframes/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "fal/flux-3-max-keyframes",
                {
                    "duration": 5,
                    "keyframes": [
                        {
                            "frame_index": 0,
                            "image_url": "https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-1.jpeg",
                        },
                        {
                            "frame_index": 120,
                            "image_url": "https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-2.jpeg",
                        },
                    ],
                    "prompt": "The woman picks up a brown felt fedora, lifts it onto her head with both hands and adjusts the brim, smiling at the camera.",
                    "resolution": "720p",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызовет здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("fal/flux-3-max-keyframes", {
      duration: 5,
      keyframes: [
        {
          frame_index: 0,
          image_url: "https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-1.jpeg",
        },
        {
          frame_index: 120,
          image_url: "https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-2.jpeg",
        },
      ],
      prompt: "The woman picks up a brown felt fedora, lifts it onto her head with both hands and adjusts the brim, smiling at the camera.",
      resolution: "720p",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/fal/flux-3-max-keyframes/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"keyframes\": [{\"frame_index\":0,\"image_url\":\"https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-1.jpeg\"},{\"frame_index\":120,\"image_url\":\"https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-2.jpeg\"}], \"prompt\": \"The woman picks up a brown felt fedora, lifts it onto her head with both hands and adjusts the brim, smiling at the camera.\", \"resolution\": \"720p\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/fal/flux-3-max-keyframes/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос всё ещё выполняется.
    curl https://api.comfy.org/v2/models/fal/flux-3-max-keyframes/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"auto\""

Соотношение сторон сгенерированного видео. `auto` означает 16:9 для текстового промпта и следует за первым изображением в остальных случаях.Возможные значения: `auto`, `21:9`, `2:1`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`

duration

integer

по умолчанию:"5"

Длительность сгенерированного видео в секундах, от 5 до 20. fal тарифицирует каждую секунду этого значения.Диапазон: от `5` до `20`

generate_audio

boolean

по умолчанию:"true"

Генерировать синхронизированное аудио. Цена при этом не меняется.

keyframes

object[]

обязательно

Изображения-ключевые кадры, закреплённые за определёнными позициями кадров в выходном видео с частотой 24 FPS. Каждый frame_index должен быть уникальным.

keyframes[].frame_index

integer

обязательно

Позиция кадра, в которую помещается изображение в выходном видео с частотой 24 FPS, не более duration * 24.Диапазон: от `0` до `…`

keyframes[].image_url

string

обязательно

URL изображения-ключевого кадра (PNG, JPEG или WebP).

prompt

string

обязательно

Текстовый промпт, описывающий, как видео движется между ключевыми кадрами.

reasoning_level

string

по умолчанию:"\"high\""

Насколько модель обдумывает и расширяет промпт перед генерацией. `high` работает медленнее. Цена при этом не меняется.Возможные значения: `low`, `high`

resolution

string

по умолчанию:"\"720p\""

Разрешение сгенерированного видео. 1080p стоит дороже за секунду, чем 720p.Возможные значения: `720p`, `1080p`

seed

integer

Случайное зерно. Если его не указать, выбирается случайное зерно.

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/fal/flux-3-max-keyframes/openapi.json`. Это тот же документ, по которому проверяется вызов до того, как запрос достигнет провайдера.

### Выходы

seed

integer

Зерно, использованное для генерации.

timings

object

Разбивка времени выполнения в секундах.

video

object

обязательно

Сгенерированный видеофайл.

video.content_type

string

MIME-тип видеофайла.

video.duration

number

Длительность видео в секундах.

video.file_name

string

Имя видеофайла.

video.file_size

integer

Размер видеофайла в байтах.

video.fps

number

Частота кадров видео.

video.height

integer

Высота видео в пикселях.

video.num_frames

integer

Количество кадров в видео.

video.url

string

обязательно

URL сгенерированного видео.

video.width

integer

Ширина видео в пикселях.

## Примеры

### Входы
    
    
    {
      "duration": 5,
      "keyframes": [
        {
          "frame_index": 0,
          "image_url": "https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-1.jpeg"
        },
        {
          "frame_index": 120,
          "image_url": "https://storage.googleapis.com/falserverless/example_inputs/veo31-flf2v-input-2.jpeg"
        }
      ],
      "prompt": "The woman picks up a brown felt fedora, lifts it onto her head with both hands and adjusts the brim, smiling at the camera.",
      "resolution": "720p"
    }
    

### Выходы
    
    
    {
      "seed": 42,
      "video": {
        "content_type": "video/mp4",
        "duration": 5.041666666666667,
        "file_name": "video.mp4",
        "file_size": 4404019,
        "fps": 24,
        "height": 704,
        "num_frames": 121,
        "url": "https://example.invalid/fal/flux-3-max/video.mp4",
        "width": 1280
      }
    }
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/fal/flux-3-max-keyframes/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/fal/flux-3-max-keyframes/code)

[FLUX 3 Max I2V](https://docs.comfy.org/ru/development/comfy-router/models/fal/flux-3-max-i2v/code)[FLUX 3 Max](https://docs.comfy.org/ru/development/comfy-router/models/fal/flux-3-max/code)
