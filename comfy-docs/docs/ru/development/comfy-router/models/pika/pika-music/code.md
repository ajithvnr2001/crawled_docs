---
url: https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-music/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c \u043c\u0443\u0437\u044b\u043a\u0443 Pika \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:51.363590+00:00
---

# Использовать музыку Pika с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-music/code/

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



Pika

# Использовать музыку Pika с Comfy Router

Копировать страницуКопировать страницу

Вызов pika/pika-music через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `pika/pika-music`, предоставляемый Comfy Router от Pika. **Вход:** Текст, Аудио · **Выход:** Аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `pika/pika-music` **Эндпоинт:** `POST https://api.comfy.org/v2/models/pika/pika-music`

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
            "pika/pika-music",
            {
                "duration": 30,
                "mode": "text_to_music",
                "prompt": "warm lo-fi hip hop with soft piano and vinyl crackle",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("pika/pika-music", {
      duration: 30,
      mode: "text_to_music",
      prompt: "warm lo-fi hip hop with soft piano and vinyl crackle",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pika/pika-music \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 30, \"mode\": \"text_to_music\", \"prompt\": \"warm lo-fi hip hop with soft piano and vinyl crackle\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/pika/pika-music/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "pika/pika-music",
                {
                    "duration": 30,
                    "mode": "text_to_music",
                    "prompt": "warm lo-fi hip hop with soft piano and vinyl crackle",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который называет сервер.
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
    const handle = await comfy.models.submit("pika/pika-music", {
      duration: 30,
      mode: "text_to_music",
      prompt: "warm lo-fi hip hop with soft piano and vinyl crackle",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который называет сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/pika/pika-music/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 30, \"mode\": \"text_to_music\", \"prompt\": \"warm lo-fi hip hop with soft piano and vinyl crackle\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pika/pika-music/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/pika/pika-music/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

clean_reference_audio

boolean

по умолчанию:"false"

Очистить референсное аудио перед использованием.

duration

number

по умолчанию:"30"

Длительность музыки в секундах, от 10 до 360.Диапазон: от `10` до `360`

lyrics

string

Текст песни для исполнения.

mode

string

по умолчанию:"\"text_to_music\""

Режим генерации: text_to_music, voice_conditioned_text_to_music или music_cover.Возможные значения: `text_to_music`, `voice_conditioned_text_to_music`, `music_cover`

prompt

string

обязательно

Описание музыки.

reference_audio

string

URL голосового референса. Для него нужно установить `voice_consent_attested` в true.

rewrite_prompt

boolean

по умолчанию:"false"

Развернуть короткий промпт с помощью модели перед генерацией.

seed

integer

по умолчанию:"-1"

Сид для воспроизводимого результата, от -1 до 2147483647. Значение -1 выбирает случайный сид.Диапазон: от `-1` до `2147483647`

source_audio

string

URL исходной песни для `music_cover`.

voice_consent_attested

boolean

по умолчанию:"false"

Подтверждает, что у вызывающей стороны есть права на клонирование голоса в `reference_audio`.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/pika/pika-music/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

error

object

Заполняется для задачи в состоянии `failed`.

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

Запись каталога Pika, по которой выполнялась задача.

output

object

Медиафайлы завершённой задачи, задаются, когда `status` равен `completed`.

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

Единицы использования, которые Pika указала для задачи.

## Примеры

### Входы
    
    
    {
      "duration": 30,
      "mode": "text_to_music",
      "prompt": "warm lo-fi hip hop with soft piano and vinyl crackle"
    }
    

### Выходы
    
    
    {
      "id": "media_2d8e4b71-9c05-4f3a-b6d2-81e7a5c09f44",
      "output": {
        "audio": {
          "content_type": "audio/mpeg",
          "url": "https://example.invalid/pika/audio.mp3"
        },
        "media_type": "audio"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/pika/pika-music/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/pika/pika-music/code)

[Pika H3 Flex Text To Video](https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-h3-flex-text-to-video/code)[Pika Soundtrack](https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-soundtrack/code)
