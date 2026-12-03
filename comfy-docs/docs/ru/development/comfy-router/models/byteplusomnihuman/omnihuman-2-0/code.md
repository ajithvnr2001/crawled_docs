---
url: https://docs.comfy.org/ru/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Omnihuman 2.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:36.907170+00:00
---

# Использовать Omnihuman 2.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code/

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



Byteplusomnihuman

# Использовать Omnihuman 2.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов byteplusomnihuman/omnihuman-2.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `byteplusomnihuman/omnihuman-2.0`, предоставляемый Comfy Router от Byteplusomnihuman. **Вход:** изображение, аудио, текст · **Выход:** видео + аудио

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Сниппеты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `byteplusomnihuman/omnihuman-2.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/byteplusomnihuman/omnihuman-2.0`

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
            "byteplusomnihuman/omnihuman-2.0",
            {
                "audio_url": "https://example.com/speech.mp3",
                "enable_watermark": False,
                "image_urls": ["https://example.com/portrait.jpg"],
                "prompt": "The person speaks calmly to the camera.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("byteplusomnihuman/omnihuman-2.0", {
      audio_url: "https://example.com/speech.mp3",
      enable_watermark: false,
      image_urls: ["https://example.com/portrait.jpg"],
      prompt: "The person speaks calmly to the camera.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplusomnihuman/omnihuman-2.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_url\": \"https://example.com/speech.mp3\", \"enable_watermark\": false, \"image_urls\": [\"https://example.com/portrait.jpg\"], \"prompt\": \"The person speaks calmly to the camera.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/byteplusomnihuman/omnihuman-2.0/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "byteplusomnihuman/omnihuman-2.0",
                {
                    "audio_url": "https://example.com/speech.mp3",
                    "enable_watermark": False,
                    "image_urls": ["https://example.com/portrait.jpg"],
                    "prompt": "The person speaks calmly to the camera.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("byteplusomnihuman/omnihuman-2.0", {
      audio_url: "https://example.com/speech.mp3",
      enable_watermark: false,
      image_urls: ["https://example.com/portrait.jpg"],
      prompt: "The person speaks calmly to the camera.",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/byteplusomnihuman/omnihuman-2.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_url\": \"https://example.com/speech.mp3\", \"enable_watermark\": false, \"image_urls\": [\"https://example.com/portrait.jpg\"], \"prompt\": \"The person speaks calmly to the camera.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplusomnihuman/omnihuman-2.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока она ещё выполняется.
    curl https://api.comfy.org/v2/models/byteplusomnihuman/omnihuman-2.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

audio_url

string

обязательно

Публичный URL HTTP или HTTPS с аудио речи. WAV или MP3, до 15 МБ, от 4 до 300 секунд. Длительность выходного видео равна длительности этого аудио.

enable_watermark

boolean

Добавляет ли BytePlus водяной знак на видео. Если параметр не указан, BytePlus использует значение true по умолчанию.

image_urls

string[]

обязательно

Ровно один публичный URL HTTP или HTTPS с изображением человека. JPEG, PNG, WEBP, BMP, TIFF, GIF, HEIC или HEIF; до 30 МБ; соотношение сторон (ширина/высота) от 0.4 до 2.5; от 300 до 6000 px по каждой стороне.

prompt

string

Необязательный текст, управляющий сценой, движением и камерой. Китайский, английский, японский, корейский, испанский (мексиканский) или индонезийский.

Создано по схеме, которую Router отдаёт по адресу `GET /v2/models/byteplusomnihuman/omnihuman-2.0/openapi.json`, тому же документу, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

code

integer

10000 при успехе. Любое другое значение означает ошибку.

data

object

data.resp_data

string

Дополнительные данные результата от BytePlus в виде строки JSON. Она может быть пустой; длительность выходного файла здесь не сообщается.

data.status

string

Статус задачи. in_queue и generating означают, что задача в процессе; done означает, что она завершена; not_found, expired, failed и canceled означают терминальную ошибку.

data.video_url

string

URL выходного MP4, когда статус равен done; действителен в течение одного часа.

message

string

request_id

string

time_elapsed

string

## Примеры

### Входы
    
    
    {
      "audio_url": "https://example.com/speech.mp3",
      "enable_watermark": false,
      "image_urls": [
        "https://example.com/portrait.jpg"
      ],
      "prompt": "The person speaks calmly to the camera."
    }
    

### Выходы
    
    
    {
      "code": 10000,
      "data": {
        "resp_data": "",
        "status": "done",
        "video_url": "https://example.invalid/omnihuman/output.mp4"
      },
      "message": "Success"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code)

[Seedream 5.5 261028](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedream-5-5-261028/code)[Swing Choreo](https://docs.comfy.org/ru/development/comfy-router/models/cartwheel/swing-choreo/code)
