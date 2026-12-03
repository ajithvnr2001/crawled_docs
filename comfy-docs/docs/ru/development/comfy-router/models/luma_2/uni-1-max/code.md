---
url: https://docs.comfy.org/ru/development/comfy-router/models/luma_2/uni-1-max/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Uni 1 Max \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:46.271483+00:00
---

# Использовать Uni 1 Max с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/luma_2/uni-1-max/code/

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



Luma 2

# Использовать Uni 1 Max с Comfy Router

Копировать страницуКопировать страницу

Вызов luma_2/uni-1-max через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `luma_2/uni-1-max`, доступной через Comfy Router от Luma 2. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `luma_2/uni-1-max` **Эндпоинт:** `POST https://api.comfy.org/v2/models/luma_2/uni-1-max`

  * Дождаться результата

  * Поставить в очередь и забрать результат позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "luma_2/uni-1-max",
            {
                "prompt": "a red circle on a plain white background",
                "type": "image",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("luma_2/uni-1-max", {
      prompt: "a red circle on a plain white background",
      type: "image",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/luma_2/uni-1-max \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a red circle on a plain white background\", \"type\": \"image\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/luma_2/uni-1-max/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "luma_2/uni-1-max",
                {
                    "prompt": "a red circle on a plain white background",
                    "type": "image",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, возбуждает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("luma_2/uni-1-max", {
      prompt: "a red circle on a plain white background",
      type: "image",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/luma_2/uni-1-max/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a red circle on a plain white background\", \"type\": \"image\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/luma_2/uni-1-max/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/luma_2/uni-1-max/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

Соотношение сторон результата. Видеомодели ray-3.2 поддерживают подмножество: 9:16, 3:4, 1:1, 4:3, 16:9, 21:9.Возможные значения: `3:1`, `2:1`, `21:9`, `16:9`, `3:2`, `4:3`, `1:1`, `3:4`, `2:3`, `9:16`, `1:2`, `1:3`

image_ref

object[]

Референсные изображения для управления стилем и содержимым. До 9 для типа ‘image’, до 8 для типа ‘image_edit’.

image_ref[].data

string

Данные изображения или видео в кодировке Base64

image_ref[].generation_id

string

UUID предыдущей завершенной генерации для повторного использования в качестве источника. Используется в ray-3.2 video_edit / video_reframe.

image_ref[].media_type

string

Тип MIME. Обязателен вместе с data (и с url для видеоисточников, например video/mp4 в video_edit / video_reframe).

image_ref[].url

string

Публично доступный URL изображения или видео

model

string

Используемая модель. uni-1 / uni-1-max для генерации изображений, ray-3.2 для генерации видео, редактирования и перекадрирования.

output_format

string

Формат выходного изображенияВозможные значения: `png`, `jpeg`

prompt

string

обязательно

Текстовый промпт

source

object

Ссылка на изображение или видео. Используется для управления стилем и содержимым, управляемой генерации, источников для video-edit/video-reframe и опорных ключевых кадров. Укажите ровно одно из: generation_id, url или data.

source.data

string

Данные изображения или видео в кодировке Base64

source.generation_id

string

UUID предыдущей завершенной генерации для повторного использования в качестве источника. Используется в ray-3.2 video_edit / video_reframe.

source.media_type

string

Тип MIME. Обязателен вместе с data (и с url для видеоисточников, например video/mp4 в video_edit / video_reframe).

source.url

string

Публично доступный URL изображения или видео

style

string

Предустановленный стильВозможные значения: `auto`, `manga`

type

string

Тип выполняемой генерации. image/image_edit создаются моделями uni-1 / uni-1-max; video/video_edit/video_reframe создаются моделью ray-3.2.Возможные значения: `image`, `image_edit`, `video`, `video_edit`, `video_reframe`

video

object

Настройки вывода видео для ray-3.2. Здесь учтены только поля, влияющие на валидацию и выставление счетов; дополнительные поля (элементы управления редактированием, source_position) передаются в Luma без изменений.

video.duration

string

Длительность клипа для ray-3.2 video / video_edit. По умолчанию: 5s. Генерация HDR (тип video) ограничена 5s.Возможные значения: `5s`, `10s`

video.end_frame

object

Ссылка на изображение или видео. Используется для управления стилем и содержимым, управляемой генерации, источников для video-edit/video-reframe и опорных ключевых кадров. Укажите ровно одно из: generation_id, url или data.

video.end_frame.data

string

Данные изображения или видео в кодировке Base64

video.end_frame.generation_id

string

UUID предыдущей завершенной генерации для повторного использования в качестве источника. Используется в ray-3.2 video_edit / video_reframe.

video.end_frame.media_type

string

Тип MIME. Обязателен вместе с data (и с url для видеоисточников, например video/mp4 в video_edit / video_reframe).

video.end_frame.url

string

Публично доступный URL изображения или видео

video.exr_export

boolean

Пока недоступно: запросы с exr_export=true отклоняются с кодом 400, пока Luma не реализует доставку EXR. Экспортирует файл EXR вместе с MP4 (требуется hdr true). Отклоняется для video_reframe.

video.hdr

boolean

Рендеринг в HDR. Требуется 720p/1080p. Отклоняется для video_reframe.

video.keyframe_indexes

integer[]

Позиции выходных кадров для `keyframes`, той же длины; 0–120 для 5s, 0–240 для 10s. Передаются без изменений.

video.keyframes

object[]

Изображения опорных кадров (1–64), несовместимы с start_frame/end_frame. Тарифицируются по запрошенной длительности; запрос keyframes никогда не является расширением с одним ключевым кадром.

video.keyframes[].data

string

Данные изображения или видео в кодировке Base64

video.keyframes[].generation_id

string

UUID предыдущей завершенной генерации для повторного использования в качестве источника. Используется в ray-3.2 video_edit / video_reframe.

video.keyframes[].media_type

string

Тип MIME. Обязателен вместе с data (и с url для видеоисточников, например video/mp4 в video_edit / video_reframe).

video.keyframes[].url

string

Публично доступный URL изображения или видео

video.loop

boolean

Зацикливать сгенерированный клип. Только при создании (тип video).

video.resolution

string

Разрешение выходного видео для ray-3.2. По умолчанию: 720p. 360p: черновой уровень. HDR требует 720p или 1080p.Возможные значения: `360p`, `540p`, `720p`, `1080p`

video.start_frame

object

Ссылка на изображение или видео. Используется для управления стилем и содержимым, управляемой генерации, источников для video-edit/video-reframe и опорных ключевых кадров. Укажите ровно одно из: generation_id, url или data.

video.start_frame.data

string

Данные изображения или видео в кодировке Base64

video.start_frame.generation_id

string

UUID ранее завершённой генерации, которую нужно повторно использовать как источник. Используется в ray-3.2 video_edit / video_reframe.

video.start_frame.media_type

string

MIME-тип. Обязателен вместе с data (и с url для источников видео, например video/mp4 в video_edit / video_reframe).

video.start_frame.url

string

Публично доступный URL изображения или видео

web_search

boolean

Включить привязку к результатам веб-поиска

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/luma_2/uni-1-max/openapi.json`; это тот же документ, по которому он проверяет вызов, прежде чем запрос достигнет провайдера.

### Выходы

created_at

string

Время создания

failure_code

string

Машиночитаемый код ошибки для программной обработкиВозможные значения: `content_moderated`, `generation_failed`, `budget_exhausted`, `output_not_found`

failure_reason

string

Понятное человеку описание ошибки, заполняется только при генерации со статусом FAILED. При успешной генерации содержит `null`.

id

string

Идентификатор генерации

model

string

Использованная модель

output

object[]

Запись сгенерированного результата

output[].type

string

Тип медиа (например, image)

output[].url

string

URL с предварительной подписью (срок действия 1 ч)

state

string

Текущее состояние генерацииВозможные значения: `queued`, `processing`, `completed`, `failed`

type

string

Тип выполняемой генерации. image/image_edit создаются моделями uni-1 / uni-1-max; video/video_edit/video_reframe создаются моделью ray-3.2.Возможные значения: `image`, `image_edit`, `video`, `video_edit`, `video_reframe`

## Примеры

### Входы
    
    
    {
      "prompt": "a red circle on a plain white background",
      "type": "image"
    }
    

### Выходы
    
    
    {
      "created_at": "2027-01-01T00:00:00Z",
      "failure_code": null,
      "failure_reason": null,
      "id": "gen-luma-agents-3f2a7c1e8b40",
      "model": "uni-1-max",
      "output": [
        {
          "type": "image",
          "url": "https://example.invalid/luma_2/uni-1/generated.png"
        }
      ],
      "state": "completed",
      "type": "image"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/luma_2/uni-1-max/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/luma_2/uni-1-max/code)

[Ray 3.2](https://docs.comfy.org/ru/development/comfy-router/models/luma_2/ray-3-2/code)[Uni 1](https://docs.comfy.org/ru/development/comfy-router/models/luma_2/uni-1/code)
