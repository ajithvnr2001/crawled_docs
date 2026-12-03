---
url: https://docs.comfy.org/ru/development/comfy-router/models/viggle/jst-2-scene-view/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Jst 2 Scene View \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:01.410009+00:00
---

# Использовать Jst 2 Scene View с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/viggle/jst-2-scene-view/code/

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

# Использовать Jst 2 Scene View с Comfy Router

Копировать страницуКопировать страницу

Вызов viggle/jst-2-scene-view через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `viggle/jst-2-scene-view`, предоставляемого Comfy Router от Viggle. **Вход:** 3D · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`), а фрагмент cURL выполняет тот же вызов по обычному HTTP. **ID модели:** `viggle/jst-2-scene-view` **Эндпоинт:** `POST https://api.comfy.org/v2/models/viggle/jst-2-scene-view`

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
            "viggle/jst-2-scene-view",
            {
                "projection": "perspective",
                "referenceBatchIds": ["3f0a6c1e-8d2b-4b7a-9e5c-1a2b3c4d5e6f"],
                "sessionId": "replace-with-a-new-random-id",
                "targetPosition": {
                    "pitch": 0,
                    "position": [0.3, 0, 0],
                    "yaw": 30,
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("viggle/jst-2-scene-view", {
      projection: "perspective",
      referenceBatchIds: ["3f0a6c1e-8d2b-4b7a-9e5c-1a2b3c4d5e6f"],
      sessionId: "replace-with-a-new-random-id",
      targetPosition: {
        pitch: 0,
        position: [0.3, 0, 0],
        yaw: 30,
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/viggle/jst-2-scene-view \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"projection\": \"perspective\", \"referenceBatchIds\": [\"3f0a6c1e-8d2b-4b7a-9e5c-1a2b3c4d5e6f\"], \"sessionId\": \"replace-with-a-new-random-id\", \"targetPosition\": {\"pitch\":0,\"position\":[0.3,0,0],\"yaw\":30}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/viggle/jst-2-scene-view/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "viggle/jst-2-scene-view",
                {
                    "projection": "perspective",
                    "referenceBatchIds": ["3f0a6c1e-8d2b-4b7a-9e5c-1a2b3c4d5e6f"],
                    "sessionId": "replace-with-a-new-random-id",
                    "targetPosition": {
                        "pitch": 0,
                        "position": [0.3, 0, 0],
                        "yaw": 30,
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте статус, пока запрос не завершится, выдерживая паузу Retry-After, указанную сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызовет здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("viggle/jst-2-scene-view", {
      projection: "perspective",
      referenceBatchIds: ["3f0a6c1e-8d2b-4b7a-9e5c-1a2b3c4d5e6f"],
      sessionId: "replace-with-a-new-random-id",
      targetPosition: {
        pitch: 0,
        position: [0.3, 0, 0],
        yaw: 30,
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте статус, пока запрос не завершится, выдерживая паузу Retry-After, указанную сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/viggle/jst-2-scene-view/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"projection\": \"perspective\", \"referenceBatchIds\": [\"3f0a6c1e-8d2b-4b7a-9e5c-1a2b3c4d5e6f\"], \"sessionId\": \"replace-with-a-new-random-id\", \"targetPosition\": {\"pitch\":0,\"position\":[0.3,0,0],\"yaw\":30}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая указанное в каждом ответе число секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/viggle/jst-2-scene-view/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение результата. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/viggle/jst-2-scene-view/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

fov

number

Угол обзора в градусах, от 20 до 140.

projection

string

perspective (по умолчанию, 1 вид) или pano (панорама 360°, 6 видов).

referenceBatchIds

string[]

обязательно

От 1 до 35 идентификаторов пакетов сессии, из `result.outputBatch.batchId`.

seed

integer

Сид генерации.Формат: `int64`

sessionId

string

обязательно

Сессия сцены.

targetPosition

object

обязательно

Камера, заданная положением и двумя углами.

targetPosition.pitch

number

Градусы вверх или вниз, от -90 до 90; положительное значение направлено вверх.

targetPosition.position

number[]

обязательно

Положение камеры `[x, y, z]`.

targetPosition.yaw

number

Градусы вокруг мировой оси +Y; положительное значение поворачивает влево.

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/viggle/jst-2-scene-view/openapi.json`, того же документа, по которому проверяется вызов до того, как запрос дойдёт до провайдера.

### Выходы

completedAt

integer

Формат: `int64`

createdAt

integer

Формат: `int64`

credits

number

Кредиты Viggle, списываемые за задачу; 0 после возврата за задачу, которая не завершилась в состоянии ready.

error

object

Объект ошибки Viggle, устанавливается, когда задача не выполнена.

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

Количество задач впереди этой, пока она в очереди.

result

object

Результат сцены, устанавливается только когда задача готова.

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

Ссылка для скачивания, действует 3 часа.

result.outputBatch.views

object[]

result.outputBatch.views[].c2w

number[][]

Матрица перехода от камеры к миру 4 × 4.

result.outputBatch.views[].index

integer

result.outputBatch.views[].intrinsic

number[]

Внутренние параметры камеры.

result.outputBatch.views[].url

string

Ссылка для скачивания изображения вида, действует 3 часа.

result.panorama

object

result.panorama.url

string

Ссылка для скачивания, действует 3 часа.

result.preview

object

result.preview.url

string

Ссылка для скачивания, действует 3 часа.

result.referenceViewCount

integer

result.sessionId

string

result.spz

object

result.spz.url

string

Ссылка для скачивания, действует 3 часа.

sessionId

string

status

string

Статус: queued, processing, ready, failed или cancelled.

## Примеры

### Входы
    
    
    {
      "projection": "perspective",
      "referenceBatchIds": [
        "3f0a6c1e-8d2b-4b7a-9e5c-1a2b3c4d5e6f"
      ],
      "sessionId": "replace-with-a-new-random-id",
      "targetPosition": {
        "pitch": 0,
        "position": [
          0.3,
          0,
          0
        ],
        "yaw": 30
      }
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/viggle/jst-2-scene-view/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/viggle/jst-2-scene-view/code)

[Veo 3.1 Lite Generate 001](https://docs.comfy.org/ru/development/comfy-router/models/veo/veo-3-1-lite-generate-001/code)[Jst 2 Scene](https://docs.comfy.org/ru/development/comfy-router/models/viggle/jst-2-scene/code)
