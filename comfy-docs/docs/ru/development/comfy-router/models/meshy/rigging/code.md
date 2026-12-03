---
url: https://docs.comfy.org/ru/development/comfy-router/models/meshy/rigging/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Rigging \u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:46.858814+00:00
---

# Использовать Rigging в Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meshy/rigging/code/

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

# Использовать Rigging в Comfy Router

Копировать страницуКопировать страницу

Вызов meshy/rigging через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `meshy/rigging`, предоставляется Comfy Router от Meshy. **Вход:** 3D · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по обычному HTTP. **ID модели:** `meshy/rigging` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meshy/rigging`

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
            "meshy/rigging",
            {
                "height_meters": 1.8,
                "input_task_id": "0193abcd-0000-0000-0000-000000000000",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("meshy/rigging", {
      height_meters: 1.8,
      input_task_id: "0193abcd-0000-0000-0000-000000000000",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/rigging \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"height_meters\": 1.8, \"input_task_id\": \"0193abcd-0000-0000-0000-000000000000\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/meshy/rigging/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "meshy/rigging",
                {
                    "height_meters": 1.8,
                    "input_task_id": "0193abcd-0000-0000-0000-000000000000",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели, это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, ожидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся с ошибкой или отменённый, вызовет здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("meshy/rigging", {
      height_meters: 1.8,
      input_task_id: "0193abcd-0000-0000-0000-000000000000",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели, это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, ожидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся с ошибкой или отменённый, будет отклонён здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/meshy/rigging/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"height_meters\": 1.8, \"input_task_id\": \"0193abcd-0000-0000-0000-000000000000\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, ожидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/rigging/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meshy/rigging/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

height_meters

number

по умолчанию:"1.7"

Приблизительный рост модели персонажа в метрах. Должен быть положительным числом.Диапазон: от `0` до `…`

include_fingers

boolean

по умолчанию:"false"

Добавлять ли кости пальцев к кистям персонажа. Только для biped-скелета; при указании texture_image_url, quadruped-скелета или input_task_id с quad-топологией Meshy отклоняет запрос с кодом 400, а модель, которую можно риггинговать только без пальцев, с кодом 422 (средства не списываются). Кости пальцев не влияют на стоимость в кредитах. По умолчанию false.

input_task_id

string

Задача, результат которой нужно привязать к скелету. Обязательна, если не указан model_url.

model_url

string

Публично доступный URL или Data URI на текстурированный GLB-файл гуманоида. Обязателен, если не указан input_task_id.

skeleton_template

string

по умолчанию:"\"meshyrig\""

Скелет для персонажа с ригом, задающий имена костей и иерархию. Только для biped-скелета. При значении, отличном от meshyrig (или при include_fingers true), выходные файлы будут в метрах и используют кости этого скелета вместо стандартных файлов meshyrig с 24 костями в сантиметрах; задача анимации, созданная из этого рига, использует тот же скелет. Любое другое значение отклоняется. По умолчанию meshyrig.Возможные значения: `meshyrig`, `mixamo`, `ue5_mannequin`, `max_biped`, `unity_humanoid`, `maya_human_ik`, `blender_rigify_basic_human`, `cc5_hd_neutral_base`, `daz_genesis9`

texture_image_url

string

Изображение базового цвета текстуры с UV-развёрткой модели. Публично доступный URL или Data URI. Поддерживается формат .png.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/meshy/rigging/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

created_at

integer

Время создания задачи в миллисекундах.Формат: `int64`

expires_at

integer

Время истечения срока действия результата задачи в миллисекундах.Формат: `int64`

finished_at

integer

Время завершения задачи в миллисекундах. 0, если задача не завершена.Формат: `int64`

id

string

обязательно

Уникальный идентификатор задачи.

preceding_tasks

integer

Количество предшествующих задач. Имеет смысл, только когда статус PENDING.

progress

integer

Прогресс задачи (0-100). 0, если задача не начата, 100, если выполнена успешно.Диапазон: от `0` до `100`

result

object

Содержит URL выходных ресурсов, если задача завершилась со статусом SUCCEEDED.

result.basic_animations

object

Содержит URL анимаций по умолчанию.

result.basic_animations.running_armature_glb_url

string

URL для скачивания арматуры анимации бега в формате GLB.

result.basic_animations.running_fbx_url

string

URL для скачивания анимации бега в формате FBX (со скином).

result.basic_animations.running_glb_url

string

URL для скачивания анимации бега в формате GLB (со скином).

result.basic_animations.walking_armature_glb_url

string

URL для скачивания арматуры анимации ходьбы в формате GLB.

result.basic_animations.walking_fbx_url

string

URL для скачивания анимации ходьбы в формате FBX (со скином).

result.basic_animations.walking_glb_url

string

URL для скачивания анимации ходьбы в формате GLB (со скином).

result.rigged_character_fbx_url

string

URL для скачивания персонажа с ригом в формате FBX.

result.rigged_character_glb_url

string

URL для скачивания персонажа с ригом в формате GLB.

started_at

integer

Время запуска задачи в миллисекундах. 0, если задача не начата.Формат: `int64`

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

Тип задачи Rigging.Возможные значения: `rig`

## Примеры

### Входы
    
    
    {
      "height_meters": 1.8,
      "input_task_id": "0193abcd-0000-0000-0000-000000000000"
    }
    

### Выходы
    
    
    {
      "created_at": 1767225600000,
      "expires_at": 1767830400000,
      "finished_at": 1767225712000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "progress": 100,
      "result": {
        "basic_animations": {
          "running_glb_url": "https://example.invalid/meshy/rigging/running.glb",
          "walking_glb_url": "https://example.invalid/meshy/rigging/walking.glb"
        },
        "rigged_character_fbx_url": "https://example.invalid/meshy/rigging/character.fbx",
        "rigged_character_glb_url": "https://example.invalid/meshy/rigging/character.glb"
      },
      "started_at": 1767225601000,
      "status": "SUCCEEDED",
      "type": "rig"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meshy/rigging/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meshy/rigging/code)

[Remesh](https://docs.comfy.org/ru/development/comfy-router/models/meshy/remesh/code)[MiniMax H3 Image Highspeed](https://docs.comfy.org/ru/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)
