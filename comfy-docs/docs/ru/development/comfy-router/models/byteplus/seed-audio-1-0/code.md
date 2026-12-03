---
url: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seed-audio-1-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Seed Audio 1.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:02.380831+00:00
---

# Использовать Seed Audio 1.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seed-audio-1-0/code/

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

# Использовать Seed Audio 1.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов byteplus/seed-audio-1.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `byteplus/seed-audio-1.0`, предоставляемой Comfy Router от BytePlus. **Вход:** текст · **Выход:** аудио

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют SDK Comfy (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов через обычный HTTP. **ID модели:** `byteplus/seed-audio-1.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/byteplus/seed-audio-1.0`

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
            "byteplus/seed-audio-1.0",
            {
                "audio_config": {
                    "format": "wav",
                    "sample_rate": 24000,
                },
                "text_prompt": "Hello from Comfy Router.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("byteplus/seed-audio-1.0", {
      audio_config: {
        format: "wav",
        sample_rate: 24000,
      },
      text_prompt: "Hello from Comfy Router.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_config\": {\"format\":\"wav\",\"sample_rate\":24000}, \"text_prompt\": \"Hello from Comfy Router.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/byteplus/seed-audio-1.0/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "byteplus/seed-audio-1.0",
                {
                    "audio_config": {
                        "format": "wav",
                        "sample_rate": 24000,
                    },
                    "text_prompt": "Hello from Comfy Router.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственная полезная нагрузка провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("byteplus/seed-audio-1.0", {
      audio_config: {
        format: "wav",
        sample_rate: 24000,
      },
      text_prompt: "Hello from Comfy Router.",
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
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_config\": {\"format\":\"wav\",\"sample_rate\":24000}, \"text_prompt\": \"Hello from Comfy Router.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/seed-audio-1.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока он ещё выполняется.
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

audio_config

object

Конфигурация выходного аудио.

audio_config.enable_subtitle

boolean

Включать ли службу субтитров. При включении в ответ добавляются временные метки на уровне высказываний и слов (по умолчанию: false).

audio_config.format

string

Формат выходного аудио: wav (по умолчанию), mp3, pcm или ogg_opus.Возможные значения: `wav`, `mp3`, `pcm`, `ogg_opus`

audio_config.loudness_rate

integer

От -50 до 100; 100 означает громкость 2.0x, -50 означает громкость 0.5x (по умолчанию: 0).Диапазон: от `-50` до `100`

audio_config.pitch_rate

integer

От -12 до 12 (по умолчанию: 0).Диапазон: от `-12` до `12`

audio_config.sample_rate

integer

Частота дискретизации выходного аудио: 8000, 16000, 24000 (по умолчанию), 32000, 44100 или 48000.Возможные значения: `8000`, `16000`, `24000`, `32000`, `44100`, `48000`

audio_config.speech_rate

integer

От -50 до 100; 100 означает скорость 2.0x, -50 означает скорость 0.5x (по умолчанию: 0).Диапазон: от `-50` до `100`

model

string

Идентификатор модели. Поддерживаемые модели: seed-audio-1.0 и seed-audio-1.0-multilingual. Прямой вызов v1 к POST /proxy/byteplus/api/v3/tts/create ОБЯЗАН его передавать: прокси отклоняет любое другое значение, а также его отсутствие, с кодом 400. Его НЕТ в списке `required` этой схемы, потому что Comfy Router подставляет его из сегмента пути `{model}` в /v2/models/byteplus/{model}, поэтому вызывающая сторона Router его опускает.

references

object[]

Референсные ресурсы. Опустите для генерации только по тексту. До 3 аудиореференсов (каждый до 30 секунд и 10 МБ после декодирования; wav, mp3, pcm или ogg_opus) или ровно 1 референс-изображение (до 10 МБ после декодирования; jpeg, png или webp). Референсы изображений нельзя смешивать с аудиореференсами. Эти пределы заданы BytePlus и указаны в ДЕКОДИРОВАННЫХ байтах: base64 увеличивает объём ассета примерно в 4/3 раза, а вызов Comfy Router ограничен 100 MiB на весь JSON-документ, поэтому встроенный референс `audio_data`/`image_data`, отправленный на /v2/models/byteplus/{model}, может содержать примерно 75 МБ в декодированном виде, прежде чем транспортный лимит отклонит его. Поэтому для любого отдельного встроенного референса первым срабатывает собственный предел BytePlus в 10 МБ на референс, и три аудиореференса на этом пределе теперь помещаются в одно тело; используйте `audio_url`/`image_url`, чтобы вообще не включать крупные ассеты в запрос.

references[].audio_data

string

Референсное аудио в кодировке Base64.

references[].audio_url

string

URL удалённого файла референсного аудио.

references[].image_data

string

Референс-изображение в кодировке Base64.

references[].image_url

string

URL удалённого референс-изображения.

references[].speaker

string

ID голоса. Может быть поддерживаемым голосом Doubao TTS или ID клонированного голоса.

text_prompt

string

обязательно

Промпт или текст для синтеза (от 1 до 3 000 символов; пустая строка отклоняется). Если переданы аудиореференсы, ссылайтесь на них по порядку с помощью @Audio1, @Audio2 и @Audio3.

watermark

object

Объект конфигурации водяного знака. Пустой объект допускается.

watermark.aigc_metadata

object

Неявный водяной знак. Добавляет метаданные в заголовок синтезированного аудио.

watermark.aigc_metadata.content_producer

string

Название или код провайдера сервиса синтеза.

watermark.aigc_metadata.content_propagator

string

Название или код провайдера сервиса распространения содержимого.

watermark.aigc_metadata.enable

boolean

Включать ли неявный водяной знак (по умолчанию: false).

watermark.aigc_metadata.produce_id

string

ID производства содержимого.

watermark.aigc_metadata.propagate_id

string

ID распространения содержимого.

watermark.aigc_watermark

boolean

Переключатель явного водяного знака. Добавляет маркер аудиоритма в конец синтезированного аудио (по умолчанию: false).

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/byteplus/seed-audio-1.0/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос доходит до провайдера.

### Выходы

audio

string

Сгенерированные аудиоданные в кодировке Base64.

code

integer

Код статуса. Подробности см. в официальном документе с кодами ошибок.

duration

number

Длительность после изменения скорости или постобработки, в секундах.Формат: `double`

message

string

Детали статуса.

original_duration

number

Исходная длительность вывода модели в секундах. Используется для выставления счетов и ограничена 120 секундами.Формат: `double`

subtitle

object

Информация о субтитрах к аудио. Присутствует только если в запросе для audio_config.enable_subtitle задано true.

subtitle.sentences

object[]

Информация о субтитрах на уровне высказываний.

subtitle.sentences[].end_time

integer

Время окончания сегмента в миллисекундах от начала аудио.

subtitle.sentences[].start_time

integer

Время начала сегмента в миллисекундах от начала аудио.

subtitle.sentences[].text

string

Полный текст сегмента.

subtitle.text

string

Текст субтитров, соответствующий аудио.

subtitle.words

object[]

Информация о субтитрах на уровне слов.

subtitle.words[].end_time

integer

Время окончания сегмента в миллисекундах от начала аудио.

subtitle.words[].start_time

integer

Время начала сегмента в миллисекундах от начала аудио.

subtitle.words[].text

string

Полный текст сегмента.

url

string

Временный URL аудио, действителен в течение 2 часов.

## Примеры

### Входы
    
    
    {
      "audio_config": {
        "format": "wav",
        "sample_rate": 24000
      },
      "text_prompt": "Hello from Comfy Router."
    }
    

### Выходы
    
    
    {
      "audio": "PGJhc2U2ND4=",
      "duration": 1.2,
      "original_duration": 1.2,
      "url": "https://example.invalid/byteplus/seed-audio/generated.wav"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/byteplus/seed-audio-1-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/byteplus/seed-audio-1-0/code)

[Seed Audio 1.0 Multilingual](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seed-audio-1-0-multilingual/code)[Seed Audio 1.5 261128](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code)
