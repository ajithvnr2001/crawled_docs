---
url: https://docs.comfy.org/ru/development/comfy-router/models/viggle/jst-2-scene/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Jst 2 Scene \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:02.271604+00:00
---

# Использовать Jst 2 Scene с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/viggle/jst-2-scene/code/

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



Viggle

# Использовать Jst 2 Scene с Comfy Router

Копировать страницуКопировать страницу

Вызов viggle/jst-2-scene через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `viggle/jst-2-scene`, предоставляемый Comfy Router от Viggle. **Вход:** текст, изображение · **Выход:** 3D + изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `viggle/jst-2-scene` **Эндпоинт:** `POST https://api.comfy.org/v2/models/viggle/jst-2-scene`

  * Дождаться результата

  * Поставить в очередь и получить позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "viggle/jst-2-scene",
            {
                "prompt": "a sunlit atrium with tall plants and a stone floor",
                "quality": "low",
                "sessionId": "replace-with-a-new-random-id",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("viggle/jst-2-scene", {
      prompt: "a sunlit atrium with tall plants and a stone floor",
      quality: "low",
      sessionId: "replace-with-a-new-random-id",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/viggle/jst-2-scene \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a sunlit atrium with tall plants and a stone floor\", \"quality\": \"low\", \"sessionId\": \"replace-with-a-new-random-id\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/viggle/jst-2-scene/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или любого другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "viggle/jst-2-scene",
                {
                    "prompt": "a sunlit atrium with tall plants and a stone floor",
                    "quality": "low",
                    "sessionId": "replace-with-a-new-random-id",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели этого достаточно любому другому процессу
    
            # Опрашивайте, пока запрос не завершится, ожидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("viggle/jst-2-scene", {
      prompt: "a sunlit atrium with tall plants and a stone floor",
      quality: "low",
      sessionId: "replace-with-a-new-random-id",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели этого достаточно любому другому процессу
    
    // Опрашивайте, пока запрос не завершится, ожидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/viggle/jst-2-scene/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a sunlit atrium with tall plants and a stone floor\", \"quality\": \"low\", \"sessionId\": \"replace-with-a-new-random-id\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, ожидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/viggle/jst-2-scene/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/viggle/jst-2-scene/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

panoramaUri

string

URL-адрес http(s) панорамы 360°, из которой строится сцена.

prompt

string

Описание сцены, до 1,000 символов.

quality

string

Качество панорамы: low (по умолчанию), medium или high. Только вместе с `prompt`.

referenceImages

string[]

До 8 URL-адресов изображений http(s), которые направляют панораму. Только вместе с `prompt`.

sessionId

string

обязательно

Сессия, в которой хранится сцена: от 1 до 128 букв, цифр, символов `_` или `-`. Для каждой сцены используйте новое случайное значение.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/viggle/jst-2-scene/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

completedAt

integer

Формат: `int64`

createdAt

integer

Формат: `int64`

credits

number

Кредиты Viggle, которые списываются за задачу; 0 после возврата за задачу, не дошедшую до статуса ready.

error

object

Объект ошибки Viggle, заполняется, когда задача не выполнена.

error.code

string

error.message

string

error.request_id

string

error.retryable

boolean

id

string

Идентификатор задачи сцены (префикс `scn_`).

operation

string

Тип задачи: pano, generate или reconstruct.

queuePosition

integer

Число задач впереди, пока эта задача находится в очереди.

result

object

Результат сцены, заполняется только когда задача готова.

result.newViewCount

integer

result.operation

string

result.outputBatch

object

Пакет изображений, который задача добавила в сессию.

result.outputBatch.batchId

string

result.outputBatch.createdAt

number

result.outputBatch.kind

string

result.outputBatch.manifest

object

result.outputBatch.manifest.url

string

URL-адрес для скачивания, действителен 3 часа.

result.outputBatch.views

object[]

result.outputBatch.views[].c2w

number[][]

Матрица перехода из координат камеры в мировые, 4 × 4.

result.outputBatch.views[].index

integer

result.outputBatch.views[].intrinsic

number[]

Внутренние параметры камеры.

result.outputBatch.views[].url

string

URL-адрес для скачивания изображения вида, действителен 3 часа.

result.panorama

object

result.panorama.url

string

URL-адрес для скачивания, действителен 3 часа.

result.preview

object

result.preview.url

string

URL-адрес для скачивания, действителен 3 часа.

result.referenceViewCount

integer

result.sessionId

string

result.spz

object

result.spz.url

string

URL-адрес для скачивания, действителен 3 часа.

sessionId

string

status

string

Статус: queued, processing, ready, failed или cancelled.

## Примеры

### Входы
    
    
    {
      "prompt": "a sunlit atrium with tall plants and a stone floor",
      "quality": "low",
      "sessionId": "replace-with-a-new-random-id"
    }
    

### Выходы
    
    
    {
      "credits": 6,
      "error": null,
      "id": "scn_0199f0c2-6a1e-7c3d-9b2a-4f5e6d7c8b9a.replace-with-a-new-random-id",
      "operation": "pano",
      "result": {
        "newViewCount": 6,
        "operation": "pano",
        "outputBatch": {
          "batchId": "3f0a6c1e-8d2b-4b7a-9e5c-1a2b3c4d5e6f",
          "kind": "initial",
          "views": [
            {
              "index": 0,
              "url": "https://example.invalid/viggle/view-0.png"
            }
          ]
        },
        "panorama": {
          "url": "https://example.invalid/viggle/panorama.png"
        },
        "referenceViewCount": 0,
        "sessionId": "replace-with-a-new-random-id",
        "spz": {
          "url": "https://example.invalid/viggle/scene.spz"
        }
      },
      "sessionId": "replace-with-a-new-random-id",
      "status": "ready"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/viggle/jst-2-scene/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/viggle/jst-2-scene/code)

[Jst 2 Scene View](https://docs.comfy.org/ru/development/comfy-router/models/viggle/jst-2-scene-view/code)[Motion Capture](https://docs.comfy.org/ru/development/comfy-router/models/viggle/motion-capture/code)
