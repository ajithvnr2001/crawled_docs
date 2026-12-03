---
url: https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-2-max/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c FLUX 2 Max \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:31.264571+00:00
---

# Использовать FLUX 2 Max с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-2-max/code/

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



Black Forest Labs

# Использовать FLUX 2 Max с Comfy Router

Копировать страницуКопировать страницу

Вызов bfl/flux-2-max через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `bfl/flux-2-max`, предоставляемый Comfy Router от Black Forest Labs. **Вход:** Текст, Изображение · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент для cURL это тот же вызов напрямую по HTTP. **ID модели:** `bfl/flux-2-max` **Эндпоинт:** `POST https://api.comfy.org/v2/models/bfl/flux-2-max`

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
            "bfl/flux-2-max",
            {
                "prompt": "A single red maple leaf on a plain white background.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("bfl/flux-2-max", {
      prompt: "A single red maple leaf on a plain white background.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/flux-2-max \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A single red maple leaf on a plain white background.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/bfl/flux-2-max/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "bfl/flux-2-max",
                {
                    "prompt": "A single red maple leaf on a plain white background.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("bfl/flux-2-max", {
      prompt: "A single red maple leaf on a plain white background.",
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
    curl https://api.comfy.org/v2/models/bfl/flux-2-max/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A single red maple leaf on a plain white background.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-2-max/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/bfl/flux-2-max/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

height

integer

по умолчанию:"1024"

Высота изображения.Диапазон: от `256` до `2048`

input_image

string

Изображение в кодировке Base64 для генерации «изображение в изображение».

input_image_2

string

Изображение в кодировке Base64 для генерации «изображение в изображение».

input_image_3

string

Изображение в кодировке Base64 для генерации «изображение в изображение».

input_image_4

string

Изображение в кодировке Base64 для генерации «изображение в изображение».

input_image_5

string

Изображение в кодировке Base64 для генерации «изображение в изображение».

input_image_6

string

Изображение в кодировке Base64 для генерации «изображение в изображение».

input_image_7

string

Изображение в кодировке Base64 для генерации «изображение в изображение».

input_image_8

string

Изображение в кодировке Base64 для генерации «изображение в изображение».

input_image_9

string

Изображение в кодировке Base64 для генерации «изображение в изображение».

output_format

string

по умолчанию:"\"jpeg\""

Формат вывода сгенерированного изображения.Возможные значения: `jpeg`, `png`

prompt

string

обязательно

Текстовое описание изображения для генерации.

prompt_upsampling

boolean

по умолчанию:"true"

Автоматически изменять промпт для генерации.

safety_tolerance

integer

по умолчанию:"2"

Уровень допуска модерации (только для Flux 2 Max).Диапазон: от `0` до `5`

seed

integer

Сид для воспроизводимости.

width

integer

по умолчанию:"1024"

Ширина изображения.Диапазон: от `256` до `2048`

Создано из схемы, которую Router отдаёт по адресу `GET /v2/models/bfl/flux-2-max/openapi.json`: это тот же документ, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

cost

number

Стоимость в кредитах, указанная провайдером; заполняется, когда задача переходит в статус Ready.Формат: `float`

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

Завершённая генерация. Здесь значение не может быть null: запись `required` этого компонента означает гарантию, что ответ `200` содержит результат, а nullable-поле `result` свело бы проверку к проверке наличия ключа.

result.cost

number

Стоимость генерации, указанная провайдером. Это значение BFL, а не списание Comfy.Формат: `double`

result.duration

number

Длительность генерации в секундах, указанная провайдером.Формат: `double`

result.end_time

number

Время завершения генерации, указанное провайдером, в секундах с начала эпохи Unix. `double` по той же причине, что и `start_time`.Формат: `double`

result.prompt

string

Промпт, с которым генерация фактически выполнялась, после любого апсэмплинга промпта.

result.sample

string (uri)

Подписанный URL сгенерированного ресурса. Router переносит ресурс в хранилище Comfy и перезаписывает это поле, поэтому обычно это URL на хостинге Comfy, действительный до 24 часов: при создании он подписывается на 24 часа и воспроизводится из кэша на 23 часа, поэтому при более позднем опросе может вернуться ссылка, которой осталось всего около часа. Если перенос выполнить не удалось, ресурс сохраняет собственный короткоживущий URL BFL: примерно два часа для видео и примерно десять минут для изображений. В любом случае ссылка истекает, поэтому скачайте ресурс, а не сохраняйте URL.Формат: `uri`

result.seed

integer

Сид, использованный генерацией, независимо от того, был он передан или выбран провайдером. Объявлен как `int64`, потому что BFL возвращает сиды больше 2^31 (например, 2784347701), а неформатированный `integer` во многих генераторах SDK создаёт 32-битное поле.Формат: `int64`

result.start_time

number

Время начала генерации, указанное провайдером, в секундах с начала эпохи Unix. `double`, а не `float`: шаг float32 вблизи современного значения эпохи составляет ~128 секунд, что схлопывает весь интервал генерации в одно декодированное значение.Формат: `double`

status

string

обязательно

Статус задачи: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error или Task not found.

## Примеры

### Вход
    
    
    {
      "prompt": "A single red maple leaf on a plain white background."
    }
    

### Выход
    
    
    {
      "cost": null,
      "id": "b2e0c1a4-0f2f-4a55-9f2e-2f9a1c0d4e77",
      "progress": null,
      "result": {
        "cost": null,
        "duration": 3.4,
        "end_time": 1767225603.4,
        "prompt": "A watercolor painting of a lighthouse at dawn, soft light on the water",
        "sample": "https://example.invalid/bfl/flux-pro-1.1/sample.png",
        "seed": 2784347701,
        "start_time": 1767225600
      },
      "status": "Ready"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/black-forest-labs/flux-2-max/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/black-forest-labs/flux-2-max/code)

[FLUX.1 Kontext](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-1-kontext/code)[FLUX 2 Pro](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-2-pro/code)
