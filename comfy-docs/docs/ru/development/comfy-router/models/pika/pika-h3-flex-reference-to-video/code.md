---
url: https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Pika H3 Flex Reference To Video \u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:51.468744+00:00
---

# Использовать Pika H3 Flex Reference To Video в Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code/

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

# Использовать Pika H3 Flex Reference To Video в Comfy Router

Копировать страницуКопировать страницу

Вызов pika/pika-h3-flex-reference-to-video через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `pika/pika-h3-flex-reference-to-video`, предоставляемый Comfy Router от Pika. **Вход:** текст, изображение, видео, аудио · **Выход:** видео + аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `pika/pika-h3-flex-reference-to-video` **Эндпоинт:** `POST https://api.comfy.org/v2/models/pika/pika-h3-flex-reference-to-video`

  * Дождитесь результата

  * Поставить в очередь и забрать результат позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создает ключ идемпотентности и повторно использует его для автоматических повторных попыток.
    with Comfy() as client:
        result = client.models.run(
            "pika/pika-h3-flex-reference-to-video",
            {
                "duration": 5,
                "prompt": "The woman from the first image walks through the market from the video, humming the tune from the audio",
                "references": [
                    {
                        "type": "image",
                        "url": "https://example.invalid/pika/character.png",
                    },
                ],
                "resolution": "480p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его для автоматических повторных попыток.
    const { data } = await comfy.models.run("pika/pika-h3-flex-reference-to-video", {
      duration: 5,
      prompt: "The woman from the first image walks through the market from the video, humming the tune from the audio",
      references: [
        {
          type: "image",
          url: "https://example.invalid/pika/character.png",
        },
      ],
      resolution: "480p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pika/pika-h3-flex-reference-to-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"prompt\": \"The woman from the first image walks through the market from the video, humming the tune from the audio\", \"references\": [{\"type\":\"image\",\"url\":\"https://example.invalid/pika/character.png\"}], \"resolution\": \"480p\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/pika/pika-h3-flex-reference-to-video/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. Раздел [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "pika/pika-h3-flex-reference-to-video",
                {
                    "duration": 5,
                    "prompt": "The woman from the first image walks through the market from the video, humming the tune from the audio",
                    "references": [
                        {
                            "type": "image",
                            "url": "https://example.invalid/pika/character.png",
                        },
                    ],
                    "resolution": "480p",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("pika/pika-h3-flex-reference-to-video", {
      duration: 5,
      prompt: "The woman from the first image walks through the market from the video, humming the tune from the audio",
      references: [
        {
          type: "image",
          url: "https://example.invalid/pika/character.png",
        },
      ],
      resolution: "480p",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/pika/pika-h3-flex-reference-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"prompt\": \"The woman from the first image walks through the market from the video, humming the tune from the audio\", \"references\": [{\"type\":\"image\",\"url\":\"https://example.invalid/pika/character.png\"}], \"resolution\": \"480p\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pika/pika-h3-flex-reference-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/pika/pika-h3-flex-reference-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

Соотношение сторон выходного видео. `auto` выбирает его по промпту и медиавходам. Пропустите параметр, чтобы Pika выбрала сама: `auto`, если включён `rewrite`, иначе соотношение первого медиавхода, иначе 16:9.Возможные значения: `auto`, `21:9`, `16:9`, `3:2`, `4:3`, `5:4`, `1:1`, `4:5`, `3:4`, `2:3`, `9:16`, `9:21`

channel_mode

string

по умолчанию:"\"mono\""

Только для аудиодорожек. `mono` сводит каналы в моно перед разделением; `stereo` сохраняет оба канала. Аудио видео не меняется.Возможные значения: `stereo`, `mono`

duration

integer

по умолчанию:"5"

Длительность видео в целых секундах, от 5 до 15.Диапазон: от `5` до `15`

output_mode

string

по умолчанию:"\"video\""

`video` возвращает только видео. `audio-stems` дополнительно возвращает дорожки WAV Dialogue, Music и Effect в `output.stems` и добавляет плату Pika за разделение дорожек по секундам.Возможные значения: `video`, `audio-stems`

prompt

string

обязательно

Текстовый промпт с описанием видео и его аудио.

references

object[]

обязательно

Упорядоченные референсные медиафайлы: до 9 изображений, 3 видео и 3 аудиофайлов, всего 12. Требуется хотя бы одно изображение или видео. Размер каждого файла не более 24 MiB. Видео- и аудиоклипы длительностью от 2 до 15 секунд и не более 15 секунд суммарно на каждый тип. Pika тарифицирует секунды референсного видео дополнительно к секундам выходного.

references[].type

string

обязательно

Тип медиафайла.Возможные значения: `image`, `video`, `audio`

references[].url

string

обязательно

URL референсного файла. Изображения в формате PNG, JPEG или WebP.

resolution

string

по умолчанию:"\"768p\""

Разрешение выходного видео. 480p и 768p нативные. 1080p, 2k и 4k генерируются в 768p, а затем апскейлятся с сохранением аудио и частоты кадров.Возможные значения: `480p`, `768p`, `1080p`, `2k`, `4k`

rewrite

boolean

по умолчанию:"true"

Улучшить промпт перед генерацией. Установите false, чтобы использовать промпт как есть.

seed

integer

по умолчанию:"0"

Seed для видео, 0 или больше.Диапазон: от `0` до `…`Формат: `int64`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/pika/pika-h3-flex-reference-to-video/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

error

object

Заполняется у задачи в состоянии `failed`.

error.code

string

Машиночитаемый код ошибки, например invalid_input, content_moderation или provider_error.

error.message

string

Диагностический текст.

id

string

ID задачи, используемый для опроса статуса.

model_id

string

Запись каталога Pika, на которой выполнялась задача.

output

object

Медиафайлы завершённой задачи, заполняется, когда `status` равен `completed`.

output.audio

object

Один сгенерированный медиафайл.

output.audio.content_type

string

MIME-тип файла.

output.audio.url

string

URL для скачивания сгенерированного файла.

output.media_type

string

Какое поле содержит файл: video или audio.

output.video

object

Один сгенерированный медиафайл.

output.video.content_type

string

MIME-тип файла.

output.video.url

string

URL для скачивания сгенерированного файла.

status

string

Статус задачи: queued, running, completed или failed.

usage

object

Единицы, которые Pika указала для задачи.

## Примеры

### Вход
    
    
    {
      "duration": 5,
      "prompt": "The woman from the first image walks through the market from the video, humming the tune from the audio",
      "references": [
        {
          "type": "image",
          "url": "https://example.invalid/pika/character.png"
        }
      ],
      "resolution": "480p"
    }
    

### Выход
    
    
    {
      "id": "media_8f3a2c91-5b7d-4e0a-9c26-31d4f2a8e6b0",
      "output": {
        "media_type": "video",
        "video": {
          "content_type": "video/mp4",
          "url": "https://example.invalid/pika/video.mp4"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code)

[Pika H3 Flex Image To Video](https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-h3-flex-image-to-video/code)[Pika H3 Flex Text To Video](https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-h3-flex-text-to-video/code)
