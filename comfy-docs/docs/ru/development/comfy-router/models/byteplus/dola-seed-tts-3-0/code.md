---
url: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Dola Seed TTS 3.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:36.053784+00:00
---

# Использовать Dola Seed TTS 3.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code/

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

# Использовать Dola Seed TTS 3.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов byteplus/dola-seed-tts-3.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник API для `byteplus/dola-seed-tts-3.0`, предоставляемого Comfy Router от BytePlus. **Вход:** Текст · **Выход:** Аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Примеры на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); пример на cURL выполняет тот же вызов по «сырому» HTTP. **ID модели:** `byteplus/dola-seed-tts-3.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0`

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
            "byteplus/dola-seed-tts-3.0",
            {
                "language_code": "en",
                "text": "Hello from Comfy Router.",
                "voice_id": "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("byteplus/dola-seed-tts-3.0", {
      language_code: "en",
      text: "Hello from Comfy Router.",
      voice_id: "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"language_code\": \"en\", \"text\": \"Hello from Comfy Router.\", \"voice_id\": \"multi_female_xinwenjieshuonv_v3_uranus_bigtts\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. Раздел [Queued delivery](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "byteplus/dola-seed-tts-3.0",
                {
                    "language_code": "en",
                    "text": "Hello from Comfy Router.",
                    "voice_id": "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте до завершения запроса, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, здесь выбрасывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("byteplus/dola-seed-tts-3.0", {
      language_code: "en",
      text: "Hello from Comfy Router.",
      voice_id: "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте до завершения запроса, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"language_code\": \"en\", \"text\": \"Hello from Comfy Router.\", \"voice_id\": \"multi_female_xinwenjieshuonv_v3_uranus_bigtts\"}"
    
    # 2. Опрашивайте до статуса COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

enable_markdown_filter

boolean

Установите true, чтобы разбирать Markdown в тексте. По умолчанию false.

enable_subtitle

boolean

Установите true, чтобы получать метки времени слов в событиях `alignment`. По умолчанию false.

language_code

string

Код языка или диалекта вывода, например `en` или `zh-CN-x-sichuan`. По умолчанию `auto`. См. <https://docs.byteplus.com/en/docs/byteplusvoice/seed-tts-3-0-language-support>.

model_id

string

Идентификатор модели. Поддерживаемая модель: dola-seed-tts-3.0. При прямом вызове POST /proxy/byteplus/api/v3/text-to-speech/{voice_id}/streaming его необходимо передать. Comfy Router заполняет его из сегмента пути `{model}`.

output_format

object

Формат аудио, частота дискретизации и битрейт. Через Comfy Router весь ответ, включая base64, должен помещаться примерно в 168 МБ. mp3 со скоростью 160000 бит/с вмещает самый длинный текст (10 000 китайских иероглифов при скорости 0.5: около 133 МБ). Длинный текст в формате pcm может превысить этот лимит; такой ответ завершается ошибкой 502 и не тарифицируется. Используйте mp3 или ogg_opus для длинного текста.

output_format.bit_rate

integer

64000 (по умолчанию) или 160000 бит/с для mp3 и ogg_opus. Не указывайте его для pcm.

output_format.format

string

mp3 (по умолчанию), pcm или ogg_opus.

output_format.sample_rate

integer

8000, 16000, 22050, 24000 (по умолчанию), 32000, 44100 или 48000 Гц для mp3 и pcm. Для ogg_opus всегда 48000.

silence_duration

number

Тишина в миллисекундах, добавляемая после последнего предложения, от 0 до 30000. По умолчанию 0.Диапазон: от `0` до `30000`

ssml

string

Полный SSML-документ, который нужно произнести вместо `text`. Разметка также тарифицируется по символам.

text

string

Текст для произнесения, не более 10 000 символов. Аудиотеги, такие как `[laughs]`, управляют подачей (<https://docs.byteplus.com/en/docs/byteplusvoice/audiotags>). Каждый ханьский иероглиф тарифицируется как 2 символа, а каждый другой символ как 1.

text_normalization

boolean

Установите false, чтобы отключить чтение чисел, дат и подобного текста как слов. По умолчанию true.

voice_settings

object

Настройки подачи голоса.

voice_settings.instructions

string[]

Инструкции по подаче, например [“Warm and natural”].

voice_settings.pitch

integer

Изменение высоты тона, от -12 до 12. По умолчанию 0.Диапазон: от `-12` до `12`

voice_settings.similarity_boost

boolean

Только для клонированных голосов. Установите true, чтобы речь была ближе к клонированному голосу. По умолчанию false.

voice_settings.speed

number

Множитель скорости речи, от 0.5 до 2.0. По умолчанию 1.0.Диапазон: от `0.5` до `2`

voice_settings.volume

number

Множитель громкости, от 0.5 до 2.0. По умолчанию 1.0.Диапазон: от `0.5` до `2`

voice_id

string

обязательно

Голос: идентификатор предустановленного голоса из <https://docs.byteplus.com/en/docs/byteplusvoice/voicelist-3-0> (только буквы, цифры, `_` и `-`, при этом хотя бы одна буква или цифра). Router помещает его в путь запроса BytePlus.

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/byteplus/dola-seed-tts-3.0/openapi.json`; это тот же документ, по которому он проверяет вызов перед отправкой запроса провайдеру.

### Выходы

text/plain

string

Выход Comfy Router для BytePlus Seed TTS 3.0: собственный ответ BytePlus, возвращаемый без изменений. Это JSON с разделителем-переводом строки, по одному JSON-объекту на строку: строка `ready`, одна или несколько строк `audio` с base64-фрагментами аудио, необязательные строки `alignment` и строка `final`. Декодируйте каждый фрагмент `audio` и добавляйте байты по порядку. Router не переразмещает аудио. Router удерживает не более примерно 168 МБ одного ответа. Более длинный ответ завершается ошибкой 502, и Comfy не тарифицирует его (см. `output_format`).

## Примеры

### Входы
    
    
    {
      "language_code": "en",
      "text": "Hello from Comfy Router.",
      "voice_id": "multi_female_xinwenjieshuonv_v3_uranus_bigtts"
    }
    

### Выходы

Ответ в формате, отличном от JSON: содержимое `string`, а не документ JSON, возвращается с типом `text/plain`, поэтому примера JSON для показа нет. `Content-Type` и кодировка ответа соответствуют запросу, как описано в схеме выходных данных выше.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code)

[Video Edit Replace Background](https://docs.comfy.org/ru/development/comfy-router/models/bria/video-edit-replace-background/code)[Dreamina Seedance 2.0 260128](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code)
