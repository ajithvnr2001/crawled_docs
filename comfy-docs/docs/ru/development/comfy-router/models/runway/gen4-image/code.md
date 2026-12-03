---
url: https://docs.comfy.org/ru/development/comfy-router/models/runway/gen4-image/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Gen 4 Image \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:55.049432+00:00
---

# Использовать Gen 4 Image с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/runway/gen4-image/code/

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



Runway

# Использовать Gen 4 Image с Comfy Router

Копировать страницуКопировать страницу

Вызов runway/gen4_image через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `runway/gen4_image`, предоставляемого Comfy Router от Runway. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов напрямую по HTTP. **ID модели:** `runway/gen4_image` **Эндпоинт:** `POST https://api.comfy.org/v2/models/runway/gen4_image`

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
            "runway/gen4_image",
            {
                "promptText": "a red circle",
                "ratio": "1024:1024",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("runway/gen4_image", {
      promptText: "a red circle",
      ratio: "1024:1024",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/runway/gen4_image \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"promptText\": \"a red circle\", \"ratio\": \"1024:1024\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/runway/gen4_image/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает работу со статусом, отмену и получение результата.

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
                "runway/gen4_image",
                {
                    "promptText": "a red circle",
                    "ratio": "1024:1024",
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
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("runway/gen4_image", {
      promptText: "a red circle",
      ratio: "1024:1024",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/runway/gen4_image/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"promptText\": \"a red circle\", \"ratio\": \"1024:1024\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанный в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/runway/gen4_image/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/runway/gen4_image/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

model

string

Модель для генерации. На маршруте Comfy Router `POST /v2/models/runway/{model}` это поле подставляется из пути, и отправлять его НЕЛЬЗЯ; на маршруте v1 `POST /proxy/runway/text_to_image` оно обязательно и ограничено значением `gen4_image`.

promptText

string

обязательно

Текстовый промпт для генерации изображения, не более 1000 кодовых единиц UTF-16 (символ вне Basic Multilingual Plane, например большинство эмодзи, считается за две)

ratio

string

обязательно

Возможные значения: `1920:1080`, `1080:1920`, `1024:1024`, `1360:768`, `1080:1080`, `1168:880`, `1440:1080`, `1080:1440`, `1808:768`, `2112:912`, `1280:720`, `720:1280`, `720:720`, `960:720`, `720:960`, `1680:720`

referenceImages

object[]

Массив референсных изображений, направляющих генерацию

referenceImages[].uri

string

обязательно

URL по протоколу HTTPS, URI загрузки Runway (runway://) или data URI, содержащий закодированное изображение

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/runway/gen4_image/openapi.json`. Это тот же документ, по которому Router проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

createdAt

string (date-time)

обязательно

Временная метка создания задачиФормат: `date-time`

id

string

обязательно

ID задачи

output

string[]

URL-адреса ресурсов завершённой генерации: для `runway/gen4_image` каждый элемент это URL изображения. Присутствует после успешного завершения задачи; этот список И ЕСТЬ результат.

progress

number

Значение с плавающей точкой от 0 до 1, отражающее прогресс задачи. Доступно, только если статус RUNNING.Диапазон: от `0` до `1`Формат: `float`

status

string

обязательно

Возможные статусы задачи Runway.Возможные значения: `SUCCEEDED`, `RUNNING`, `FAILED`, `PENDING`, `CANCELLED`, `THROTTLED`

## Примеры

### Вход
    
    
    {
      "promptText": "a red circle",
      "ratio": "1024:1024"
    }
    

### Выход
    
    
    {
      "createdAt": "2027-01-01T00:00:00Z",
      "id": "5f7c1b28-9a03-4e61-8d2f-1b2c3d4e5f60",
      "output": [
        "https://example.invalid/runway/gen4_image/generated.png"
      ],
      "status": "SUCCEEDED"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/runway/gen4-image/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/runway/gen4-image/code)

[Aleph 2](https://docs.comfy.org/ru/development/comfy-router/models/runway/aleph2/code)[Gen 4 Turbo](https://docs.comfy.org/ru/development/comfy-router/models/runway/gen4-turbo/code)
