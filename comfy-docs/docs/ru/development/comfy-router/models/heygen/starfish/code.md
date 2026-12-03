---
url: https://docs.comfy.org/ru/development/comfy-router/models/heygen/starfish/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Starfish \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:42.177284+00:00
---

# Использовать Starfish с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/heygen/starfish/code/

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



HeyGen

# Использовать Starfish с Comfy Router

Копировать страницуКопировать страницу

Вызов heygen/starfish через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `heygen/starfish`, который предоставляет Comfy Router от HeyGen. **Вход:** Текст · **Выход:** Аудио

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `heygen/starfish` **Эндпоинт:** `POST https://api.comfy.org/v2/models/heygen/starfish`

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
            "heygen/starfish",
            {
                "text": "Hello from Comfy. This voice is generated with the HeyGen Starfish engine.",
                "voice_id": "d2f4f24783d04e22ab49ee8fdc3715e0",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("heygen/starfish", {
      text: "Hello from Comfy. This voice is generated with the HeyGen Starfish engine.",
      voice_id: "d2f4f24783d04e22ab49ee8fdc3715e0",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/heygen/starfish \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"text\": \"Hello from Comfy. This voice is generated with the HeyGen Starfish engine.\", \"voice_id\": \"d2f4f24783d04e22ab49ee8fdc3715e0\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/heygen/starfish/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "heygen/starfish",
                {
                    "text": "Hello from Comfy. This voice is generated with the HeyGen Starfish engine.",
                    "voice_id": "d2f4f24783d04e22ab49ee8fdc3715e0",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился с ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("heygen/starfish", {
      text: "Hello from Comfy. This voice is generated with the HeyGen Starfish engine.",
      voice_id: "d2f4f24783d04e22ab49ee8fdc3715e0",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился с ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/heygen/starfish/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"text\": \"Hello from Comfy. This voice is generated with the HeyGen Starfish engine.\", \"voice_id\": \"d2f4f24783d04e22ab49ee8fdc3715e0\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/heygen/starfish/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/heygen/starfish/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input_type

string

Тип входа: ‘text’ для обычного текста, ‘ssml’ для разметки SSML. По умолчанию используется ‘text’

language

string

Базовый код языка (например, ‘en’). Если не указан, определяется автоматически из текста

locale

string

Тег локализации BCP-47 (например, ‘en-US’). Если задан, язык выводится из локализации

speed

number

Множитель скорости (0.5-2.0)Диапазон: от `0.5` до `2`Формат: `double`

text

string

обязательно

Текст для синтеза (1-5000 символов)

voice_id

string

обязательно

ID голоса, который нужно использовать. Голос должен поддерживать движок starfish

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/heygen/starfish/openapi.json`, того же документа, по которому он проверяет вызов ДО того, как запрос достигнет провайдера.

### Выходы

data

object

обязательно

Полезная нагрузка успешного ответа HeyGen на синтез речи

data.audio_url

string

обязательно

URL сгенерированного аудиофайла

data.duration

number

Длительность аудио в секундахФормат: `double`

data.request_id

string

Уникальный идентификатор этого запроса на генерацию

data.word_timestamps

object[]

Данные о времени на уровне отдельных слов

data.word_timestamps[].end

number

Время окончания в секундахФормат: `double`

data.word_timestamps[].start

number

Время начала в секундахФормат: `double`

data.word_timestamps[].word

string

Слово

## Примеры

### Входы
    
    
    {
      "text": "Hello from Comfy. This voice is generated with the HeyGen Starfish engine.",
      "voice_id": "d2f4f24783d04e22ab49ee8fdc3715e0"
    }
    

### Выходы
    
    
    {
      "data": {
        "audio_url": "https://example.invalid/heygen/starfish/speech.mp3",
        "duration": 12.5,
        "request_id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/heygen/starfish/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/heygen/starfish/code)

[Nano Banana Pro](https://docs.comfy.org/ru/development/comfy-router/models/google/nano-banana-pro/code)[Higgsfield Genjutsu Motion Transfer V1.0](https://docs.comfy.org/ru/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code)
