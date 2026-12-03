---
url: https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-2-pro-reference/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c P Video 2 Pro Reference \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:52.321490+00:00
---

# Использовать P Video 2 Pro Reference с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-2-pro-reference/code/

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



Pruna

# Использовать P Video 2 Pro Reference с Comfy Router

Копировать страницуКопировать страницу

Вызовите pruna/p-video-2-pro-reference через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `pruna/p-video-2-pro-reference`, обслуживаемый Comfy Router от Pruna. **Вход:** Текст, Изображение, Видео, Аудио · **Выход:** Видео + Аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL — тот же вызов по чистому HTTP. **ID модели:** `pruna/p-video-2-pro-reference` **Эндпоинт:** `POST https://api.comfy.org/v2/models/pruna/p-video-2-pro-reference`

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
            "pruna/p-video-2-pro-reference",
            {
                "input": {
                    "duration": 5,
                    "image": ["https://example.com/woman.png"],
                    "mode": "speed",
                    "prompt": "The woman from the image walks through the market.",
                    "resolution": "768p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("pruna/p-video-2-pro-reference", {
      input: {
        duration: 5,
        image: ["https://example.com/woman.png"],
        mode: "speed",
        prompt: "The woman from the image walks through the market.",
        resolution: "768p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-reference \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"duration\":5,\"image\":[\"https://example.com/woman.png\"],\"mode\":\"speed\",\"prompt\":\"The woman from the image walks through the market.\",\"resolution\":\"768p\"}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/pruna/p-video-2-pro-reference/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "pruna/p-video-2-pro-reference",
                {
                    "input": {
                        "duration": 5,
                        "image": ["https://example.com/woman.png"],
                        "mode": "speed",
                        "prompt": "The woman from the image walks through the market.",
                        "resolution": "768p",
                    },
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
    const handle = await comfy.models.submit("pruna/p-video-2-pro-reference", {
      input: {
        duration: 5,
        image: ["https://example.com/woman.png"],
        mode: "speed",
        prompt: "The woman from the image walks through the market.",
        resolution: "768p",
      },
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
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-reference/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"duration\":5,\"image\":[\"https://example.com/woman.png\"],\"mode\":\"speed\",\"prompt\":\"The woman from the image walks through the market.\",\"resolution\":\"768p\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pruna/p-video-2-pro-reference/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-reference/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Параметры P-Video-2-Pro Reference. Задача оплачивается за каждую секунду возвращённого видео: длительность измеряется по возвращённому файлу и округляется вниз до целой секунды, по тарифу для `resolution` и `mode`. Каждая ссылка тоже оплачивается: каждое изображение (включая `first_frame_image` и `last_frame_image`) один раз, а каждый видео- и аудиофрагмент за каждую секунду его реальной длины, но не более `duration` \+ 0.5 секунды на фрагмент. Ссылки на видео и аудио должны быть публично доступными http(s) URL, поскольку их длина считывается до отправки задачи. Фильтр безопасности включён всегда; значение `enable_safety_filter` в запросе игнорируется.

input.aspect_ratio

string

по умолчанию:"\"16:9\""

adaptive, 16:9, 9:16, 4:3, 3:4, 3:2, 2:3 или 1:1.

input.audio

string[]

URI ссылок на аудио. Не более 3, суммарно 15 секунд.

input.duration

integer

по умолчанию:"5"

Длительность выходного видео в секундах.Диапазон: от `5` до `15`

input.first_frame_image

string

URI изображения первого кадра. Оплачивается как ссылка на изображение.

input.image

string[]

URI ссылок на изображения. Не более 9, включая первый и последний кадры.

input.keep_audio

boolean

по умолчанию:"false"

Использовать единственную ссылку `audio` как звуковую дорожку видео. Требуется ровно одна ссылка на аудио, которая всё равно оплачивается.

input.last_frame_image

string

URI изображения последнего кадра. Оплачивается как ссылка на изображение.

input.mode

string

по умолчанию:"\"speed\""

`speed` или `cost`. Режим задаёт тарифы.

input.prompt

string

обязательно

Текстовый промпт. Также требуется хотя бы одна ссылка на изображение или видео.

input.prompt_upsampler

string

по умолчанию:"\"turbo\""

turbo, max или off.

input.resolution

string

по умолчанию:"\"768p\""

Разрешение выходного видео: 480p, 768p, 1080p, 2k или 4k. 1080p, 2k и 4k апскейлят видео 768p.

input.seed

integer

Seed для воспроизводимой генерации.

input.video

string[]

URI ссылок на видео. Не более 3, от 2 до 15 секунд каждое, суммарно 15 секунд.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/pruna/p-video-2-pro-reference/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос доходит до провайдера.

### Выходы

error

string

Сообщение об ошибке. Присутствует при статусе failed.

generation_url

string

URL готового видео. Присутствует при статусе succeeded.

message

string

Понятное человеку сообщение о ходе выполнения.

moderation

object

Вердикт системы проверки безопасности Pruna. Присутствует при статусе failed, когда модерация содержимого заблокировала предсказание.

moderation.blocked

boolean

Заблокировала ли система проверки безопасности предсказание.

moderation.can_disable

boolean

Связана ли блокировка с фильтром безопасности, который запрос мог бы отключить.

moderation.categories

string[]

Категории политики содержимого, вызвавшие блокировку, например sexual.

moderation.message

string

Понятное человеку краткое описание блокировки.

moderation.phase

string

Что проверялось: input (отправленный запрос) или output (сгенерированное видео).

moderation.reason

string

Понятная человеку причина блокировки.

status

string

Статус предсказания: starting, processing, succeeded, failed или canceled.

## Примеры

### Входы
    
    
    {
      "input": {
        "duration": 5,
        "image": [
          "https://example.com/woman.png"
        ],
        "mode": "speed",
        "prompt": "The woman from the image walks through the market.",
        "resolution": "768p"
      }
    }
    

### Выходы
    
    
    {
      "generation_url": "https://example.invalid/pruna/p-video-2/output.mp4",
      "status": "succeeded"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/pruna/p-video-2-pro-reference/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/pruna/p-video-2-pro-reference/code)

[P Video 2 Pro Avatar](https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-2-pro-avatar/code)[P Video 2](https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-2/code)
