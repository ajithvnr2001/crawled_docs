---
url: https://docs.comfy.org/ru/development/comfy-router/models/stability/sdxl-1-0-masking/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Sdxl 1.0 Masking \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:57.590735+00:00
---

# Использовать Sdxl 1.0 Masking с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/stability/sdxl-1-0-masking/code/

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

# Использовать Sdxl 1.0 Masking с Comfy Router

Копировать страницуКопировать страницу

Вызов stability/sdxl-1.0-masking через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `stability/sdxl-1.0-masking`, предоставляемого Comfy Router от Stability. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `stability/sdxl-1.0-masking` **Эндпоинт:** `POST https://api.comfy.org/v2/models/stability/sdxl-1.0-masking`

  * Дождаться результата

  * Очередь и получение результата позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    with Comfy() as client:
        result = client.models.run(
            "stability/sdxl-1.0-masking",
            {
                "init_image": "https://storage.googleapis.com/example-bucket/source.png",
                "mask_image": "https://storage.googleapis.com/example-bucket/mask.png",
                "mask_source": "MASK_IMAGE_WHITE",
                "seed": 12345,
                "text_prompts": [
                    {
                        "text": "a lighthouse on a cliff at sunset, oil painting",
                    },
                ],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("stability/sdxl-1.0-masking", {
      init_image: "https://storage.googleapis.com/example-bucket/source.png",
      mask_image: "https://storage.googleapis.com/example-bucket/mask.png",
      mask_source: "MASK_IMAGE_WHITE",
      seed: 12345,
      text_prompts: [
        {
          text: "a lighthouse on a cliff at sunset, oil painting",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/stability/sdxl-1.0-masking \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"init_image\": \"https://storage.googleapis.com/example-bucket/source.png\", \"mask_image\": \"https://storage.googleapis.com/example-bucket/mask.png\", \"mask_source\": \"MASK_IMAGE_WHITE\", \"seed\": 12345, \"text_prompts\": [{\"text\":\"a lighthouse on a cliff at sunset, oil painting\"}]}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/stability/sdxl-1.0-masking/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "stability/sdxl-1.0-masking",
                {
                    "init_image": "https://storage.googleapis.com/example-bucket/source.png",
                    "mask_image": "https://storage.googleapis.com/example-bucket/mask.png",
                    "mask_source": "MASK_IMAGE_WHITE",
                    "seed": 12345,
                    "text_prompts": [
                        {
                            "text": "a lighthouse on a cliff at sunset, oil painting",
                        },
                    ],
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать до завершения запроса, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("stability/sdxl-1.0-masking", {
      init_image: "https://storage.googleapis.com/example-bucket/source.png",
      mask_image: "https://storage.googleapis.com/example-bucket/mask.png",
      mask_source: "MASK_IMAGE_WHITE",
      seed: 12345,
      text_prompts: [
        {
          text: "a lighthouse on a cliff at sunset, oil painting",
        },
      ],
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать до завершения запроса, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // То же значение, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/stability/sdxl-1.0-masking/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"init_image\": \"https://storage.googleapis.com/example-bucket/source.png\", \"mask_image\": \"https://storage.googleapis.com/example-bucket/mask.png\", \"mask_source\": \"MASK_IMAGE_WHITE\", \"seed\": 12345, \"text_prompts\": [{\"text\":\"a lighthouse on a cliff at sunset, oil painting\"}]}"
    
    # 2. Опрашивать, пока статус не станет COMPLETED, выдерживая Retry-After секунд из каждого ответа.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/stability/sdxl-1.0-masking/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/stability/sdxl-1.0-masking/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

cfg_scale

number

Насколько строго изображение следует промпту. По умолчанию 7.Диапазон: от `0` до `35`

clip_guidance_preset

string

Предустановка CLIP guidance от Stability, например `NONE`.

extras

object

Принимается для совместимости и игнорируется.

init_image

string (uri)

обязательно

URL ресурса исходного изображения, подписанный Comfy.Формат: `uri`

mask_image

string (uri)

URL ресурса маски, подписанный Comfy. Обязателен с MASK_IMAGE_WHITE и MASK_IMAGE_BLACK, отклоняется с INIT_IMAGE_ALPHA.Формат: `uri`

mask_source

string

обязательно

Откуда берется маска. MASK_IMAGE_WHITE и MASK_IMAGE_BLACK читают `mask_image`, перекрашивая его белые или черные пиксели; INIT_IMAGE_ALPHA читает альфа-канал `init_image`.Возможные значения: `MASK_IMAGE_WHITE`, `MASK_IMAGE_BLACK`, `INIT_IMAGE_ALPHA`

sampler

string

Имя сэмплера Stability, например `K_DPMPP_2M`.

samples

integer

Количество изображений для генерации. По умолчанию 1. За каждое возвращенное изображение взимается плата.Диапазон: от `1` до `10`

seed

integer

Seed для всего пакета. 0 или отсутствие значения выбирает случайный seed.Диапазон: от `0` до `…`

steps

integer

Шаги диффузии. По умолчанию 30.Диапазон: от `10` до `30`

style_preset

string

Стилевой пресет Stability, например `photographic`.

text_prompts

object[]

обязательно

Промпты, каждый с необязательным весом. Отрицательный вес делает его негативным промптом.

text_prompts[].text

string

обязательно

text_prompts[].weight

number

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/stability/sdxl-1.0-masking/openapi.json`, того же документа, по которому он проверяет вызов перед тем, как запрос достигает провайдера.

### Выходы

finish_reason

string

обязательно

Всегда SUCCESS при 200.

image

string (uri)

обязательно

URL (первого) PNG-изображения, подписанный Comfy, действителен до 24 часов.Формат: `uri`

images

string (uri)[]

Только для SDXL, когда возвращено более одного изображения. Каждый URL изображения, подписанный Comfy, в порядке вывода, каждый действителен до 24 часов.

seed

integer

обязательно

Seed, с которым было сгенерировано изображение.

## Примеры

### Входы
    
    
    {
      "init_image": "https://storage.googleapis.com/example-bucket/source.png",
      "mask_image": "https://storage.googleapis.com/example-bucket/mask.png",
      "mask_source": "MASK_IMAGE_WHITE",
      "seed": 12345,
      "text_prompts": [
        {
          "text": "a lighthouse on a cliff at sunset, oil painting"
        }
      ]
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/stability/sdxl-1-0-masking/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/stability/sdxl-1-0-masking/code)

[Sdxl 1.0 Image To Image](https://docs.comfy.org/ru/development/comfy-router/models/stability/sdxl-1-0-image-to-image/code)[Sdxl 1.0 Text To Image](https://docs.comfy.org/ru/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code)
