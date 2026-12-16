---
url: https://docs.comfy.org/ru/development/comfy-router/models/fal/flux-3-max-i2v/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c FLUX 3 Max I2V \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:35.314682+00:00
---

# Использовать FLUX 3 Max I2V с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/fal/flux-3-max-i2v/code/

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

# Использовать FLUX 3 Max I2V с Comfy Router

Копировать страницуКопировать страницу

Вызов fal/flux-3-max-i2v через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `fal/flux-3-max-i2v`, предоставляемый Comfy Router из fal. **Вход:** Изображение, Текст · **Выход:** Видео + Аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. В примерах на Python и TypeScript используются SDK Comfy (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); пример на cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `fal/flux-3-max-i2v` **Эндпоинт:** `POST https://api.comfy.org/v2/models/fal/flux-3-max-i2v`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторных попыток.
    with Comfy() as client:
        result = client.models.run(
            "fal/flux-3-max-i2v",
            {
                "duration": 5,
                "image_url": "https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg",
                "prompt": "The monkey leans into his microphone and says, \"Welcome back to the show!\" The polar bear laughs and nods along, tapping the desk.",
                "resolution": "720p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторных попыток.
    const { data } = await comfy.models.run("fal/flux-3-max-i2v", {
      duration: 5,
      image_url: "https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg",
      prompt: "The monkey leans into his microphone and says, \"Welcome back to the show!\" The polar bear laughs and nods along, tapping the desk.",
      resolution: "720p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/fal/flux-3-max-i2v \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"image_url\": \"https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg\", \"prompt\": \"The monkey leans into his microphone and says, \\\"Welcome back to the show!\\\" The polar bear laughs and nods along, tapping the desk.\", \"resolution\": \"720p\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/fal/flux-3-max-i2v/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. В разделе [Постановка в очередь и получение результата](https://docs.comfy.org/ru/development/comfy-router/queue) пошагово описаны статус, отмена и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторных попыток.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "fal/flux-3-max-i2v",
                {
                    "duration": 5,
                    "image_url": "https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg",
                    "prompt": "The monkey leans into his microphone and says, \"Welcome back to the show!\" The polar bear laughs and nods along, tapping the desk.",
                    "resolution": "720p",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели: всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, ожидая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторных попыток.
    const handle = await comfy.models.submit("fal/flux-3-max-i2v", {
      duration: 5,
      image_url: "https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg",
      prompt: "The monkey leans into his microphone and says, \"Welcome back to the show!\" The polar bear laughs and nods along, tapping the desk.",
      resolution: "720p",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели: всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, ожидая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/fal/flux-3-max-i2v/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"image_url\": \"https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg\", \"prompt\": \"The monkey leans into his microphone and says, \\\"Welcome back to the show!\\\" The polar bear laughs and nods along, tapping the desk.\", \"resolution\": \"720p\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, ожидая Retry-After в секундах, который указывает каждый ответ.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/fal/flux-3-max-i2v/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение результата. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/fal/flux-3-max-i2v/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"auto\""

Соотношение сторон сгенерированного видео. auto равно 16:9 для текстового промпта, а в остальных случаях соответствует первому изображению.Возможные значения: `auto`, `21:9`, `2:1`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`

duration

integer

по умолчанию:"5"

Длительность сгенерированного видео в секундах, от 5 до 20. fal тарифицирует каждую секунду этого значения.Диапазон: от `5` до `20`

end_image_url

string

URL необязательного конечного кадра (PNG, JPEG или WebP).

generate_audio

boolean

по умолчанию:"true"

Генерировать синхронизированное аудио. Стоимость такая же.

image_url

string

обязательно

URL начального кадра (PNG, JPEG или WebP).

prompt

string

обязательно

Текстовый промпт, описывающий, как видео разворачивается из изображения.

reasoning_level

string

по умолчанию:"\"high\""

Насколько сильно модель обдумывает и расширяет промпт перед генерацией. high работает медленнее. Стоимость такая же.Возможные значения: `low`, `high`

resolution

string

по умолчанию:"\"720p\""

Разрешение сгенерированного видео. 1080p стоит дороже за секунду, чем 720p.Возможные значения: `720p`, `1080p`

seed

integer

Случайный сид. Если он не указан, выбирается случайный сид.

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/fal/flux-3-max-i2v/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос поступит провайдеру.

### Выходы

seed

integer

Сид, использованный для генерации.

timings

object

Разбивка времени в секундах.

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
      "image_url": "https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg",
      "prompt": "The monkey leans into his microphone and says, \"Welcome back to the show!\" The polar bear laughs and nods along, tapping the desk.",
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/fal/flux-3-max-i2v/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/fal/flux-3-max-i2v/code)

[Crystal Video Upscaler](https://docs.comfy.org/ru/development/comfy-router/models/fal/crystal-video-upscaler/code)[FLUX 3 Max Keyframes](https://docs.comfy.org/ru/development/comfy-router/models/fal/flux-3-max-keyframes/code)
