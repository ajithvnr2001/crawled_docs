---
url: https://docs.comfy.org/ru/development/comfy-router/models/xai/grok-imagine-image/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Grok Imagine Image \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:06.425863+00:00
---

# Использовать Grok Imagine Image с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/xai/grok-imagine-image/code/

## На этой странице

Наверх

  * Быстрый старт
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Вход
    * Выход
  * Перед публикацией



xAI

# Использовать Grok Imagine Image с Comfy Router

Копировать страницуКопировать страницу

Вызов xai/grok-imagine-image через Comfy Router: конечная точка, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `xai/grok-imagine-image`, предоставляемого Comfy Router от xAI. **Вход:** изображение, текст · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `xai/grok-imagine-image` **Эндпоинт:** `POST https://api.comfy.org/v2/models/xai/grok-imagine-image`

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
            "xai/grok-imagine-image",
            {
                "n": 1,
                "prompt": "A single red maple leaf on a plain white background.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("xai/grok-imagine-image", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/xai/grok-imagine-image \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/xai/grok-imagine-image/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "xai/grok-imagine-image",
                {
                    "n": 1,
                    "prompt": "A single red maple leaf on a plain white background.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("xai/grok-imagine-image", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/xai/grok-imagine-image/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/xai/grok-imagine-image/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/xai/grok-imagine-image/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"auto\""

Соотношение сторон сгенерированного изображения. По умолчанию auto, чтобы автоматически выбрать лучшее соотношение для промпта.Возможные значения: `1:1`, `3:4`, `4:3`, `9:16`, `16:9`, `2:3`, `3:2`, `9:19.5`, `19.5:9`, `9:20`, `20:9`, `1:2`, `2:1`, `auto`

model

string

по умолчанию:"\"grok-imagine-image\""

Модель, которую нужно использовать. Поддерживаются: grok-imagine-image (по умолчанию), grok-imagine-image-pro, grok-imagine-image-quality, grok-imagine-image-2.0. Устаревшие идентификаторы -beta являются псевдонимами своих GA-моделей.

n

integer

по умолчанию:"1"

Количество изображений для генерацииДиапазон: от `1` до `10`

prompt

string

обязательно

Промпт для генерации изображения

quality

string

Качество выходного изображения. Для grok-imagine-image-2.0 оно выбирает ценовой уровень: low, medium или auto (значение xAI по умолчанию, когда поле не указано; auto соответствует low для генерации и medium для редактирования). Другие модели его игнорируют.Возможные значения: `low`, `medium`, `high`, `auto`

resolution

string

по умолчанию:"\"1k\""

Разрешение сгенерированного изображения. По умолчанию 1k.Возможные значения: `1k`, `2k`

response_format

string

по умолчанию:"\"url\""

Формат ответа, в котором возвращается изображение. Может быть url или b64_json. Comfy приводит это значение к `url` в исходящем запросе (и при диспетчеризации Comfy Router через `POST /v2/models/xai/{model}`, и на этом маршруте `/proxy/`), потому что результаты с изображениями в любом случае отдаются как перехостированные URL. Поэтому значение ВНУТРИ перечисления принимается и игнорируется: отправьте `url`, `b64_json` или опустите поле, и ответ будет одинаковым. Значение ВНЕ перечисления (за исключением вариантов UNSET, которые распознаёт каждая поверхность, о них далее) ОТКЛОНЯЕТСЯ, а не приводится, на ОБЕИХ поверхностях, и различается только форма отказа: этот маршрут `/proxy/` отвечает `400` на входе, а диспетчеризация Router `POST /v2/models/xai/{model}` возвращает `422` для соответствующего поля, которое она обязана вернуть по опубликованному здесь перечислению, ДО любого обращения к партнёру. Поверхности различаются тем, что считается UNSET. На этом маршруте `/proxy/` опущенное поле, явный `null` и `""` означают unset и приводятся, как любое принятое значение. Диспетчеризация Router применяет перечисление ровно в том виде, в каком оно опубликовано, поэтому `null` и `""` там не являются участниками, как и любые другие значения: ОПУСТИТЕ поле, чтобы оставить его unset на этой поверхности.Возможные значения: `url`, `b64_json`

size

string

Размер изображения (не поддерживается)

style

string

Стиль изображения (не поддерживается)

user

string

Уникальный идентификатор вашего конечного пользователя, который помогает xAI отслеживать и выявлять злоупотребления

image

object

Объект входного изображения для эндпоинтов xAI

image.type

string

Тип входного изображенияВозможные значения: `image_url`

image.url

string

обязательно

URL входного изображения (публичный URL или data URI в кодировке base64)

images

object[]

Список входных изображений для редактирования по нескольким референсам. Взаимоисключает поле image. Если передано несколько изображений, ссылайтесь на них в промпте как <IMAGE_0>, <IMAGE_1> и т.д.

images[].type

string

Тип входного изображенияВозможные значения: `image_url`

images[].url

string

обязательно

URL входного изображения (публичный URL или data URI в кодировке base64)

mask

object

Объект входного изображения для эндпоинтов xAI

mask.type

string

Тип входного изображенияВозможные значения: `image_url`

mask.url

string

обязательно

URL входного изображения (публичный URL или data URI в кодировке base64)

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/xai/grok-imagine-image/openapi.json`: того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

block_reason

string

Если запрос был заблокирован входной модерацией, содержит причину блокировки

data

object[]

Список объектов сгенерированных изображений

data[].b64_json

string

Строка в кодировке base64, представляющая сгенерированное изображение в кодировке jpeg (если response_format равно b64_json)

data[].mime_type

string

MIME-тип сгенерированного изображения (например, image/png, image/jpeg, image/webp).

data[].url

string

URL сгенерированного изображения (если response_format равно url)

usage

object

Информация об использовании для запроса генерации изображения

usage.cost_in_usd_ticks

integer

Точная стоимость этого запроса в тиках USD (10,000,000,000 тиков = 1 USD)

## Примеры

### Вход
    
    
    {
      "n": 1,
      "prompt": "A single red maple leaf on a plain white background."
    }
    

### Выход
    
    
    {
      "data": [
        {
          "mime_type": "image/jpeg",
          "url": "https://example.invalid/xai/grok-imagine-image/generated.jpg"
        },
        {
          "mime_type": "image/jpeg",
          "url": "https://example.invalid/xai/grok-imagine-image/generated-2.jpg"
        }
      ],
      "usage": {
        "cost_in_usd_ticks": 200000000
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/xai/grok-imagine-image/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/xai/grok-imagine-image/code)

[Grok Imagine Image Quality](https://docs.comfy.org/ru/development/comfy-router/models/xai/grok-imagine-image-quality/code)[Grok Imagine Video 1.5 Lite](https://docs.comfy.org/ru/development/comfy-router/models/xai/grok-imagine-video-1-5-lite/code)
