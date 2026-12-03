---
url: https://docs.comfy.org/ru/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c MiniMax H3 Image Highspeed \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:47.459580+00:00
---

# Использовать MiniMax H3 Image Highspeed с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code/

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



MiniMax

# Использовать MiniMax H3 Image Highspeed с Comfy Router

Копировать страницуКопировать страницу

Вызов minimax/minimax-h3-image-highspeed через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `minimax/minimax-h3-image-highspeed`, предоставляемому Comfy Router от MiniMax. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `minimax/minimax-h3-image-highspeed` **Эндпоинт:** `POST https://api.comfy.org/v2/models/minimax/minimax-h3-image-highspeed`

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
            "minimax/minimax-h3-image-highspeed",
            {
                "area": "1K",
                "prompt": "A single red maple leaf resting on a plain white background.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("minimax/minimax-h3-image-highspeed", {
      area: "1K",
      prompt: "A single red maple leaf resting on a plain white background.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/minimax/minimax-h3-image-highspeed \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"area\": \"1K\", \"prompt\": \"A single red maple leaf resting on a plain white background.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/minimax/minimax-h3-image-highspeed/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "minimax/minimax-h3-image-highspeed",
                {
                    "area": "1K",
                    "prompt": "A single red maple leaf resting on a plain white background.",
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
    const handle = await comfy.models.submit("minimax/minimax-h3-image-highspeed", {
      area: "1K",
      prompt: "A single red maple leaf resting on a plain white background.",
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
    curl https://api.comfy.org/v2/models/minimax/minimax-h3-image-highspeed/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"area\": \"1K\", \"prompt\": \"A single red maple leaf resting on a plain white background.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд из каждого ответа.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/minimax/minimax-h3-image-highspeed/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока она ещё выполняется.
    curl https://api.comfy.org/v2/models/minimax/minimax-h3-image-highspeed/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

area

string

Уровень площади выходного изображения, когда `size` опущен или равен `auto`. Одно из значений: `1K`, `2K`, `4K` (по умолчанию).

aspect_ratio

string

Соотношение сторон выходного изображения, когда `size` опущен или равен `auto`. `auto` (по умолчанию) или `X:Y` в диапазоне от 1:3 до 3:1, например `16:9`.

disable_prompt_enhanced

boolean

по умолчанию:"false"

Отключает улучшение промпта от MiniMax. Требует фиксированный `size` или `aspect_ratio` в формате `X:Y`.

images

object[]

Необязательные референсные изображения. Если они переданы, запрос выполняется как редактирование изображения, точно так же, как на маршруте edits.

images[].image_url

string

обязательно

Публичный URL http(s) или URI `data:image/<format>;base64,`. JPEG, PNG, WEBP, HEIC или HEIF, каждая сторона от 128 до 8192 px, длинная сторона не более чем в 4 раза больше короткой.

model

string

Имя модели. `MiniMax-H3-Image` или `MiniMax-H3-Image-Highspeed`. Вызывающие через Router могут опустить это поле или отправить null; Router подставляет модель, выбранную путём запроса.

n

integer

по умолчанию:"1"

Количество изображений. Входные токены списываются один раз за изображение.Диапазон: от `1` до `10`

output_compression

integer

Качество сжатия для `jpeg` и `webp`, по умолчанию 95.Диапазон: от `0` до `100`

output_format

string

Формат выходного изображения. Одно из значений: `png`, `jpeg`, `jpg` (по умолчанию), `webp`.

prompt

string

обязательно

Текстовое описание изображения. Вместе с `images` это описание редактирования; референсные изображения это изображение 1, изображение 2 и так далее, в порядке массива.

size

string

Размер выходного изображения: `auto` (по умолчанию) или `WIDTHxHEIGHT`, например `2720x1536`. Фиксированный размер должен иметь площадь от 655,360 до 20,000,000 пикселей и соотношение сторон от 1:3 до 3:1, а также не может сочетаться с `aspect_ratio` или `area`.

Создано из схемы, которую Router отдаёт по адресу `GET /v2/models/minimax/minimax-h3-image-highspeed/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

created

integer

Формат: `int64`

data

object[]

data[].error

object

Присутствует только тогда, когда это изображение завершилось ошибкой или не было выдано.

data[].error.code

string

data[].error.message

string

data[].revised_prompt

string

Промпт, который MiniMax использовал для этого изображения.

data[].size

string

Фактический размер изображения в формате `WIDTHxHEIGHT`.

data[].url

string

URL сгенерированного изображения. Срок его действия ограничен, поэтому скачайте изображение.

output_format

string

request_id

string

usage

object

Использование токенов успешными изображениями. На нём основано выставление счетов.

usage.generated_images

integer

usage.input_tokens

integer

usage.input_tokens_details

object

usage.input_tokens_details.image_tokens

integer

usage.input_tokens_details.text_tokens

integer

usage.output_tokens

integer

usage.output_tokens_details

object

usage.output_tokens_details.image_tokens

integer

usage.total_tokens

integer

## Примеры

### Входы
    
    
    {
      "area": "1K",
      "prompt": "A single red maple leaf resting on a plain white background."
    }
    

### Выходы
    
    
    {
      "created": 1794300000,
      "data": [
        {
          "size": "1024x1024",
          "url": "https://example.invalid/minimax/minimax-h3-image/generated.jpg"
        }
      ],
      "output_format": "jpeg",
      "request_id": "06a1b2c3d4e5f60718293a4b5c6d7e8f",
      "usage": {
        "generated_images": 1,
        "input_tokens": 10,
        "input_tokens_details": {
          "image_tokens": 0,
          "text_tokens": 10
        },
        "output_tokens": 1024,
        "output_tokens_details": {
          "image_tokens": 1024
        },
        "total_tokens": 1034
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)

[Rigging](https://docs.comfy.org/ru/development/comfy-router/models/meshy/rigging/code)[Изображение MiniMax H3](https://docs.comfy.org/ru/development/comfy-router/models/minimax/minimax-h3-image/code)
