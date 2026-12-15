---
url: https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-7-retexture/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Meshy 7 Retexture \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:59.579913+00:00
---

# Использовать Meshy 7 Retexture с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-7-retexture/code/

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

# Использовать Meshy 7 Retexture с Comfy Router

Копировать страницуКопировать страницу

Вызов meshy/meshy-7-retexture через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Ссылка на API для `meshy/meshy-7-retexture`, предоставляемого Comfy Router от Meshy. **Вход:** Text, Image, 3D · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL представляет собой тот же вызов через обычный HTTP. **Model ID:** `meshy/meshy-7-retexture` **Endpoint:** `POST https://api.comfy.org/v2/models/meshy/meshy-7-retexture`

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
            "meshy/meshy-7-retexture",
            {
                "model_url": "https://cdn.meshy.ai/model/example_model_2.glb",
                "texture_prompt": "red brick",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("meshy/meshy-7-retexture", {
      model_url: "https://cdn.meshy.ai/model/example_model_2.glb",
      texture_prompt: "red brick",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-7-retexture \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"model_url\": \"https://cdn.meshy.ai/model/example_model_2.glb\", \"texture_prompt\": \"red brick\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/meshy/meshy-7-retexture/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "meshy/meshy-7-retexture",
                {
                    "model_url": "https://cdn.meshy.ai/model/example_model_2.glb",
                    "texture_prompt": "red brick",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственная полезная нагрузка провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("meshy/meshy-7-retexture", {
      model_url: "https://cdn.meshy.ai/model/example_model_2.glb",
      texture_prompt: "red brick",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/meshy/meshy-7-retexture/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"model_url\": \"https://cdn.meshy.ai/model/example_model_2.glb\", \"texture_prompt\": \"red brick\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-7-retexture/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meshy/meshy-7-retexture/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

enable_pbr

boolean

по умолчанию:"false"

Создавать карты металличности, шероховатости и нормалей в дополнение к базовому цвету.

input_task_id

string

ID успешно завершённой задачи Meshy для ретекстурирования. Обязательно, если model_url не указан.

model_url

string

Публичный URL или data URI модели glb, gltf, obj, fbx или stl. Обязательно, если input_task_id не указан.

multiview_image_urls

string[]

От 1 до 4 изображений объекта с разных сторон, которые задают новую текстуру.

remove_lighting

boolean

Meshy v2 игнорирует этот параметр.

target_formats

`glb`, `obj`, `fbx`, `stl`, `usdz`, `3mf`[]

Форматы модели, которые нужно создать. Image to 3D, Multi-Image to 3D, Retexture и Relief дают только glb, если этот параметр не указан.

texture_image_url

string

Изображение, которое задаёт новую текстуру.

texture_model

string

Модель текстуры Meshy. На маршруте Comfy Router её задаёт путь (`/v2/models/meshy/{model}`), поэтому параметр можно не указывать или передать как null. После валидации Router записывает сюда meshy-7.

texture_prompt

string

Текстовый промпт, описывающий новую текстуру.

texture_resolution

string

по умолчанию:"\"2k\""

Разрешение текстуры.Возможные значения: `2k`, `4k`, `8k`

thumbnail_resolution

integer

по умолчанию:"512"

Размер изображения предпросмотра в пикселях.Возможные значения: `512`, `1024`

uv_mode

string

по умолчанию:"\"auto\""

auto сохраняет пригодные UV и создаёт новые в остальных случаях. preserve сохраняет исходные UV. regenerate создаёт новые UV.Возможные значения: `auto`, `preserve`, `regenerate`

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/meshy/meshy-7-retexture/openapi.json`, тем же документом, по которому он валидирует вызов до того, как запрос дойдёт до провайдера.

### Выходы

consumed_credits

integer

Кредиты Meshy, израсходованные на задачу. 0 для неудачной задачи. Null, если Meshy ещё не смог получить данные о списании.

created_at

integer

Временная метка создания задачи в миллисекундах.Формат: `int64`

expires_at

integer

Временная метка истечения срока хранения результата задачи в миллисекундах. Null, если задача не завершена.Формат: `int64`

finished_at

integer

Временная метка завершения задачи в миллисекундах. Null, если задача не завершена.Формат: `int64`

id

string

обязательно

Уникальный идентификатор задачи.

input

object

Входные данные задачи в том виде, в котором их возвращает Meshy.

output

object

Результат задачи. Null, пока задача не завершится успешно. Набор полей зависит от типа задачи. Поле, которое задача не создала, равно null.

output.alpha_thumbnail_url

string

URL для скачивания изображения предварительного просмотра с прозрачным фоном. Только Text to 3D.

output.animation_fbx_url

string

URL для скачивания анимации в формате FBX. Только Animation.

output.animation_glb_url

string

URL для скачивания анимации в формате GLB. Только Animation.

output.basic_animations

object

Анимации ходьбы и бега, которые Meshy добавляет к риггированному персонажу.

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

URL для скачивания изображения карты глубины. Только Relief.

output.duration_ms

integer

Длительность входного видео в миллисекундах, измеренная Meshy при создании задачи. Только Video to Motion.

output.low_poly

object

Запечённая low-poly модель, которую задача возвращает, если в запросе указано add_low_poly true. Передайте её id как input_task_id в Retexture, чтобы добавить цвет.

output.low_poly.id

string

Id задачи low-poly модели. Null, если статус FAILED.

output.low_poly.model_urls

object

URL для скачивания файлов low-poly модели. glb присутствует всегда; fbx и usdz появляются, если их запросил low_poly_target_formats.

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

Объект ошибки, содержащий сообщение об ошибке, если задача завершилась неудачей.

output.low_poly.task_error.message

string

Подробное сообщение об ошибке.

output.low_poly.thumbnail_url

string

URL для скачивания изображения предварительного просмотра low-poly модели без текстуры.

output.model_urls

object

URL для скачивания файлов модели, по одному на каждый формат, созданный задачей. Model Edit выдаёт один GLB без текстуры. Relief может вернуть пустой объект, если создана только карта глубины.

output.model_urls.3mf

string

URL для скачивания файла 3MF.

output.model_urls.blend

string

URL для скачивания файла Blender. Только Remesh.

output.model_urls.fbx

string

URL для скачивания файла FBX.

output.model_urls.glb

string

URL для скачивания файла GLB.

output.model_urls.mtl

string

URL для скачивания файла материала MTL для текстурированного OBJ.

output.model_urls.obj

string

URL для скачивания файла OBJ.

output.model_urls.pre_remeshed_glb

string

URL для скачивания файла GLB до этапа remesh, когда save_pre_remeshed_model был true.

output.model_urls.stl

string

URL для скачивания файла STL.

output.model_urls.usdz

string

URL для скачивания файла USDZ.

output.motion_format

string

Формат клипа движения, всегда glb. Только Video to Motion.

output.motion_url

string

URL для скачивания GLB-клипа движения с частотой 30 кадров в секунду. Только для Video to Motion.

output.processed_animation_fps_fbx_url

string

URL для скачивания FBX-файла постобработки change_fps. Только для анимации.

output.processed_armature_fbx_url

string

URL для скачивания FBX-файла арматуры постобработки extract_armature. Только для анимации.

output.processed_usdz_url

string

URL для скачивания USDZ-файла постобработки fbx2usdz. Только для анимации.

output.rigged_character_fbx_url

string

URL для скачивания персонажа со скелетом в формате FBX. Только для риггинга.

output.rigged_character_glb_url

string

URL для скачивания персонажа со скелетом в формате GLB. Только для риггинга.

output.target_polycount

integer

Количество полигонов модели Smart Topology.

output.texture_urls

object[]

Карты текстур модели. Пусто, если задача не создавала текстуры.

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

Изображения предварительного просмотра с четырёх сторон, если multi_view_thumbnails был равен true.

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

Количество задач перед текущей. Имеет смысл, только когда status равен PENDING.

progress

integer

Прогресс задачи. 0, если задача не начата, 100 при успешном завершении.

started_at

integer

Временная метка начала задачи в миллисекундах. Null, если задача не начата.Формат: `int64`

status

string

обязательно

Возможные значения: `SUCCEEDED`

task_error

object

Причина сбоя задачи. Null, если status не равен FAILED.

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
      "model_url": "https://cdn.meshy.ai/model/example_model_2.glb",
      "texture_prompt": "red brick"
    }
    

### Выходы
    
    
    {
      "consumed_credits": 10,
      "created_at": 1796421600000,
      "expires_at": null,
      "finished_at": 1796421621000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "output": {
        "model_urls": {
          "glb": "https://example.invalid/meshy/retexture/model.glb"
        },
        "texture_urls": [
          {
            "base_color": "https://example.invalid/meshy/retexture/texture_0.png",
            "metallic": null,
            "normal": null,
            "roughness": null
          }
        ],
        "thumbnail_url": "https://example.invalid/meshy/retexture/preview.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "retexture"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meshy/meshy-7-retexture/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meshy/meshy-7-retexture/code)

[Meshy 7.5](https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-7-5/code)[Meshy 7](https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-7/code)
