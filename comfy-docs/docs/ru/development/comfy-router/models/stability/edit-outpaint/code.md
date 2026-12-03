---
url: https://docs.comfy.org/ru/development/comfy-router/models/stability/edit-outpaint/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Edit Outpaint \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:56.508481+00:00
---

# Использовать Edit Outpaint с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/stability/edit-outpaint/code/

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



Stability

# Использовать Edit Outpaint с Comfy Router

Копировать страницуКопировать страницу

Вызов stability/edit-outpaint через Comfy Router: эндпоинт, форма запроса и ответ, возвращаемый Router.

Копировать страницуКопировать страницу

Справочник по API для `stability/edit-outpaint`, предоставляемый Comfy Router от Stability. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по чистому HTTP. **ID модели:** `stability/edit-outpaint` **Эндпоинт:** `POST https://api.comfy.org/v2/models/stability/edit-outpaint`

  * Дождаться результата

  * Поставить в очередь и забрать результат позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "stability/edit-outpaint",
            {
                "image": "https://storage.googleapis.com/example-bucket/source.png",
                "left": 64,
                "prompt": "a cliff beyond the frame",
                "seed": 12345,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("stability/edit-outpaint", {
      image: "https://storage.googleapis.com/example-bucket/source.png",
      left: 64,
      prompt: "a cliff beyond the frame",
      seed: 12345,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/stability/edit-outpaint \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://storage.googleapis.com/example-bucket/source.png\", \"left\": 64, \"prompt\": \"a cliff beyond the frame\", \"seed\": 12345}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/stability/edit-outpaint/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "stability/edit-outpaint",
                {
                    "image": "https://storage.googleapis.com/example-bucket/source.png",
                    "left": 64,
                    "prompt": "a cliff beyond the frame",
                    "seed": 12345,
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызовет здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("stability/edit-outpaint", {
      image: "https://storage.googleapis.com/example-bucket/source.png",
      left: 64,
      prompt: "a cliff beyond the frame",
      seed: 12345,
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/stability/edit-outpaint/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://storage.googleapis.com/example-bucket/source.png\", \"left\": 64, \"prompt\": \"a cliff beyond the frame\", \"seed\": 12345}"
    
    # 2. Опрашивать, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/stability/edit-outpaint/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Забрать результат. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/stability/edit-outpaint/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

creativity

number

Насколько свободно дорисовывать расширяемую область. По умолчанию 0.5.Диапазон: от `0` до `1`

down

integer

Сколько пикселей добавить снизу. По умолчанию 0.Диапазон: от `0` до `2000`

image

string (uri)

обязательно

Подписанный Comfy URL изображения-источника.Формат: `uri`

left

integer

Сколько пикселей добавить слева. По умолчанию 0. Хотя бы один из параметров left, right, up или down должен быть больше 0.Диапазон: от `0` до `2000`

negative_prompt

string

Принимается, но не применяется. В графе outpainting нет негативного промпта.

output_format

string

Если не указан, используется `png`. `jpeg` и `webp` доступны, только пока в развёртывании включён переключатель форматов вывода stability; иначе они отклоняются с кодом 400 ещё до запуска любой задачи. Формат никогда не влияет на цену.Возможные значения: `png`, `jpeg`, `webp`

prompt

string

Что нарисовать в расширяемой области.

right

integer

Сколько пикселей добавить справа. По умолчанию 0.Диапазон: от `0` до `2000`

seed

integer

Значение 0 или пропущенный параметр означает случайный seed.Диапазон: от `0` до `4294967294`

up

integer

Сколько пикселей добавить сверху. По умолчанию 0.Диапазон: от `0` до `2000`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/stability/edit-outpaint/openapi.json`: это тот же документ, по которому он проверяет вызов, прежде чем запрос доходит до провайдера.

### Выходы

finish_reason

string

обязательно

Всегда SUCCESS при коде 200.

image

string (uri)

обязательно

Подписанный Comfy URL (первого) PNG-изображения, действительный до 24 часов.Формат: `uri`

images

string (uri)[]

Только для SDXL, когда вернулось больше одного изображения. Все подписанные Comfy URL изображений в порядке вывода, каждый действителен до 24 часов.

seed

integer

обязательно

Seed, с которым было сгенерировано изображение.

## Примеры

### Входы
    
    
    {
      "image": "https://storage.googleapis.com/example-bucket/source.png",
      "left": 64,
      "prompt": "a cliff beyond the frame",
      "seed": 12345
    }
    

### Выходы
    
    
    {
      "finish_reason": "SUCCESS",
      "image": "https://example.invalid/stability/image.png",
      "seed": 12345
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/stability/edit-outpaint/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/stability/edit-outpaint/code)

[Edit Inpaint](https://docs.comfy.org/ru/development/comfy-router/models/stability/edit-inpaint/code)[Edit Remove Background](https://docs.comfy.org/ru/development/comfy-router/models/stability/edit-remove-background/code)
