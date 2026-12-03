---
url: https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Flux 1.1 Pro Ultra Image \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:31.037783+00:00
---

# Использовать Flux 1.1 Pro Ultra Image с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code/

## На этой странице

Наверх

  * Быстрый старт
  * Перед публикацией



Black Forest Labs

# Использовать Flux 1.1 Pro Ultra Image с Comfy Router

Копировать страницуКопировать страницу

Сниппеты Python, TypeScript и cURL для вызова FLUX 1.1 [pro] Ultra и FLUX 1.1 [pro] через Comfy Router, поля запроса и структура результата.

Копировать страницуКопировать страницу

Справочник по API для Flux 1.1 Pro Ultra Image. FLUX 1.1 [pro]: модель текст в изображение от Black Forest Labs. Режим Ultra генерирует изображения разрешением до 4MP. **Вход:** Текст, Изображение · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Сниппеты Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL выполняет тот же вызов по чистому HTTP. Выберите модель, которую хотите вызвать. Всё ниже, от сниппетов до схемы и примеров, следует вашему выбору.

  * FLUX 1.1 [pro] Ultra

  * FLUX 1.1 [pro]




**ID модели:** `bfl/flux-pro-1.1-ultra`**Эндпоинт:** `POST https://api.comfy.org/v2/models/bfl/flux-pro-1.1-ultra`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "bfl/flux-pro-1.1-ultra",
                {
                    "prompt": "a single red maple leaf on a plain white background, studio lighting",
                    "aspect_ratio": "16:9",
                    "raw": False,
                },
            )
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    type Result = { result: { sample: string } };
    const result = await comfy.models.run<Result>("bfl/flux-pro-1.1-ultra", {
      prompt: "a single red maple leaf on a plain white background, studio lighting",
      aspect_ratio: "16:9",
      raw: false,
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/flux-pro-1.1-ultra \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a single red maple leaf on a plain white background, studio lighting\", \"aspect_ratio\": \"16:9\", \"raw\": false}"
    

То же тело, отправленное на `POST https://api.comfy.org/v2/models/bfl/flux-pro-1.1-ultra/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bfl/flux-pro-1.1-ultra",
                {
                    "prompt": "a single red maple leaf on a plain white background, studio lighting",
                    "aspect_ratio": "16:9",
                    "raw": False,
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте до завершения запроса, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    type Result = { result: { sample: string } };
    const handle = await comfy.models.submit<Result>("bfl/flux-pro-1.1-ultra", {
      prompt: "a single red maple leaf on a plain white background, studio lighting",
      aspect_ratio: "16:9",
      raw: false,
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте до завершения запроса, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, здесь отклоняется.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/bfl/flux-pro-1.1-ultra/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a single red maple leaf on a plain white background, studio lighting\", \"aspect_ratio\": \"16:9\", \"raw\": false}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-pro-1.1-ultra/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с родным выводом модели, 202 с телом статуса, пока задача ещё выполняется.
    curl https://api.comfy.org/v2/models/bfl/flux-pro-1.1-ultra/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"16:9\""

Соотношение сторон изображения от 21:9 до 9:21, например 16:9.

image_prompt

string

Необязательное изображение в кодировке base64 для ремикса.

image_prompt_strength

number

по умолчанию:"0.1"

Смешивание промпта и промпта-изображения: от 0 (только промпт) до 1 (только промпт-изображение).Диапазон: от `0` до `1`

output_format

string

по умолчанию:"\"jpeg\""

Формат выходного изображения.Возможные значения: `jpeg`, `png`, `webp`

prompt

string

обязательно

Текстовый промпт для генерации изображения.

prompt_upsampling

boolean

по умолчанию:"false"

Нужно ли выполнять upsampling промпта. Если включено, промпт автоматически изменяется для более творческой генерации.

raw

boolean

по умолчанию:"false"

Генерировать менее обработанные, более естественно выглядящие изображения.

safety_tolerance

integer

по умолчанию:"2"

Уровень допуска при модерации входа и выхода: от 0 (самый строгий) до 6 (самый мягкий).Диапазон: от `0` до `6`

seed

integer

Необязательный seed для воспроизводимости. Если он не указан, используется случайный seed.

webhook_secret

string

Необязательный секрет для проверки подписи вебхука.

webhook_url

string (uri)

URL для получения уведомлений вебхука.Формат: `uri`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/bfl/flux-pro-1.1-ultra/openapi.json`: по этому же документу он проверяет вызов, ДО того как запрос дойдёт до провайдера.

### Выходы

cost

number

Стоимость в кредитах по данным провайдера, заполняется, когда задача находится в статусе Ready.Формат: `float`

id

string

обязательно

Идентификатор задачи BFL.

progress

number

Необязательный прогресс генерации по данным BFL.Диапазон: от `0` до `1`Формат: `float`

result

object

обязательно

Завершённая генерация. Здесь значение не может быть null: запись `required` этого компонента гарантирует, что `200` содержит результат, а допускающий null `result` свёл бы проверку к наличию ключа.

result.cost

number

Стоимость генерации по данным провайдера. Это значение BFL, а не списание Comfy.Формат: `double`

result.duration

number

Длительность генерации в секундах по данным провайдера.Формат: `double`

result.end_time

number

Время завершения генерации по данным провайдера, в секундах с начала эпохи Unix. `double` по той же причине, что и `start_time`.Формат: `double`

result.prompt

string

Промпт, с которым генерация фактически выполнялась, после возможного upsampling промпта.

result.sample

string (uri)

Подписанный URL сгенерированного файла. Router переносит файл в хранилище Comfy и перезаписывает это поле, поэтому обычно это URL на хранилище Comfy, действующий до 24 часов: при создании он подписывается на 24 часа и воспроизводится из 23-часового кэша, так что при более позднем опросе может вернуться URL, которому остался всего час; а файл, для которого перенос выполнить не удалось, сохраняет собственный короткоживущий URL выдачи BFL: примерно два часа для видео и примерно десять минут для изображений. В любом случае ссылка истекает, поэтому скачайте файл, а не сохраняйте URL.Формат: `uri`

result.seed

integer

Seed, который использовала генерация, независимо от того, был он задан или выбран провайдером. Объявлен как `int64`, поскольку BFL возвращает seed больше 2^31 (например, 2784347701), а неформатированный `integer` во многих генераторах SDK создаёт 32-битное поле.Формат: `int64`

result.start_time

number

Время начала генерации по данным провайдера, в секундах с начала эпохи Unix. `double`, а не `float`: шаг float32 вблизи сегодняшнего значения эпохи составляет ~128 секунд, из-за чего весь интервал генерации схлопывается в одно декодированное значение.Формат: `double`

status

string

обязательно

Статус задачи: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error или Task not found.

## Примеры

### Входы
    
    
    {
      "prompt": "a single red maple leaf on a plain white background, studio lighting",
      "aspect_ratio": "16:9",
      "raw": false
    }
    

### Выходы
    
    
    {
      "id": "0a1b2c3d-...",
      "status": "Ready",
      "result": {
        "sample": "https://.../out.jpeg",
        "prompt": "a single red maple leaf on a plain white background, studio lighting",
        "seed": 1234567890
      }
    }
    

URL временный. Скачайте изображение сразу, если хотите его сохранить.

**ID модели:** `bfl/flux-pro-1.1`**Эндпоинт:** `POST https://api.comfy.org/v2/models/bfl/flux-pro-1.1`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "bfl/flux-pro-1.1",
                {
                    "prompt": "a single red maple leaf on a plain white background, studio lighting",
                    "width": 1024,
                    "height": 768,
                },
            )
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    type Result = { result: { sample: string } };
    const result = await comfy.models.run<Result>("bfl/flux-pro-1.1", {
      prompt: "a single red maple leaf on a plain white background, studio lighting",
      width: 1024,
      height: 768,
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/flux-pro-1.1 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a single red maple leaf on a plain white background, studio lighting\", \"width\": 1024, \"height\": 768}"
    

То же тело, отправленное на `POST https://api.comfy.org/v2/models/bfl/flux-pro-1.1/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bfl/flux-pro-1.1",
                {
                    "prompt": "a single red maple leaf on a plain white background, studio lighting",
                    "width": 1024,
                    "height": 768,
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте до завершения запроса, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    type Result = { result: { sample: string } };
    const handle = await comfy.models.submit<Result>("bfl/flux-pro-1.1", {
      prompt: "a single red maple leaf on a plain white background, studio lighting",
      width: 1024,
      height: 768,
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте до завершения запроса, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, здесь отклоняется.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/bfl/flux-pro-1.1/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a single red maple leaf on a plain white background, studio lighting\", \"width\": 1024, \"height\": 768}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-pro-1.1/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с родным выводом модели, 202 с телом статуса, пока задача ещё выполняется.
    curl https://api.comfy.org/v2/models/bfl/flux-pro-1.1/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

height

integer

по умолчанию:"768"

Высота сгенерированного изображения в пикселях. Должна быть кратна 32.Диапазон: от `256` до `1440`

image_prompt

string

Необязательное изображение в кодировке base64 для использования с FLUX Redux.

output_format

string

по умолчанию:"\"jpeg\""

Формат выходного изображения.Возможные значения: `jpeg`, `png`, `webp`

prompt

string

обязательно

Текстовый промпт для генерации изображения.

prompt_upsampling

boolean

по умолчанию:"false"

Нужно ли выполнять upsampling промпта. Если включено, промпт автоматически изменяется для более творческой генерации.

safety_tolerance

integer

по умолчанию:"2"

Уровень допуска при модерации входа и выхода: от 0 (самый строгий) до 6 (самый мягкий).Диапазон: от `0` до `6`

seed

integer

Необязательный seed для воспроизводимости. Если он не указан, используется случайный seed.

webhook_secret

string

Необязательный секрет для проверки подписи вебхука.

webhook_url

string (uri)

URL для получения уведомлений вебхука.Формат: `uri`

width

integer

по умолчанию:"1024"

Ширина сгенерированного изображения в пикселях. Должна быть кратна 32.Диапазон: от `256` до `1440`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/bfl/flux-pro-1.1/openapi.json`: по этому же документу он проверяет вызов, ДО того как запрос дойдёт до провайдера.

### Выходы

cost

number

Стоимость в кредитах по данным провайдера, заполняется, когда задача находится в статусе Ready.Формат: `float`

id

string

обязательно

Идентификатор задачи BFL.

progress

number

Необязательный прогресс генерации по данным BFL.Диапазон: от `0` до `1`Формат: `float`

result

object

обязательно

Завершённая генерация. Здесь значение не может быть null: запись `required` этого компонента гарантирует, что `200` содержит результат, а допускающий null `result` свёл бы проверку к наличию ключа.

result.cost

number

Стоимость генерации по данным провайдера. Это значение BFL, а не списание Comfy.Формат: `double`

result.duration

number

Длительность генерации в секундах по данным провайдера.Формат: `double`

result.end_time

number

Время завершения генерации по данным провайдера, в секундах с начала эпохи Unix. `double` по той же причине, что и `start_time`.Формат: `double`

result.prompt

string

Промпт, с которым генерация фактически выполнялась, после возможного upsampling промпта.

result.sample

string (uri)

Подписанный URL сгенерированного файла. Router переносит файл в хранилище Comfy и перезаписывает это поле, поэтому обычно это URL на хранилище Comfy, действующий до 24 часов: при создании он подписывается на 24 часа и воспроизводится из 23-часового кэша, так что при более позднем опросе может вернуться URL, которому остался всего час; а файл, для которого перенос выполнить не удалось, сохраняет собственный короткоживущий URL выдачи BFL: примерно два часа для видео и примерно десять минут для изображений. В любом случае ссылка истекает, поэтому скачайте файл, а не сохраняйте URL.Формат: `uri`

result.seed

integer

Seed, который использовала генерация, независимо от того, был он задан или выбран провайдером. Объявлен как `int64`, поскольку BFL возвращает seed больше 2^31 (например, 2784347701), а неформатированный `integer` во многих генераторах SDK создаёт 32-битное поле.Формат: `int64`

result.start_time

number

Время начала генерации по данным провайдера, в секундах с начала эпохи Unix. `double`, а не `float`: шаг float32 вблизи сегодняшнего значения эпохи составляет ~128 секунд, из-за чего весь интервал генерации схлопывается в одно декодированное значение.Формат: `double`

status

string

обязательно

Статус задачи: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error или Task not found.

## Примеры

### Входы
    
    
    {
      "prompt": "a single red maple leaf on a plain white background, studio lighting",
      "width": 1024,
      "height": 768
    }
    

### Выходы
    
    
    {
      "id": "0a1b2c3d-...",
      "status": "Ready",
      "result": {
        "sample": "https://.../out.jpeg",
        "prompt": "a single red maple leaf on a plain white background, studio lighting",
        "seed": 1234567890
      }
    }
    

URL временный. Скачайте изображение сразу, если хотите его сохранить.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code)

[Erase V1](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/erase-v1/code)[FLUX.1 Kontext](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-1-kontext/code)
