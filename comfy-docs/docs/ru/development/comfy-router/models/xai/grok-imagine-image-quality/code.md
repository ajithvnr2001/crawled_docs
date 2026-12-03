---
url: https://docs.comfy.org/ru/development/comfy-router/models/xai/grok-imagine-image-quality/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Grok Imagine Image Quality \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:06.235391+00:00
---

# Использовать Grok Imagine Image Quality с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/xai/grok-imagine-image-quality/code/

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

# Использовать Grok Imagine Image Quality с Comfy Router

Копировать страницуКопировать страницу

Вызов xai/grok-imagine-image-quality через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочная документация по API для `xai/grok-imagine-image-quality`, предоставляемой Comfy Router от xAI. **Вход:** изображение, текст · **Выход:** изображение

xAI вывела `grok-imagine-image-quality` из эксплуатации 2 ноября 2026 года. Теперь запросы обслуживаются моделью `grok-imagine-image-2.0` в низком качестве. См. [уведомление о миграции от xAI](https://docs.x.ai/developers/migration/imagine-image-quality-nov-2).

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL: это тот же вызов по обычному HTTP. **ID модели:** `xai/grok-imagine-image-quality` **Эндпоинт:** `POST https://api.comfy.org/v2/models/xai/grok-imagine-image-quality`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "xai/grok-imagine-image-quality",
            {
                "n": 1,
                "prompt": "A single red maple leaf on a plain white background.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("xai/grok-imagine-image-quality", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/xai/grok-imagine-image-quality \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/xai/grok-imagine-image-quality/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "xai/grok-imagine-image-quality",
                {
                    "n": 1,
                    "prompt": "A single red maple leaf on a plain white background.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("xai/grok-imagine-image-quality", {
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
    curl https://api.comfy.org/v2/models/xai/grok-imagine-image-quality/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/xai/grok-imagine-image-quality/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/xai/grok-imagine-image-quality/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"auto\""

Соотношение сторон сгенерированного изображения. По умолчанию auto: автоматический выбор лучшего соотношения для промпта.Возможные значения: `1:1`, `3:4`, `4:3`, `9:16`, `16:9`, `2:3`, `3:2`, `9:19.5`, `19.5:9`, `9:20`, `20:9`, `1:2`, `2:1`, `auto`

model

string

по умолчанию:"\"grok-imagine-image\""

Используемая модель. Поддерживаются: grok-imagine-image (по умолчанию), grok-imagine-image-pro, grok-imagine-image-quality, grok-imagine-image-2.0. Устаревшие идентификаторы -beta преобразуются в свои GA-модели.

n

integer

по умолчанию:"1"

Количество генерируемых изображенийДиапазон: от `1` до `10`

prompt

string

обязательно

Промпт для генерации изображения

quality

string

Качество выходного изображения. Для grok-imagine-image-2.0 это выбирает ценовой уровень: low, medium или auto (значение xAI по умолчанию, если поле опущено; auto использует low для генерации и medium для редактирования). Другие модели это поле игнорируют.Возможные значения: `low`, `medium`, `high`, `auto`

resolution

string

по умолчанию:"\"1k\""

Разрешение сгенерированного изображения. По умолчанию 1k.Возможные значения: `1k`, `2k`

response_format

string

по умолчанию:"\"url\""

Формат ответа, в котором возвращается изображение. Может быть url или b64_json. Comfy приводит это значение к `url` в исходящем запросе, как при отправке через Comfy Router (`POST /v2/models/xai/{model}`), так и на этом маршруте `/proxy/`, потому что результаты изображений в любом случае отдаются как переразмещённые URL. Поэтому значение ВНУТРИ перечисления принимается и игнорируется: отправьте `url` или `b64_json` либо опустите поле, и ответ будет одинаковым. Значение ВНЕ перечисления (за исключением вариантов написания UNSET, которые распознаёт каждая поверхность, они описаны далее) ОТКЛОНЯЕТСЯ, а не приводится, на ОБЕИХ поверхностях, и различается только форма отказа: этот маршрут `/proxy/` отвечает `400` при входе, а отправка через Router `POST /v2/models/xai/{model}` возвращает `422` для этого поля, как того требует опубликованное здесь перечисление, ещё до любого обращения к партнёру. Поверхности различаются тем, что считается UNSET. На этом маршруте `/proxy/` опущенное поле, явный `null` и `""` означают unset и приводятся, как любое принятое значение. Отправка через Router обеспечивает строгое соблюдение перечисления в том виде, в каком оно опубликовано, поэтому `null` и `""` там являются недопустимыми, как и любое другое недопустимое значение: ОПУСТИТЕ поле, чтобы оставить его unset на этой поверхности.Возможные значения: `url`, `b64_json`

size

string

Размер изображения (не поддерживается)

style

string

Стиль изображения (не поддерживается)

user

string

Уникальный идентификатор, представляющий вашего конечного пользователя; он помогает xAI отслеживать и выявлять злоупотребления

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

Список входных изображений для редактирования с несколькими референсами. Взаимоисключающий с image. Если передано несколько изображений, ссылайтесь на них в промпте как <IMAGE_0>, <IMAGE_1> и т. д.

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

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/xai/grok-imagine-image-quality/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос достигнет провайдера.

### Выходы

block_reason

string

Если запрос заблокирован входной модерацией, содержит причину блокировки

data

object[]

Список объектов сгенерированных изображений

data[].b64_json

string

Строковое представление сгенерированного изображения в кодировке base64 в формате jpeg (если response_format равен b64_json)

data[].mime_type

string

MIME-тип сгенерированного изображения (например, image/png, image/jpeg, image/webp).

data[].url

string

URL сгенерированного изображения (если response_format равен url)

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/xai/grok-imagine-image-quality/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/xai/grok-imagine-image-quality/code)

[Grok Imagine Image Pro](https://docs.comfy.org/ru/development/comfy-router/models/xai/grok-imagine-image-pro/code)[Grok Imagine Image](https://docs.comfy.org/ru/development/comfy-router/models/xai/grok-imagine-image/code)
