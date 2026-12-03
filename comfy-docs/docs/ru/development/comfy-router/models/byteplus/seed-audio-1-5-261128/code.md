---
url: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Seed Audio 1.5 261128 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:35.900787+00:00
---

# Использовать Seed Audio 1.5 261128 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code/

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



BytePlus

# Использовать Seed Audio 1.5 261128 с Comfy Router

Копировать страницуКопировать страницу

Вызов byteplus/seed-audio-1-5-261128 через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `byteplus/seed-audio-1-5-261128`, который предоставляет Comfy Router от BytePlus. **Вход:** Текст, Изображение, Аудио, Видео · **Выход:** Аудио + Видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL представляет собой тот же вызов через обычный HTTP. **ID модели:** `byteplus/seed-audio-1-5-261128` **Эндпоинт:** `POST https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "byteplus/seed-audio-1-5-261128",
            {
                "content": [
                    {
                        "text": "Read with a calm English voice: 'Hello from Comfy Router.'",
                        "type": "text",
                    },
                ],
                "output_format": "mp3",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("byteplus/seed-audio-1-5-261128", {
      content: [
        {
          text: "Read with a calm English voice: 'Hello from Comfy Router.'",
          type: "text",
        },
      ],
      output_format: "mp3",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"Read with a calm English voice: 'Hello from Comfy Router.'\",\"type\":\"text\"}], \"output_format\": \"mp3\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "byteplus/seed-audio-1-5-261128",
                {
                    "content": [
                        {
                            "text": "Read with a calm English voice: 'Hello from Comfy Router.'",
                            "type": "text",
                        },
                    ],
                    "output_format": "mp3",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("byteplus/seed-audio-1-5-261128", {
      content: [
        {
          text: "Read with a calm English voice: 'Hello from Comfy Router.'",
          type: "text",
        },
      ],
      output_format: "mp3",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"Read with a calm English voice: 'Hello from Comfy Router.'\",\"type\":\"text\"}], \"output_format\": \"mp3\"}"
    
    # 2. Опрашивайте, пока status не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение результата. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

audio_config

object

audio_config.loudness_rate

integer

Громкость. 100 соответствует 2x, -50 соответствует 0.5x. По умолчанию 0.Диапазон: от `-50` до `100`

audio_config.pitch_rate

integer

Высота тона. По умолчанию 0.Диапазон: от `-12` до `12`

audio_config.sample_rate

integer

8000, 16000, 24000, 32000, 44100 (по умолчанию) или 48000. Для ogg_opus только 48000.

audio_config.speech_rate

integer

Скорость. 100 соответствует 2x, -50 соответствует 0.5x. По умолчанию 0.Диапазон: от `-50` до `100`

content

object[]

обязательно

Входы. Роли определяют режим. Текст в аудио: один элемент `text` и от 0 до 6 элементов `audio_url` с ролью `reference_audio` для задания голоса либо один элемент `image_url` с ролью `reference_image` (изображение нельзя сочетать с аудио или видео). Дублирование видео: элемент `text`, один `video_url` с ролью `reference_video` и необязательные элементы `reference_audio`. Перевод видео: один `video_url` с ролью `dubbing_video` и без текста. Разделение на стемы: элемент `text` и один `audio_url` с ролью `separate_audio`. Роли из двух режимов нельзя смешивать.

content[].audio_url

object

content[].audio_url.url

string

обязательно

Публичный URL http(s) или data URL в base64 только для небольшого файла: весь запрос ограничен 64 MB, поэтому большие аудио и видео отправляйте по URL. Референсное аудио: wav или mp3, от 2 до 30 секунд, не более 15 MB и не более 180 секунд суммарно по всем клипам. Аудио для разделения: от 2 до 360 секунд и не более 90 MB. Видео: mp4 или mov, от 4 до 360 секунд, от 480p до 1080p, со звуковой дорожкой. Изображение: jpeg, png, webp, bmp, tiff, gif, heic или heif, от 300 до 6000 px по каждой стороне, соотношение сторон от 0.4 до 2.5, менее 10 MB.

content[].image_url

object

content[].image_url.url

string

обязательно

Публичный URL http(s) или data URL в base64 только для небольшого файла: весь запрос ограничен 64 MB, поэтому большие аудио и видео отправляйте по URL. Референсное аудио: wav или mp3, от 2 до 30 секунд, не более 15 MB и не более 180 секунд суммарно по всем клипам. Аудио для разделения: от 2 до 360 секунд и не более 90 MB. Видео: mp4 или mov, от 4 до 360 секунд, от 480p до 1080p, со звуковой дорожкой. Изображение: jpeg, png, webp, bmp, tiff, gif, heic или heif, от 300 до 6000 px по каждой стороне, соотношение сторон от 0.4 до 2.5, менее 10 MB.

content[].role

string

reference_audio, separate_audio, reference_video, dubbing_video или reference_image.

content[].text

string

Промпт. Укажите полные реплики для озвучивания, голос, эмоцию, темп, а также музыку или звуковые эффекты. Для перевода видео текст не используется.

content[].type

string

обязательно

text, audio_url или video_url.

content[].video_url

object

content[].video_url.url

string

обязательно

Публичный URL http(s) или data URL в base64 только для небольшого файла: весь запрос ограничен 64 MB, поэтому большие аудио и видео отправляйте по URL. Референсное аудио: wav или mp3, от 2 до 30 секунд, не более 15 MB и не более 180 секунд суммарно по всем клипам. Аудио для разделения: от 2 до 360 секунд и не более 90 MB. Видео: mp4 или mov, от 4 до 360 секунд, от 480p до 1080p, со звуковой дорожкой. Изображение: jpeg, png, webp, bmp, tiff, gif, heic или heif, от 300 до 6000 px по каждой стороне, соотношение сторон от 0.4 до 2.5, менее 10 MB.

dubbing_config

object

Настройки для перевода видео (роль dubbing_video).

dubbing_config.custom_subtitle

object

SRT-файл на целевом языке в кодировке UTF-8, по которому выполняется дублирование; машинный перевод при этом пропускается. Каждый сегмент не длиннее 15 секунд. Нельзя использовать с глоссариями.

dubbing_config.custom_subtitle.format

string

обязательно

srt

dubbing_config.custom_subtitle.url

string

обязательно

dubbing_config.dialogue_enhancement

string

off (по умолчанию), low, medium или high.

dubbing_config.glossaries

object[]

Фиксированные переводы. Нельзя использовать вместе с custom_subtitle.

dubbing_config.glossaries[].source

string

обязательно

dubbing_config.glossaries[].target

string

обязательно

dubbing_config.source_language

string

zh или en. Не указывайте, чтобы определить язык автоматически.

dubbing_config.target_language

string

Обязательно для перевода видео. Одно из значений: zh, en, ja, ko, de, fr, pt-BR, th, id, vi, ms, fil, it, ru, nl, pl, tr, sv, es-ES, es-MX, ar, pt-PT, fi, da, no, cs, hu, el, ro или hi.

include

string[]

Дополнительные выходы перевода видео: video_url, subtitles.srt, subtitles.jsonl, subtitles_source.srt и subtitles_source.jsonl.

model

string

Идентификатор модели. Поддерживаемая модель: seed-audio-1-5-261128. При прямом вызове POST /proxy/byteplus/api/v3/contents/generations его нужно указать. Comfy Router подставляет его из сегмента пути `{model}`.

output_format

string

Формат выходного аудио: wav (по умолчанию), mp3, pcm или ogg_opus.

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/byteplus/seed-audio-1-5-261128/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

audio_config

object

audio_config.sample_rate

integer

content

object

content.audios

object[]

content.audios[].description

string

content.audios[].type

string

При разделении на дорожки: тип дорожки (speaker, sfx или bgm).

content.audios[].url

string

URL для скачивания, действителен 24 часа.

content.subtitles

object[]

content.subtitles[].format

string

content.subtitles[].url

string

content.video_url

string

Дублированное видео, если запрос содержал video_url.

created

integer

Формат: `int64`

dubbing_config

object

id

string

model

string

output_format

string

subtitle

boolean

usage

object

usage.duration_ms

integer

Время использования в миллисекундах по данным BytePlus. При преобразовании текста в аудио оно может быть больше длительности возвращённого аудио. Comfy не тарифицирует его.Формат: `int64`

usage.final_duration_ms

integer

Длительность возвращённого аудио в миллисекундах; при разделении на дорожки: длительность входного аудио, умноженная на количество дорожек. Comfy тарифицирует это значение.Формат: `int64`

## Примеры

### Входы
    
    
    {
      "content": [
        {
          "text": "Read with a calm English voice: 'Hello from Comfy Router.'",
          "type": "text"
        }
      ],
      "output_format": "mp3"
    }
    

### Выходы
    
    
    {
      "content": {
        "audios": [
          {
            "url": "https://example.invalid/byteplus/seed-audio-1-5/generated.mp3"
          }
        ]
      },
      "created": 1795664082,
      "id": "0217956640827568823a6d9d4020aa2a",
      "model": "seed-audio-1-5-261128",
      "output_format": "mp3",
      "usage": {
        "duration_ms": 2000,
        "final_duration_ms": 1910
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code)

[Seed Audio 1.0](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seed-audio-1-0/code)[Seedance 1.0 Pro 250528](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedance-1-0-pro-250528/code)
