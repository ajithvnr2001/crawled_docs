---
url: https://docs.comfy.org/ru/development/comfy-router/models/tripo/v3-5-20261108-multiview-to-model/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c V3.5 20261108 Multiview To Model \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:54.097947+00:00
---

# Использовать V3.5 20261108 Multiview To Model с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/tripo/v3-5-20261108-multiview-to-model/code/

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



Tripo

# Использовать V3.5 20261108 Multiview To Model с Comfy Router

Копировать страницуКопировать страницу

Вызов tripo/v3.5-20261108-multiview-to-model через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `tripo/v3.5-20261108-multiview-to-model`, предоставляемой Comfy Router от Tripo. **Вход:** Изображение · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `tripo/v3.5-20261108-multiview-to-model` **Эндпоинт:** `POST https://api.comfy.org/v2/models/tripo/v3.5-20261108-multiview-to-model`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    with Comfy() as client:
        result = client.models.run(
            "tripo/v3.5-20261108-multiview-to-model",
            {
                "inputs": ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("tripo/v3.5-20261108-multiview-to-model", {
      inputs: ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tripo/v3.5-20261108-multiview-to-model \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [\"https://example.invalid/tripo/front.png\",\"\",\"https://example.invalid/tripo/back.png\",\"\"]}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/tripo/v3.5-20261108-multiview-to-model/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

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
                "tripo/v3.5-20261108-multiview-to-model",
                {
                    "inputs": ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("tripo/v3.5-20261108-multiview-to-model", {
      inputs: ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/tripo/v3.5-20261108-multiview-to-model/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [\"https://example.invalid/tripo/front.png\",\"\",\"https://example.invalid/tripo/back.png\",\"\"]}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tripo/v3.5-20261108-multiview-to-model/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/tripo/v3.5-20261108-multiview-to-model/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

auto_size

boolean

по умолчанию:"false"

compress

string

export_orientation

string

по умолчанию:"\"+x\""

export_uv

boolean

по умолчанию:"true"

face_limit

integer

generate_parts

boolean

по умолчанию:"false"

geometry_quality

string

по умолчанию:"\"standard\""

inputs

object[]

обязательно

Изображения видов, заданные как объекты с ключами по виду или как четыре позиционных элемента в порядке «спереди, слева, сзади, справа».

model

string

Версия модели Tripo. Не указывайте её или отправьте null при использовании Comfy Router; идентификатор модели выбирает `v3.5-20261108`. Если версия указана, она должна быть `v3.5-20261108`.

model_seed

integer

orientation

string

по умолчанию:"\"default\""

pbr

boolean

по умолчанию:"true"

quad

boolean

по умолчанию:"false"

smart_low_poly

boolean

по умолчанию:"false"

texture

boolean

по умолчанию:"true"

texture_alignment

string

по умолчанию:"\"original_image\""

texture_quality

string

по умолчанию:"\"standard\""

texture_seed

integer

upscale

boolean

по умолчанию:"false"

Выполняет upscale входного изображения с низким разрешением до генерации. Поддерживается только Tripo H3.5.

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/tripo/v3.5-20261108-multiview-to-model/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

code

integer

обязательно

Код конверта ответа Tripo; 0 при успехе.Возможные значения: `0`

data

object

обязательно

data.completed_at

string

data.created_at

string

обязательно

data.credits_consumed

number

Фактические кредиты, израсходованные задачей. Присутствует после финализации статуса; 0 для задач с ошибкой.

data.error_code

integer

data.error_message

string

data.output

object

обязательно

data.progress

integer

обязательно

Диапазон: `0`–`100`

data.status

string

обязательно

Возможные значения: `success`

data.task_id

string

обязательно

data.type

string

обязательно

## Примеры

### Входы
    
    
    {
      "inputs": [
        "https://example.invalid/tripo/front.png",
        "",
        "https://example.invalid/tripo/back.png",
        ""
      ]
    }
    

### Выходы
    
    
    {
      "code": 0,
      "data": {
        "completed_at": "2026-01-01T00:01:00Z",
        "created_at": "2026-01-01T00:00:00Z",
        "credits_consumed": 30,
        "output": {
          "model_url": "https://example.invalid/tripo/out.glb",
          "rendered_image_url": "https://example.invalid/tripo/preview.webp"
        },
        "progress": 100,
        "status": "success",
        "task_id": "t-1",
        "type": "text_to_model"
      }
    }
    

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/tripo/v3-5-20261108-multiview-to-model/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/tripo/v3-5-20261108-multiview-to-model/code)

[V3.5 20261108 Image To Model](https://docs.comfy.org/ru/development/comfy-router/models/tripo/v3-5-20261108-image-to-model/code)[V3.5 20261108 Text To Model](https://docs.comfy.org/ru/development/comfy-router/models/tripo/v3-5-20261108-text-to-model/code)
