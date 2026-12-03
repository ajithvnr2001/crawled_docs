---
url: https://docs.comfy.org/ru/development/comfy-router/models/meshy/animations/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Animations \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:46.578070+00:00
---

# Использовать Animations с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meshy/animations/code/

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

# Использовать Animations с Comfy Router

Копировать страницуКопировать страницу

Вызов meshy/animations через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `meshy/animations`, доступного через Comfy Router от Meshy. **Вход:** 3D · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по обычному HTTP. **ID модели:** `meshy/animations` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meshy/animations`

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
            "meshy/animations",
            {
                "action_id": 92,
                "post_process": {
                    "fps": 60,
                    "operation_type": "change_fps",
                },
                "rig_task_id": "0193abcd-0000-0000-0000-000000000000",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("meshy/animations", {
      action_id: 92,
      post_process: {
        fps: 60,
        operation_type: "change_fps",
      },
      rig_task_id: "0193abcd-0000-0000-0000-000000000000",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/animations \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"action_id\": 92, \"post_process\": {\"fps\":60,\"operation_type\":\"change_fps\"}, \"rig_task_id\": \"0193abcd-0000-0000-0000-000000000000\"}"
    

То же тело, отправленное на `POST https://api.comfy.org/v2/models/meshy/animations/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или из другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "meshy/animations",
                {
                    "action_id": 92,
                    "post_process": {
                        "fps": 60,
                        "operation_type": "change_fps",
                    },
                    "rig_task_id": "0193abcd-0000-0000-0000-000000000000",
                },
            )
            print("request_id:", handle.request_id)  # вместе с model ID это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("meshy/animations", {
      action_id: 92,
      post_process: {
        fps: 60,
        operation_type: "change_fps",
      },
      rig_task_id: "0193abcd-0000-0000-0000-000000000000",
    });
    console.log("requestId:", handle.requestId); // вместе с model ID это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/meshy/animations/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"action_id\": 92, \"post_process\": {\"fps\":60,\"operation_type\":\"change_fps\"}, \"rig_task_id\": \"0193abcd-0000-0000-0000-000000000000\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/animations/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meshy/animations/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

action_id

integer

обязательно

Идентификатор действия анимации, которое нужно применить.

post_process

object

Параметры постобработки файлов анимации.

post_process.fps

integer

по умолчанию:"30"

Целевая частота кадров. По умолчанию 30. Применимо, только если operation_type имеет значение change_fps.Возможные значения: `24`, `25`, `30`, `60`

post_process.operation_type

string

обязательно

Тип выполняемой операции.Возможные значения: `change_fps`, `fbx2usdz`, `extract_armature`

rig_task_id

string

обязательно

Идентификатор успешно завершённой задачи риггинга (из POST /openapi/v1/rigging). Персонаж из этой задачи будет анимирован.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/meshy/animations/openapi.json` — того же документа, по которому он проверяет вызов перед тем, как запрос попадёт к провайдеру.

### Выходы

created_at

integer

Отметка времени создания задачи в миллисекундах.Формат: `int64`

expires_at

integer

Отметка времени истечения срока действия результата задачи в миллисекундах.Формат: `int64`

finished_at

integer

Отметка времени завершения задачи в миллисекундах. 0, если задача не завершена.Формат: `int64`

id

string

обязательно

Уникальный идентификатор задачи.

preceding_tasks

integer

Количество задач, стоящих перед этой. Имеет смысл, только если статус PENDING.

progress

integer

Прогресс задачи (0-100).Диапазон: от `0` до `100`

result

object

Содержит URL-адреса выходной анимации, если задача завершилась со статусом SUCCEEDED.

result.animation_fbx_url

string

URL-адрес для скачивания анимации в формате FBX.

result.animation_glb_url

string

URL-адрес для скачивания анимации в формате GLB.

result.processed_animation_fps_fbx_url

string

URL-адрес для скачивания анимации с изменённой частотой кадров в формате FBX.

result.processed_armature_fbx_url

string

URL-адрес для скачивания обработанного арматурного скелета в формате FBX.

result.processed_usdz_url

string

URL-адрес для скачивания обработанной анимации в формате USDZ.

started_at

integer

Отметка времени запуска задачи в миллисекундах. 0, если задача не запущена.Формат: `int64`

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

Тип задачи Animation.Возможные значения: `animate`

## Примеры

### Входы
    
    
    {
      "action_id": 92,
      "post_process": {
        "fps": 60,
        "operation_type": "change_fps"
      },
      "rig_task_id": "0193abcd-0000-0000-0000-000000000000"
    }
    

### Выходы
    
    
    {
      "created_at": 1767225600000,
      "expires_at": 1767830400000,
      "finished_at": 1767225648000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "progress": 100,
      "result": {
        "animation_fbx_url": "https://example.invalid/meshy/animations/animation.fbx",
        "animation_glb_url": "https://example.invalid/meshy/animations/animation.glb"
      },
      "started_at": 1767225601000,
      "status": "SUCCEEDED",
      "type": "animate"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meshy/animations/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meshy/animations/code)

[Uni 1](https://docs.comfy.org/ru/development/comfy-router/models/luma_2/uni-1/code)[Meshy 6](https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-6/code)
