---
url: https://docs.comfy.org/ru/development/comfy-router/models/quiver/arrow-2-telos/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Arrow 2 Telos \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:52.761927+00:00
---

# Использовать Arrow 2 Telos с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/quiver/arrow-2-telos/code/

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



Quiver

# Использовать Arrow 2 Telos с Comfy Router

Копировать страницуКопировать страницу

Вызов quiver/arrow-2-telos через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `quiver/arrow-2-telos`, предоставляемой Comfy Router от Quiver. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL: тот же вызов напрямую по HTTP. **ID модели:** `quiver/arrow-2-telos` **Эндпоинт:** `POST https://api.comfy.org/v2/models/quiver/arrow-2-telos`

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
            "quiver/arrow-2-telos",
            {
                "n": 1,
                "prompt": "A single red maple leaf on a plain white background.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("quiver/arrow-2-telos", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/quiver/arrow-2-telos \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/quiver/arrow-2-telos/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирают, когда он готов, из этого процесса или из любого другого. В разделе [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описаны статус, отмена и получение результата.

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
                "quiver/arrow-2-telos",
                {
                    "n": 1,
                    "prompt": "A single red maple leaf on a plain white background.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать до завершения запроса, выдерживая паузу Retry-After, указанную сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера: то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("quiver/arrow-2-telos", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать до завершения запроса, выдерживая паузу Retry-After, указанную сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/quiver/arrow-2-telos/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    
    # 2. Опрос до статуса COMPLETED с ожиданием Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/quiver/arrow-2-telos/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/quiver/arrow-2-telos/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

instructions

string

Дополнительные указания по стилю или форматированию

max_output_tokens

integer

Максимальное количество выходных токеновДиапазон: от `1` до `131072`

model

string

Идентификатор модели для генерации SVG

n

integer

по умолчанию:"1"

Количество генерируемых SVGДиапазон: от `1` до `16`

presence_penalty

number

по умолчанию:"0"

Штраф за токены, уже присутствовавшие в предыдущем выводе. Игнорируется в `arrow-2-telos`, который не принимает параметры выборки; поле удаляется из запроса перед его перенаправлением, без ошибки.Диапазон: от `-2` до `2`

prompt

string

обязательно

Текстовое описание желаемого вывода SVG

references

object | string (uri)[]

Необязательные референсные изображения для задания стиля и композиции. Принимает объект с URL, объект с base64 или сокращённую строку с URL. Ограничения времени выполнения зависят от модели.

temperature

number

по умолчанию:"1"

Температура выборки. Игнорируется в `arrow-2-telos`, который не принимает параметры выборки; поле удаляется из запроса перед его перенаправлением, без ошибки.Диапазон: от `0` до `2`

top_p

number

по умолчанию:"1"

Вероятность нуклеусной выборки. Игнорируется в `arrow-2-telos`, который не принимает параметры выборки; поле удаляется из запроса перед его перенаправлением, без ошибки.Диапазон: от `0` до `1`

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/quiver/arrow-2-telos/openapi.json`, того же документа, по которому проверяется вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

created

integer

обязательно

Unix-время создания

credits

integer

Стоимость в кредитах для моделей с фиксированной ценой, таких как arrow-1.1. Не указывается для моделей с оплатой по токенам, таких как arrow-2, которые сообщают измеренные суммарные значения токенов в usage.Диапазон: от `0` до `…`

data

object[]

обязательно

data[].mime_type

string

обязательно

MIME-тип выводаВозможные значения: `image/svg+xml`

data[].svg

string

обязательно

Необработанная разметка SVG

id

string

обязательно

Уникальный идентификатор генерации

usage

object

Суммарные значения токенов для моделей с оплатой по токенам, таких как arrow-2. Модели с фиксированной ценой могут сообщать здесь нули.

usage.input_tokens

integer

Количество входных токенов для моделей с оплатой по токенам.Диапазон: от `0` до `…`

usage.output_tokens

integer

Количество выходных токенов для моделей с оплатой по токенам.Диапазон: от `0` до `…`

usage.total_tokens

integer

Общее количество токенов для моделей с оплатой по токенам.Диапазон: от `0` до `…`

## Примеры

### Входы
    
    
    {
      "n": 1,
      "prompt": "A single red maple leaf on a plain white background."
    }
    

### Выходы
    
    
    {
      "created": 1767225600,
      "data": [
        {
          "mime_type": "image/svg+xml",
          "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 64 64\"><path d=\"M32 4 44 28 60 30 48 42 52 60 32 50 12 60 16 42 4 30 20 28Z\"/></svg>"
        }
      ],
      "id": "svg_018f2c7a4b1e7c3d9a056e2f8b41d0c9",
      "usage": {
        "input_tokens": 180,
        "output_tokens": 240,
        "total_tokens": 420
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/quiver/arrow-2-telos/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/quiver/arrow-2-telos/code)

[P Video Upscale](https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-upscale/code)[Arrow 2](https://docs.comfy.org/ru/development/comfy-router/models/quiver/arrow-2/code)
