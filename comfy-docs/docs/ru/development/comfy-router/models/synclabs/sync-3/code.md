---
url: https://docs.comfy.org/ru/development/comfy-router/models/synclabs/sync-3/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Sync 3 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:58.676360+00:00
---

# Использовать Sync 3 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/synclabs/sync-3/code/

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



Synclabs

# Использовать Sync 3 с Comfy Router

Копировать страницуКопировать страницу

Вызывайте synclabs/sync-3 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `synclabs/sync-3`, предоставляемый Comfy Router от Synclabs. **Вход:** Видео, Изображение, Аудио, Текст · **Выход:** Видео

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `synclabs/sync-3` **Эндпоинт:** `POST https://api.comfy.org/v2/models/synclabs/sync-3`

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
            "synclabs/sync-3",
            {
                "input": [
                    {
                        "type": "video",
                        "url": "https://example.invalid/synclabs/sync-3/speaker.mp4",
                    },
                    {
                        "type": "audio",
                        "url": "https://example.invalid/synclabs/sync-3/voiceover.wav",
                    },
                ],
                "options": {
                    "sync_mode": "bounce",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("synclabs/sync-3", {
      input: [
        {
          type: "video",
          url: "https://example.invalid/synclabs/sync-3/speaker.mp4",
        },
        {
          type: "audio",
          url: "https://example.invalid/synclabs/sync-3/voiceover.wav",
        },
      ],
      options: {
        sync_mode: "bounce",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/synclabs/sync-3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": [{\"type\":\"video\",\"url\":\"https://example.invalid/synclabs/sync-3/speaker.mp4\"},{\"type\":\"audio\",\"url\":\"https://example.invalid/synclabs/sync-3/voiceover.wav\"}], \"options\": {\"sync_mode\":\"bounce\"}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/synclabs/sync-3/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "synclabs/sync-3",
                {
                    "input": [
                        {
                            "type": "video",
                            "url": "https://example.invalid/synclabs/sync-3/speaker.mp4",
                        },
                        {
                            "type": "audio",
                            "url": "https://example.invalid/synclabs/sync-3/voiceover.wav",
                        },
                    ],
                    "options": {
                        "sync_mode": "bounce",
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать до завершения запроса, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызовет здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("synclabs/sync-3", {
      input: [
        {
          type: "video",
          url: "https://example.invalid/synclabs/sync-3/speaker.mp4",
        },
        {
          type: "audio",
          url: "https://example.invalid/synclabs/sync-3/voiceover.wav",
        },
      ],
      options: {
        sync_mode: "bounce",
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать до завершения запроса, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, будет отклонён здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/synclabs/sync-3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": [{\"type\":\"video\",\"url\":\"https://example.invalid/synclabs/sync-3/speaker.mp4\"},{\"type\":\"audio\",\"url\":\"https://example.invalid/synclabs/sync-3/voiceover.wav\"}], \"options\": {\"sync_mode\":\"bounce\"}}"
    
    # 2. Опрашивать, пока статус не станет COMPLETED, выдерживая Retry-After секунд из каждого ответа.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/synclabs/sync-3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/synclabs/sync-3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

dubParams

object

Параметры дубляжа, прикреплённые к запросу генерации Sync Labs

dubParams.numSpeakers

integer

Количество говорящих в исходном видео; значение 0 включает автоопределение

dubParams.providerName

string

обязательно

Провайдер для дубляжа (например, elevenlabs)

dubParams.sourceLang

string

Код исходного языка; по умолчанию auto

dubParams.targetLang

string

обязательно

Код целевого языка для дубляжа

input

object[]

обязательно

Элементы входа: ровно один визуальный вход (видео или изображение) и один аудио- или текстовый вход

input[].assetId

string

ID актива из медиатеки Sync Labs

input[].provider

object

Конфигурация провайдера синтеза речи для текстового входа Sync Labs

input[].provider.name

string

обязательно

Имя провайдера TTS (например, elevenlabs)

input[].provider.script

string

обязательно

Сценарий, используемый для генерации

input[].provider.similarityBoost

number

Насколько точно ИИ должен придерживаться оригинального голосаФормат: `double`

input[].provider.stability

number

Стабильность голоса; более низкие значения дают более широкий эмоциональный диапазонФормат: `double`

input[].provider.voiceId

string

обязательно

ID голоса Sync (клонированный голос из Studio) или ID голоса ElevenLabs

input[].refId

string

Идентификатор ссылки, связывающий этот вход с определениями сегментов

input[].segments_frames

integer[][]

Устарело: используйте массив segments верхнего уровня

input[].segments_secs

number[][]

Устарело: используйте массив segments верхнего уровня

input[].type

string

обязательно

Тип входа (video, image, audio или text)

input[].url

string

URL медиафайла, используемого для генерации

model

string

Имя модели для генерации; поддерживается только sync-3. В маршруте Comfy Router `POST /v2/models/synclabs/{model}` это поле берётся из пути и может быть опущено.

options

object

Дополнительные параметры, доступные при генерации Sync Labs

options.active_speaker_detection

object

Конфигурация детекции активного говорящего

options.active_speaker_detection.auto_detect

boolean

Автоматически определять активного говорящего и применять к нему генерацию

options.active_speaker_detection.bounding_boxes

integer[][]

Покадровый массив ограничивающих рамок [x1, y1, x2, y2] для обнаруженного лица

options.active_speaker_detection.bounding_boxes_url

string

URL JSON-файла, содержащего ограничивающие рамки

options.active_speaker_detection.coordinates

integer[]

Пиксельные координаты [x, y] в кадре исходного видео, заданном в frame_number

options.active_speaker_detection.frame_number

integer

Индекс кадра, соответствующий указанным координатам для ручного выбора говорящего

options.active_speaker_detection.v3

boolean

Использовать ли ASD v3

options.model_mode

string

Область редактирования для модели (lips, face, head); работает только с react-1

options.occlusion_detection_enabled

boolean

Обнаруживать ли перекрытия во время генерации

options.prompt

string

Промпт эмоции; работает только с react-1

options.sync_mode

string

Как обрабатывать несовпадение длительности видео и аудио (bounce, loop, cut_off, silence, remap)

options.temperature

number

Насколько выразительным может быть липсинк, от 0 до 1Формат: `double`

outputFileName

string

Базовое имя файла сгенерированного результата без расширения

projectId

string

Опционально привязать эту генерацию к проекту Sync Labs

segments

object[]

Определения сегментов, задающие разные аудиовходы для разных фрагментов видео

segments[].audioInput

object

обязательно

Конфигурация аудиовхода для конкретного сегмента

segments[].audioInput.endTime

number

Необязательное время окончания в секундах для обрезки указанного аудиоФормат: `double`

segments[].audioInput.refId

string

обязательно

ID ссылки на аудио- или TTS-вход, используемый для этого сегмента

segments[].audioInput.startTime

number

Необязательное время начала в секундах для обрезки указанного аудиоФормат: `double`

segments[].endTime

number

обязательно

Время окончания сегмента в секундахФормат: `double`

segments[].optionsOverride

object

Переопределение параметров генерации для конкретного сегмента

segments[].optionsOverride.active_speaker_detection

object

Конфигурация детекции активного говорящего

segments[].optionsOverride.active_speaker_detection.auto_detect

boolean

Автоматически определять активного говорящего и применять генерацию к нему

segments[].optionsOverride.active_speaker_detection.bounding_boxes

integer[][]

Массив ограничивающих рамок [x1, y1, x2, y2] для обнаруженного лица по кадрам

segments[].optionsOverride.active_speaker_detection.bounding_boxes_url

string

URL JSON-файла с ограничивающими рамками

segments[].optionsOverride.active_speaker_detection.coordinates

integer[]

Пиксельные координаты [x, y] в кадре исходного видео, определяемом по frame_number

segments[].optionsOverride.active_speaker_detection.frame_number

integer

Индекс кадра, соответствующий указанным координатам для ручного выбора говорящего

segments[].optionsOverride.active_speaker_detection.v3

boolean

Использовать ли ASD v3

segments[].optionsOverride.occlusion_detection_enabled

boolean

Переопределить детекцию перекрытий для этого сегмента

segments[].optionsOverride.sync_mode

string

Переопределить режим синхронизации для этого сегмента

segments[].optionsOverride.temperature

number

Переопределить temperature (0-1) для этого сегментаФормат: `double`

segments[].startTime

number

обязательно

Время начала сегмента в секундахФормат: `double`

webhookUrl

string

URL вебхука для обновлений статуса генерации

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/synclabs/sync-3/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

createdAt

string

Дата и время создания генерации

error

string

Сообщение об ошибке, если генерация завершилась с ошибкой

errorCode

string

Стабильный машиночитаемый код ошибки, если генерация завершилась с ошибкой

id

string

Уникальный идентификатор генерации

input

object[]

Элементы входных данных, использованные для генерации

input[].assetId

string

ID медиафайла из библиотеки Sync Labs

input[].provider

object

Конфигурация провайдера синтеза речи для текстового входа Sync Labs

input[].provider.name

string

обязательно

Название провайдера TTS (например, elevenlabs)

input[].provider.script

string

обязательно

Сценарий, используемый для генерации

input[].provider.similarityBoost

number

Насколько точно AI должен придерживаться оригинального голосаФормат: `double`

input[].provider.stability

number

Стабильность голоса; более низкие значения дают более широкий эмоциональный диапазонФормат: `double`

input[].provider.voiceId

string

обязательно

ID голоса Sync (клонированный голос из Studio) или ID голоса ElevenLabs

input[].refId

string

Идентификатор-ссылка, используемый для привязки этого входа к определениям сегментов

input[].segments_frames

integer[][]

Устаревший параметр: используйте массив segments верхнего уровня

input[].segments_secs

number[][]

Устаревший параметр: используйте массив segments верхнего уровня

input[].type

string

обязательно

Тип входа (video, image, audio или text)

input[].url

string

URL медиафайла, используемого для генерации

model

string

Название модели, использованной для генерации

options

object

Дополнительные параметры, доступные для генерации Sync Labs

options.active_speaker_detection

object

Конфигурация детекции активного говорящего

options.active_speaker_detection.auto_detect

boolean

Автоматически определять активного говорящего и применять к нему генерацию

options.active_speaker_detection.bounding_boxes

integer[][]

Покадровый массив ограничивающих рамок [x1, y1, x2, y2] для обнаруженного лица

options.active_speaker_detection.bounding_boxes_url

string

URL JSON-файла с ограничивающими рамками

options.active_speaker_detection.coordinates

integer[]

Пиксельные координаты [x, y] в кадре исходного видео, заданном параметром frame_number

options.active_speaker_detection.frame_number

integer

Индекс кадра, соответствующий указанным координатам, для ручного выбора говорящего

options.active_speaker_detection.v3

boolean

Использовать ли ASD v3

options.model_mode

string

Область редактирования для модели (lips, face, head); работает только с react-1

options.occlusion_detection_enabled

boolean

Определять ли перекрытия во время генерации

options.prompt

string

Промпт эмоции; работает только с react-1

options.sync_mode

string

Как обрабатывать несовпадение длительности видео и аудио (bounce, loop, cut_off, silence, remap)

options.temperature

number

Насколько выразительным может быть lipsync, от 0 до 1Формат: `double`

outputDuration

number

Длительность выходного медиафайла в секундахФормат: `double`

outputFileName

string

Очищенное имя файла, присвоенное выходному медиафайлу

outputUrl

string

URL выходного медиафайла

projectId

string

ID проекта, к которому привязана эта генерация

segmentOutputUrl

string

URL выходного медиафайла сегмента

segments

object[]

Сегменты генерации

segments[].audioInput

object

обязательно

Конфигурация аудиовхода для конкретного сегмента

segments[].audioInput.endTime

number

Необязательное время окончания в секундах для обрезки указанного аудиоФормат: `double`

segments[].audioInput.refId

string

обязательно

ID ссылки на аудиовход или вход синтеза речи, используемый для этого сегмента

segments[].audioInput.startTime

number

Необязательное время начала в секундах для обрезки указанного аудиоФормат: `double`

segments[].endTime

number

обязательно

Время окончания сегмента в секундахФормат: `double`

segments[].optionsOverride

object

Переопределить параметры генерации для конкретного сегмента

segments[].optionsOverride.active_speaker_detection

object

Конфигурация детекции активного говорящего

segments[].optionsOverride.active_speaker_detection.auto_detect

boolean

Автоматически определять активного говорящего и применять к нему генерацию

segments[].optionsOverride.active_speaker_detection.bounding_boxes

integer[][]

Массив ограничивающих рамок [x1, y1, x2, y2] для обнаруженного лица по каждому кадру

segments[].optionsOverride.active_speaker_detection.bounding_boxes_url

string

URL JSON-файла, содержащего ограничивающие рамки

segments[].optionsOverride.active_speaker_detection.coordinates

integer[]

Пиксельные координаты [x, y] в кадре исходного видео, определяемом параметром frame_number

segments[].optionsOverride.active_speaker_detection.frame_number

integer

Индекс кадра, соответствующий указанным координатам, для ручного выбора говорящего

segments[].optionsOverride.active_speaker_detection.v3

boolean

Использовать ли ASD v3

segments[].optionsOverride.occlusion_detection_enabled

boolean

Переопределить детекцию перекрытий для этого сегмента

segments[].optionsOverride.sync_mode

string

Переопределить режим синхронизации для этого сегмента

segments[].optionsOverride.temperature

number

Переопределить temperature (0-1) для этого сегментаФормат: `double`

segments[].startTime

number

обязательно

Время начала сегмента в секундахФормат: `double`

status

string

Статус генерации (PENDING, PROCESSING, COMPLETED, NO_OP, FAILED, REJECTED). NO_OP является конечным состоянием: синхронизация губ не выполнялась, `outputUrl` содержит входное видео без изменений (плюс сгенерированная речь), Sync не списывает средства за синхронизацию губ, а Comfy не выставляет счёт пользователю.

synthesizedAudioUrl

string

URL аудио, синтезированного из текстового (TTS) входа

webhookUrl

string

URL конечной точки вебхука

## Примеры

### Входы
    
    
    {
      "input": [
        {
          "type": "video",
          "url": "https://example.invalid/synclabs/sync-3/speaker.mp4"
        },
        {
          "type": "audio",
          "url": "https://example.invalid/synclabs/sync-3/voiceover.wav"
        }
      ],
      "options": {
        "sync_mode": "bounce"
      }
    }
    

### Выходы
    
    
    {
      "createdAt": "2026-01-01T00:00:00.000Z",
      "id": "9a3d0c1e-0000-4000-8000-000000000000",
      "model": "sync-3",
      "outputDuration": 4.25,
      "outputFileName": "lipsync",
      "outputUrl": "https://example.invalid/synclabs/sync-3/output.mp4",
      "status": "COMPLETED"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/synclabs/sync-3/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/synclabs/sync-3/code)

[Upscale Fast](https://docs.comfy.org/ru/development/comfy-router/models/stability/upscale-fast/code)[Hunyuan 3D Part](https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-3d-part/code)
