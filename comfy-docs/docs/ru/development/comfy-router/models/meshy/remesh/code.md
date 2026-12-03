---
url: https://docs.comfy.org/ru/development/comfy-router/models/meshy/remesh/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Remesh \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:46.767479+00:00
---

# Использовать Remesh с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meshy/remesh/code/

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



Meshy

# Использовать Remesh с Comfy Router

Копировать страницуКопировать страницу

Вызов meshy/remesh через Comfy Router: эндпоинт, форма запроса и возвращаемый ответ.

Копировать страницуКопировать страницу

Справочник по API для `meshy/remesh`, предоставляемый Comfy Router от Meshy. **Вход:** 3D · **Выход:** 3D

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент для cURL делает тот же вызов напрямую по HTTP. **ID модели:** `meshy/remesh` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meshy/remesh`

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
            "meshy/remesh",
            {
                "input_task_id": "0193abcd-0000-0000-0000-000000000000",
                "origin_at": "bottom",
                "resize_height": 1,
                "target_formats": ["glb", "fbx"],
                "target_polycount": 50000,
                "topology": "quad",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("meshy/remesh", {
      input_task_id: "0193abcd-0000-0000-0000-000000000000",
      origin_at: "bottom",
      resize_height: 1,
      target_formats: ["glb", "fbx"],
      target_polycount: 50000,
      topology: "quad",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/remesh \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"0193abcd-0000-0000-0000-000000000000\", \"origin_at\": \"bottom\", \"resize_height\": 1, \"target_formats\": [\"glb\",\"fbx\"], \"target_polycount\": 50000, \"topology\": \"quad\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/meshy/remesh/requests`. Router отвечает `201` с `request_id` сразу после того, как запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "meshy/remesh",
                {
                    "input_task_id": "0193abcd-0000-0000-0000-000000000000",
                    "origin_at": "bottom",
                    "resize_height": 1,
                    "target_formats": ["glb", "fbx"],
                    "target_polycount": 50000,
                    "topology": "quad",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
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
    const handle = await comfy.models.submit("meshy/remesh", {
      input_task_id: "0193abcd-0000-0000-0000-000000000000",
      origin_at: "bottom",
      resize_height: 1,
      target_formats: ["glb", "fbx"],
      target_polycount: 50000,
      topology: "quad",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/meshy/remesh/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"0193abcd-0000-0000-0000-000000000000\", \"origin_at\": \"bottom\", \"resize_height\": 1, \"target_formats\": [\"glb\",\"fbx\"], \"target_polycount\": 50000, \"topology\": \"quad\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/remesh/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meshy/remesh/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

convert_format_only

boolean

по умолчанию:"false"

Если true, изменяется только формат входного файла модели, а остальные входы, такие как topology, resize_height и target_polycount, игнорируются.

input_task_id

string

ID завершённой задачи Image to 3D или Text to 3D, которую вы хотите пересчитать (remesh). Обязательно, если не указан model_url.

model_url

string

Публично доступный URL или data URI к 3D-модели. Поддерживаемые форматы: glb, gltf, obj, fbx, stl. Обязательно, если не указан input_task_id.

origin_at

string

Положение начала координат.Возможные значения: `bottom`, `center`, “

resize_height

number

по умолчанию:"0"

Изменить размер модели до определённой высоты, измеряемой в метрах. 0 означает, что размер не изменяется.

target_formats

`glb`, `fbx`, `obj`, `usdz`, `blend`, `stl`[]

по умолчанию:"[\"glb\"]"

Список целевых форматов для модели после пересчёта.

target_polycount

integer

по умолчанию:"30000"

Укажите целевое число полигонов в сгенерированной модели. Допустимый диапазон: от 100 до 300 000.Диапазон: от `100` до `300000`

topology

string

по умолчанию:"\"triangle\""

Укажите топологию сгенерированной модели.Возможные значения: `quad`, `triangle`

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/meshy/remesh/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

created_at

integer

Отметка времени создания задачи в миллисекундах.Формат: `int64`

finished_at

integer

Отметка времени завершения задачи в миллисекундах. 0, если задача не завершена.Формат: `int64`

id

string

обязательно

Уникальный идентификатор задачи.

model_urls

object

URL для скачивания файлов 3D-модели после пересчёта.

model_urls.blend

string

URL для скачивания файла Blender.

model_urls.fbx

string

URL для скачивания файла FBX.

model_urls.glb

string

URL для скачивания файла GLB.

model_urls.obj

string

URL для скачивания файла OBJ.

model_urls.stl

string

URL для скачивания файла STL.

model_urls.usdz

string

URL для скачивания файла USDZ.

preceding_tasks

integer

Количество предыдущих задач. Имеет смысл только когда статус PENDING.

progress

integer

Прогресс задачи. 0, если задача не начата, 100 при успешном завершении.Диапазон: от `0` до `100`

started_at

integer

Отметка времени запуска задачи в миллисекундах. 0, если задача не начата.Формат: `int64`

status

string

обязательно

Возможные значения: `SUCCEEDED`

task_error

object

Объект ошибки, содержащий сообщение об ошибке, если задача завершилась неудачно.

task_error.message

string

Подробное сообщение об ошибке.

type

string

Тип задачи Remesh.Возможные значения: `remesh`

## Примеры

### Входы
    
    
    {
      "input_task_id": "0193abcd-0000-0000-0000-000000000000",
      "origin_at": "bottom",
      "resize_height": 1,
      "target_formats": [
        "glb",
        "fbx"
      ],
      "target_polycount": 50000,
      "topology": "quad"
    }
    

### Выходы
    
    
    {
      "created_at": 1767225600000,
      "finished_at": 1767225663000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "model_urls": {
        "fbx": "https://example.invalid/meshy/remesh/model.fbx",
        "glb": "https://example.invalid/meshy/remesh/model.glb",
        "obj": "https://example.invalid/meshy/remesh/model.obj"
      },
      "progress": 100,
      "started_at": 1767225601000,
      "status": "SUCCEEDED",
      "type": "remesh"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meshy/remesh/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meshy/remesh/code)

[Relief](https://docs.comfy.org/ru/development/comfy-router/models/meshy/relief/code)[Rigging](https://docs.comfy.org/ru/development/comfy-router/models/meshy/rigging/code)
