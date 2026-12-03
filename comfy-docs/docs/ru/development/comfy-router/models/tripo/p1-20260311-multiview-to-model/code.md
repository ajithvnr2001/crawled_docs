---
url: https://docs.comfy.org/ru/development/comfy-router/models/tripo/p1-20260311-multiview-to-model/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c P1 20260311 Multiview To Model \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:58.776816+00:00
---

# Использовать P1 20260311 Multiview To Model с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/tripo/p1-20260311-multiview-to-model/code/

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

# Использовать P1 20260311 Multiview To Model с Comfy Router

Копировать страницуКопировать страницу

Вызов tripo/p1-20260311-multiview-to-model через Comfy Router: эндпоинт, структура запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `tripo/p1-20260311-multiview-to-model`, который предоставляет Comfy Router от Tripo. **Вход:** изображение · **Выход:** 3D

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL — это тот же вызов по «сырому» HTTP. **ID модели:** `tripo/p1-20260311-multiview-to-model` **Эндпоинт:** `POST https://api.comfy.org/v2/models/tripo/p1-20260311-multiview-to-model`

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
            "tripo/p1-20260311-multiview-to-model",
            {
                "inputs": ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("tripo/p1-20260311-multiview-to-model", {
      inputs: ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tripo/p1-20260311-multiview-to-model \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [\"https://example.invalid/tripo/front.png\",\"\",\"https://example.invalid/tripo/back.png\",\"\"]}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/tripo/p1-20260311-multiview-to-model/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он будет готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "tripo/p1-20260311-multiview-to-model",
                {
                    "inputs": ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
                },
            )
            print("request_id:", handle.request_id)  # вместе с model ID этого достаточно любому другому процессу
    
            # Опрашивает до завершения запроса, выдерживая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("tripo/p1-20260311-multiview-to-model", {
      inputs: ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
    });
    console.log("requestId:", handle.requestId); // вместе с model ID этого достаточно любому другому процессу
    
    // Опрашивает до завершения запроса, выдерживая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/tripo/p1-20260311-multiview-to-model/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [\"https://example.invalid/tripo/front.png\",\"\",\"https://example.invalid/tripo/back.png\",\"\"]}"
    
    # 2. Опрос до статуса COMPLETED с ожиданием Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tripo/p1-20260311-multiview-to-model/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока она ещё выполняется.
    curl https://api.comfy.org/v2/models/tripo/p1-20260311-multiview-to-model/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

auto_size

БУЛЕВО

по умолчанию:"ложь"

compress

СТРОКА

export_orientation

СТРОКА

по умолчанию:"\"+x\""

export_uv

БУЛЕВО

по умолчанию:"истина"

face_limit

ЦЕЛОЕ

generate_parts

БУЛЕВО

по умолчанию:"ложь"

geometry_quality

СТРОКА

по умолчанию:"\"standard\""

inputs

Объект[]

обязательно

Изображения видов: объекты с ключами видов или четыре позиционных элемента в порядке: спереди, слева, сзади, справа.

model

СТРОКА

Версия модели Tripo. При использовании Comfy Router не указывайте её или отправьте null: версия выбирается по id модели (например, `v3.1-20260211` для `tripo/v3.1-20260211-multiview-to-model`). Рекомендуется её не указывать. Если версия всё же передана, она должна называть версию из id в собственном написании Tripo (например, `P2-20260801` для `tripo/p2-20260801-multiview-to-model`), а не в нижнем регистре, как в id.

model_seed

ЦЕЛОЕ

orientation

СТРОКА

по умолчанию:"\"default\""

pbr

БУЛЕВО

по умолчанию:"истина"

quad

БУЛЕВО

по умолчанию:"ложь"

smart_low_poly

БУЛЕВО

по умолчанию:"ложь"

texture

БУЛЕВО

по умолчанию:"истина"

texture_alignment

СТРОКА

по умолчанию:"\"original_image\""

texture_quality

СТРОКА

по умолчанию:"\"standard\""

texture_seed

ЦЕЛОЕ

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/tripo/p1-20260311-multiview-to-model/openapi.json`; это тот же документ, по которому проверяется вызов до того, как запрос дойдёт до провайдера.

### Выходы

code

ЦЕЛОЕ

обязательно

Код ответа Tripo; 0 при успехе.Возможные значения: `0`

data

Объект

обязательно

data.completed_at

СТРОКА

data.created_at

СТРОКА

обязательно

data.credits_consumed

ЧИСЛО

Фактически израсходованные задачей кредиты. Присутствует после финального статуса; 0 для задач с ошибкой.

data.error_code

ЦЕЛОЕ

data.error_message

СТРОКА

data.output

Объект

обязательно

data.progress

ЦЕЛОЕ

обязательно

Диапазон: от `0` до `100`

data.status

СТРОКА

обязательно

Возможные значения: `success`

data.task_id

СТРОКА

обязательно

data.type

СТРОКА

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

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/tripo/p1-20260311-multiview-to-model/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/tripo/p1-20260311-multiview-to-model/code)

[P1 20260311 Image To Model](https://docs.comfy.org/ru/development/comfy-router/models/tripo/p1-20260311-image-to-model/code)[P1 20260311 Text To Model](https://docs.comfy.org/ru/development/comfy-router/models/tripo/p1-20260311-text-to-model/code)
