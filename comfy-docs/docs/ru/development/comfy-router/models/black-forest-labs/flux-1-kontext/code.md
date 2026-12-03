---
url: https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-1-kontext/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u043d\u0438\u0435 FLUX.1 Kontext \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:31.181178+00:00
---

# Использование FLUX.1 Kontext с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-1-kontext/code/

## На этой странице

Наверх

  * Быстрый старт
  * Перед публикацией



Black Forest Labs

# Использование FLUX.1 Kontext с Comfy Router

Копировать страницуКопировать страницу

Сниппеты Python, TypeScript и cURL для FLUX.1 Kontext Pro и Kontext Max через Comfy Router, поля запроса и структура результата

Копировать страницуКопировать страницу

Справочник по API для FLUX.1 Kontext. FLUX.1 Kontext это управляемая инструкциями модель редактирования изображений от Black Forest Labs: отправьте изображение и текстовую инструкцию и получите отредактированное изображение с сохранённой остальной частью сцены. **Вход:** изображение, текст · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Сниппеты Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL выполняет тот же вызов по обычному HTTP. Выберите модель, которую хотите вызвать. Всё ниже, от сниппетов до схемы и примеров, соответствует вашему выбору.

  * Kontext Pro

  * Kontext Max




**ID модели:** `bfl/flux-kontext-pro`**Эндпоинт:** `POST https://api.comfy.org/v2/models/bfl/flux-kontext-pro`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    import asyncio
    import base64
    from comfy_sdk import AsyncComfy
    
    with open("input.jpg", "rb") as f:
        input_image = base64.b64encode(f.read()).decode()
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "bfl/flux-kontext-pro",
                {
                    "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
                    "input_image": input_image,
                    "aspect_ratio": "1:1",
                },
            )
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    import { readFile } from "node:fs/promises";
    
    const inputImage = (await readFile("input.jpg")).toString("base64");
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    type Result = { result: { sample: string } };
    const result = await comfy.models.run<Result>("bfl/flux-kontext-pro", {
      prompt: "replace the background with a sunlit beach, keep the subject unchanged",
      input_image: inputImage,
      aspect_ratio: "1:1",
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    INPUT_IMAGE=$(base64 < input.jpg | tr -d '\n')
    
    curl https://api.comfy.org/v2/models/bfl/flux-kontext-pro \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"replace the background with a sunlit beach, keep the subject unchanged\", \"input_image\": \"$INPUT_IMAGE\", \"aspect_ratio\": \"1:1\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/bfl/flux-kontext-pro/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или из другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    import base64
    from comfy_sdk import AsyncComfy
    
    with open("input.jpg", "rb") as f:
        input_image = base64.b64encode(f.read()).decode()
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bfl/flux-kontext-pro",
                {
                    "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
                    "input_image": input_image,
                    "aspect_ratio": "1:1",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанное сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился с ошибкой или был отменён, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    import { readFile } from "node:fs/promises";
    
    const inputImage = (await readFile("input.jpg")).toString("base64");
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    type Result = { result: { sample: string } };
    const handle = await comfy.models.submit<Result>("bfl/flux-kontext-pro", {
      prompt: "replace the background with a sunlit beach, keep the subject unchanged",
      input_image: inputImage,
      aspect_ratio: "1:1",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанное сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился с ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    INPUT_IMAGE=$(base64 < input.jpg | tr -d '\n')
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/bfl/flux-kontext-pro/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"replace the background with a sunlit beach, keep the subject unchanged\", \"input_image\": \"$INPUT_IMAGE\", \"aspect_ratio\": \"1:1\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанное в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-kontext-pro/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/bfl/flux-kontext-pro/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

Соотношение сторон выходного изображения от 21:9 до 9:21, например 16:9. По умолчанию используется соотношение сторон входного изображения, если оно задано, иначе 1:1.

input_image

string

Изображение для редактирования: изображение в кодировке base64 или URL http(s). Необязательно; без него модель генерирует только по промпту.

input_image_2

string

Дополнительное референсное изображение в кодировке base64 или URL http(s) (экспериментальное множественное референсирование).

input_image_3

string

Дополнительное референсное изображение в кодировке base64 или URL http(s) (экспериментальное множественное референсирование).

input_image_4

string

Дополнительное референсное изображение в кодировке base64 или URL http(s) (экспериментальное множественное референсирование).

output_format

string

по умолчанию:"\"png\""

Формат выходного изображения.Возможные значения: `jpeg`, `png`, `webp`

prompt

string

обязательно

Текстовый промпт, описывающий правку, которую нужно применить к input_image, или изображение, которое нужно сгенерировать, если input_image не задан.

prompt_upsampling

boolean

по умолчанию:"false"

Нужно ли выполнять апсемплинг промпта. Если включено, промпт автоматически изменяется для более креативной генерации.

safety_tolerance

integer

по умолчанию:"2"

Уровень допуска при модерации входа и выхода, от 0 (наиболее строгий) до 6 (наименее строгий).Диапазон: от `0` до `6`

seed

integer

Необязательное зерно (seed) для воспроизводимости. Если оно не указано, используется случайное зерно.

webhook_secret

string

Необязательный секрет для проверки подписи вебхука.

webhook_url

string (uri)

URL для получения уведомлений вебхука.Формат: `uri`

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/bfl/flux-kontext-pro/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

cost

number

Стоимость в кредитах, сообщённая провайдером; заполняется, когда задача переходит в состояние Ready.Формат: `float`

id

string

обязательно

Идентификатор задачи BFL.

progress

number

Необязательный прогресс генерации, сообщаемый BFL.Диапазон: от `0` до `1`Формат: `float`

result

object

обязательно

Завершённая генерация. Здесь значение не может быть null: запись `required` этого компонента гарантирует, что `200` содержит результат, а nullable-поле `result` свело бы проверку к наличию ключа.

result.cost

number

Стоимость генерации, сообщённая провайдером. Это значение BFL, а не списание средств Comfy.Формат: `double`

result.duration

number

Длительность генерации в секундах, сообщённая провайдером.Формат: `double`

result.end_time

number

Время завершения генерации по данным провайдера, в секундах с начала эпохи Unix. `double` по той же причине, что и `start_time`.Формат: `double`

result.prompt

string

Промпт, с которым генерация фактически выполнялась, после апсемплинга промпта, если он выполнялся.

result.sample

string (uri)

Подписанный URL сгенерированного файла. Router переносит файл в хранилище Comfy и перезаписывает это поле, поэтому обычно это URL на хостинге Comfy, действительный до 24 часов: при создании он подписывается на 24 часа и воспроизводится из 23-часового кеша, поэтому при более позднем опросе может вернуться URL, которому остался всего час; если перенос выполнить не удалось, остаётся собственный короткоживущий URL доставки BFL: примерно два часа для видео и примерно десять минут для изображений. В любом случае срок действия ссылки истекает, поэтому скачайте файл, а не сохраняйте URL.Формат: `uri`

result.seed

integer

Зерно, использованное генерацией: переданное вами или выбранное провайдером. Объявлено как `int64`, потому что BFL возвращает зёрна больше 2^31 (например, 2784347701), а неформатированный `integer` во многих генераторах SDK создаётся как 32-битное поле.Формат: `int64`

result.start_time

number

Время начала генерации по данным провайдера, в секундах с начала эпохи Unix. `double`, а не `float`: шаг float32 вблизи текущего значения эпохи составляет ~128 секунд, из-за чего весь интервал генерации схлопывается в одно декодированное значение.Формат: `double`

status

string

обязательно

Статус задачи: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error или Task not found.

## Примеры

### Входы
    
    
    {
      "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
      "input_image": "<base64 of input.jpg>",
      "aspect_ratio": "1:1"
    }
    

### Выходы
    
    
    {
      "id": "0a1b2c3d-...",
      "status": "Ready",
      "result": {
        "sample": "https://.../out.png",
        "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
        "seed": 1234567890
      }
    }
    

URL временный. Скачайте изображение сразу, если оно вам нужно.

**ID модели:** `bfl/flux-kontext-max`**Эндпоинт:** `POST https://api.comfy.org/v2/models/bfl/flux-kontext-max`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    import asyncio
    import base64
    from comfy_sdk import AsyncComfy
    
    with open("input.jpg", "rb") as f:
        input_image = base64.b64encode(f.read()).decode()
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "bfl/flux-kontext-max",
                {
                    "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
                    "input_image": input_image,
                    "aspect_ratio": "1:1",
                },
            )
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    import { readFile } from "node:fs/promises";
    
    const inputImage = (await readFile("input.jpg")).toString("base64");
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    type Result = { result: { sample: string } };
    const result = await comfy.models.run<Result>("bfl/flux-kontext-max", {
      prompt: "replace the background with a sunlit beach, keep the subject unchanged",
      input_image: inputImage,
      aspect_ratio: "1:1",
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    INPUT_IMAGE=$(base64 < input.jpg | tr -d '\n')
    
    curl https://api.comfy.org/v2/models/bfl/flux-kontext-max \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"replace the background with a sunlit beach, keep the subject unchanged\", \"input_image\": \"$INPUT_IMAGE\", \"aspect_ratio\": \"1:1\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/bfl/flux-kontext-max/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или из другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    import base64
    from comfy_sdk import AsyncComfy
    
    with open("input.jpg", "rb") as f:
        input_image = base64.b64encode(f.read()).decode()
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bfl/flux-kontext-max",
                {
                    "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
                    "input_image": input_image,
                    "aspect_ratio": "1:1",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанное сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился с ошибкой или был отменён, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    import { readFile } from "node:fs/promises";
    
    const inputImage = (await readFile("input.jpg")).toString("base64");
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    type Result = { result: { sample: string } };
    const handle = await comfy.models.submit<Result>("bfl/flux-kontext-max", {
      prompt: "replace the background with a sunlit beach, keep the subject unchanged",
      input_image: inputImage,
      aspect_ratio: "1:1",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанное сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился с ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    INPUT_IMAGE=$(base64 < input.jpg | tr -d '\n')
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/bfl/flux-kontext-max/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"replace the background with a sunlit beach, keep the subject unchanged\", \"input_image\": \"$INPUT_IMAGE\", \"aspect_ratio\": \"1:1\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанное в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-kontext-max/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/bfl/flux-kontext-max/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

Соотношение сторон выходного изображения от 21:9 до 9:21, например 16:9. По умолчанию используется соотношение сторон входного изображения, если оно задано, иначе 1:1.

input_image

string

Изображение для редактирования: изображение в кодировке base64 или URL http(s). Необязательно; без него модель генерирует только по промпту.

input_image_2

string

Дополнительное референсное изображение в кодировке base64 или URL http(s) (экспериментальное множественное референсирование).

input_image_3

string

Дополнительное референсное изображение в кодировке base64 или URL http(s) (экспериментальное множественное референсирование).

input_image_4

string

Дополнительное референсное изображение в кодировке base64 или URL http(s) (экспериментальное множественное референсирование).

output_format

string

по умолчанию:"\"png\""

Формат выходного изображения.Возможные значения: `jpeg`, `png`, `webp`

prompt

string

обязательно

Текстовый промпт, описывающий правку, которую нужно применить к input_image, или изображение, которое нужно сгенерировать, если input_image не задан.

prompt_upsampling

boolean

по умолчанию:"false"

Нужно ли выполнять апсемплинг промпта. Если включено, промпт автоматически изменяется для более креативной генерации.

safety_tolerance

integer

по умолчанию:"2"

Уровень допуска при модерации входа и выхода, от 0 (наиболее строгий) до 6 (наименее строгий).Диапазон: от `0` до `6`

seed

integer

Необязательное зерно (seed) для воспроизводимости. Если оно не указано, используется случайное зерно.

webhook_secret

string

Необязательный секрет для проверки подписи вебхука.

webhook_url

string (uri)

URL для получения уведомлений вебхука.Формат: `uri`

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/bfl/flux-kontext-max/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

cost

number

Стоимость в кредитах, сообщённая провайдером; заполняется, когда задача переходит в состояние Ready.Формат: `float`

id

string

обязательно

Идентификатор задачи BFL.

progress

number

Необязательный прогресс генерации, сообщаемый BFL.Диапазон: от `0` до `1`Формат: `float`

result

object

обязательно

Завершённая генерация. Здесь значение не может быть null: запись `required` этого компонента гарантирует, что `200` содержит результат, а nullable-поле `result` свело бы проверку к наличию ключа.

result.cost

number

Стоимость генерации, сообщённая провайдером. Это значение BFL, а не списание средств Comfy.Формат: `double`

result.duration

number

Длительность генерации в секундах, сообщённая провайдером.Формат: `double`

result.end_time

number

Время завершения генерации по данным провайдера, в секундах с начала эпохи Unix. `double` по той же причине, что и `start_time`.Формат: `double`

result.prompt

string

Промпт, с которым генерация фактически выполнялась, после апсемплинга промпта, если он выполнялся.

result.sample

string (uri)

Подписанный URL сгенерированного файла. Router переносит файл в хранилище Comfy и перезаписывает это поле, поэтому обычно это URL на хостинге Comfy, действительный до 24 часов: при создании он подписывается на 24 часа и воспроизводится из 23-часового кеша, поэтому при более позднем опросе может вернуться URL, которому остался всего час; если перенос выполнить не удалось, остаётся собственный короткоживущий URL доставки BFL: примерно два часа для видео и примерно десять минут для изображений. В любом случае срок действия ссылки истекает, поэтому скачайте файл, а не сохраняйте URL.Формат: `uri`

result.seed

integer

Зерно, использованное генерацией: переданное вами или выбранное провайдером. Объявлено как `int64`, потому что BFL возвращает зёрна больше 2^31 (например, 2784347701), а неформатированный `integer` во многих генераторах SDK создаётся как 32-битное поле.Формат: `int64`

result.start_time

number

Время начала генерации по данным провайдера, в секундах с начала эпохи Unix. `double`, а не `float`: шаг float32 вблизи текущего значения эпохи составляет ~128 секунд, из-за чего весь интервал генерации схлопывается в одно декодированное значение.Формат: `double`

status

string

обязательно

Статус задачи: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error или Task not found.

## Примеры

### Входы
    
    
    {
      "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
      "input_image": "<base64 of input.jpg>",
      "aspect_ratio": "1:1"
    }
    

### Выходы
    
    
    {
      "id": "0a1b2c3d-...",
      "status": "Ready",
      "result": {
        "sample": "https://.../out.png",
        "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
        "seed": 1234567890
      }
    }
    

URL временный. Скачайте изображение сразу, если оно вам нужно.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/black-forest-labs/flux-1-kontext/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/black-forest-labs/flux-1-kontext/code)

[Flux 1.1 Pro Ultra Image](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code)[FLUX 2 Max](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-2-max/code)
