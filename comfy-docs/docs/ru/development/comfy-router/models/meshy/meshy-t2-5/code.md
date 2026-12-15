---
url: https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-t2-5/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Meshy T2.5 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:20:00.292762+00:00
---

# Использовать Meshy T2.5 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-t2-5/code/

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

# Использовать Meshy T2.5 с Comfy Router

Копировать страницуКопировать страницу

Вызов meshy/meshy-t2.5 через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `meshy/meshy-t2.5`, предоставляемый Comfy Router от Meshy. **Вход:** Текст · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `meshy/meshy-t2.5` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meshy/meshy-t2.5`

  * Дождаться результата

  * Отправить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "meshy/meshy-t2.5",
            {
                "mode": "preview",
                "prompt": "a red cube",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("meshy/meshy-t2.5", {
      mode: "preview",
      prompt: "a red cube",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-t2.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"mode\": \"preview\", \"prompt\": \"a red cube\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/meshy/meshy-t2.5/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "meshy/meshy-t2.5",
                {
                    "mode": "preview",
                    "prompt": "a red cube",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("meshy/meshy-t2.5", {
      mode: "preview",
      prompt: "a red cube",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // То же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/meshy/meshy-t2.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"mode\": \"preview\", \"prompt\": \"a red cube\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд из каждого ответа.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-t2.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meshy/meshy-t2.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

add_low_poly

boolean

по умолчанию:"false"

Не поддерживается в meshy-t2.5, который принимает только `false`. Low-poly модель требует ai_model meshy-7.5 или последнюю версию.Возможные значения: `false`

geometry_resolution

string

по умолчанию:"\"standard\""

Разрешение геометрии сгенерированной сетки. meshy-t2.5 поддерживает только `standard`.Возможные значения: `standard`

mode

string

meshy-t2.5 принимает только `preview`. Опустите `mode`, чтобы отправить тело запроса для одного вызова.Возможные значения: `preview`

ultra_mode

boolean

по умолчанию:"false"

Не поддерживается в meshy-t2.5, который принимает только `false`.Возможные значения: `false`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/meshy/meshy-t2.5/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

consumed_credits

integer

Кредиты Meshy, которые израсходовала задача. 0 для задачи с ошибкой. Null, если Meshy пока не смог прочитать списание.

created_at

integer

Метка времени создания задачи в миллисекундах.Формат: `int64`

expires_at

integer

Метка времени истечения результата задачи в миллисекундах. Null, если задача не завершена.Формат: `int64`

finished_at

integer

Метка времени завершения задачи в миллисекундах. Null, если задача не завершена.Формат: `int64`

id

string

обязательно

Уникальный идентификатор задачи.

input

object

Входные данные задачи в том виде, в каком их возвращает Meshy.

output

object

Результат задачи. Null, пока задача не завершится успешно. Набор заполненных полей зависит от типа задачи. Поле, которое задача не создала, равно null.

output.alpha_thumbnail_url

string

URL для скачивания изображения предварительного просмотра с прозрачным фоном. Только для Text to 3D.

output.animation_fbx_url

string

URL для скачивания анимации в формате FBX. Только для Animation.

output.animation_glb_url

string

URL для скачивания анимации в формате GLB. Только для Animation.

output.basic_animations

object

Анимации ходьбы и бега, которые Meshy добавляет персонажу с ригом.

output.basic_animations.running_armature_glb_url

string

URL для скачивания арматуры бега в формате GLB.

output.basic_animations.running_fbx_url

string

URL для скачивания анимации бега в формате FBX.

output.basic_animations.running_glb_url

string

URL для скачивания анимации бега в формате GLB.

output.basic_animations.walking_armature_glb_url

string

URL для скачивания арматуры ходьбы в формате GLB.

output.basic_animations.walking_fbx_url

string

URL для скачивания анимации ходьбы в формате FBX.

output.basic_animations.walking_glb_url

string

URL для скачивания анимации ходьбы в формате GLB.

output.depth_map_url

string

URL для скачивания изображения карты глубины. Только для Relief.

output.duration_ms

integer

Длительность входного видео в миллисекундах, измеренная Meshy при создании задачи. Только для Video to Motion.

output.low_poly

object

Запечённая low-poly модель, которую задача возвращает, если в запросе указано add_low_poly true. Передайте её id как input_task_id в Retexture, чтобы добавить цвет.

output.low_poly.id

string

Идентификатор задачи low-poly модели. Null, когда status равен FAILED.

output.low_poly.model_urls

object

URL для скачивания файлов low-poly модели. glb присутствует всегда; fbx и usdz появляются, если их запросили через low_poly_target_formats.

output.low_poly.model_urls.fbx

string

URL для скачивания файла FBX.

output.low_poly.model_urls.glb

string

URL для скачивания файла GLB.

output.low_poly.model_urls.usdz

string

URL для скачивания файла USDZ.

output.low_poly.status

string

SUCCEEDED или FAILED. При FAILED родительская задача всё равно завершается успешно, а Meshy возвращает кредиты за low-poly.

output.low_poly.task_error

object

Объект ошибки, содержащий сообщение об ошибке, если задача завершилась неудачно.

output.low_poly.task_error.message

string

Подробное сообщение об ошибке.

output.low_poly.thumbnail_url

string

URL для скачивания изображения предварительного просмотра low-poly модели без текстуры.

output.model_urls

object

URL для скачивания файлов модели, по одному на каждый созданный задачей формат. Model Edit даёт один GLB без текстуры. Relief может вернуть пустой объект, если создал только карту глубины.

output.model_urls.3mf

string

URL для скачивания файла 3MF.

output.model_urls.blend

string

URL для скачивания файла Blender. Только для Remesh.

output.model_urls.fbx

string

URL для скачивания файла FBX.

output.model_urls.glb

string

URL для скачивания файла GLB.

output.model_urls.mtl

string

URL для скачивания файла материалов MTL текстурированного OBJ.

output.model_urls.obj

string

URL для скачивания файла OBJ.

output.model_urls.pre_remeshed_glb

string

URL для скачивания файла GLB до шага remesh, когда save_pre_remeshed_model был true.

output.model_urls.stl

string

URL для скачивания файла STL.

output.model_urls.usdz

string

URL для скачивания файла USDZ.

output.motion_format

string

Формат клипа движения, всегда glb. Только для Video to Motion.

output.motion_url

string

URL для скачивания GLB-клипа движения с частотой 30 кадров в секунду. Только для Video to Motion.

output.processed_animation_fps_fbx_url

string

URL для скачивания FBX-файла постобработки change_fps. Только для Animation.

output.processed_armature_fbx_url

string

URL для скачивания FBX-файла арматуры постобработки extract_armature. Только для Animation.

output.processed_usdz_url

string

URL для скачивания USDZ-файла постобработки fbx2usdz. Только для Animation.

output.rigged_character_fbx_url

string

URL для скачивания персонажа с риггингом в формате FBX. Только для Rigging.

output.rigged_character_glb_url

string

URL для скачивания персонажа с риггингом в формате GLB. Только для Rigging.

output.target_polycount

integer

Количество полигонов модели Smart Topology.

output.texture_urls

object[]

Карты текстур модели. Пусто, если задача не создала текстуры.

output.texture_urls[].base_color

string

URL для скачивания карты базового цвета.

output.texture_urls[].emission

string

URL для скачивания карты излучения.

output.texture_urls[].metallic

string

URL для скачивания карты металличности.

output.texture_urls[].metallic_roughness

string

URL для скачивания объединённой карты металличности и шероховатости.

output.texture_urls[].normal

string

URL для скачивания карты нормалей.

output.texture_urls[].roughness

string

URL для скачивания карты шероховатости.

output.thumbnail_url

string

URL для скачивания изображения предварительного просмотра.

output.thumbnail_urls

object

Изображения предварительного просмотра с четырёх сторон, если multi_view_thumbnails имело значение true.

output.thumbnail_urls.back

string

URL для скачивания изображения предварительного просмотра сзади.

output.thumbnail_urls.front

string

URL для скачивания изображения предварительного просмотра спереди.

output.thumbnail_urls.left

string

URL для скачивания изображения предварительного просмотра слева.

output.thumbnail_urls.right

string

URL для скачивания изображения предварительного просмотра справа.

preceding_tasks

integer

Количество предшествующих задач. Имеет смысл, только когда статус равен PENDING.

progress

integer

Прогресс задачи. 0, если задача не начата, 100 при успешном завершении.

started_at

integer

Метка времени начала задачи в миллисекундах. Null, если задача не начата.Формат: `int64`

status

string

обязательно

Возможные значения: `SUCCEEDED`

task_error

object

Причина сбоя задачи. Null, если статус не равен FAILED.

task_error.code

string

Код ошибки.

task_error.doc_url

string

Ссылка на документацию по ошибке.

task_error.message

string

Подробное сообщение об ошибке.

task_error.type

string

Тип ошибки.

type

string

Тип задачи, например model-edit.

## Примеры

### Входы
    
    
    {
      "mode": "preview",
      "prompt": "a red cube"
    }
    

### Выходы
    
    
    {
      "consumed_credits": 20,
      "created_at": 1796421600000,
      "expires_at": null,
      "finished_at": 1796421719000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "output": {
        "low_poly": null,
        "model_urls": {
          "fbx": "https://example.invalid/meshy/text-to-3d/model.fbx",
          "glb": "https://example.invalid/meshy/text-to-3d/model.glb",
          "mtl": "https://example.invalid/meshy/text-to-3d/model.mtl",
          "obj": "https://example.invalid/meshy/text-to-3d/model.obj",
          "stl": "https://example.invalid/meshy/text-to-3d/model.stl",
          "usdz": "https://example.invalid/meshy/text-to-3d/model.usdz"
        },
        "texture_urls": [],
        "thumbnail_url": "https://example.invalid/meshy/text-to-3d/thumbnail.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "text-to-3d-preview"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meshy/meshy-t2-5/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meshy/meshy-t2-5/code)

[Meshy N1](https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-n1/code)[Relief](https://docs.comfy.org/ru/development/comfy-router/models/meshy/relief/code)
