---
url: https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Meshy T3 Preview Image To 3D \u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:38.096485+00:00
---

# Использовать Meshy T3 Preview Image To 3D в Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code/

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



Meshy

# Использовать Meshy T3 Preview Image To 3D в Comfy Router

Копировать страницуКопировать страницу

Вызовите meshy/meshy-t3-preview-image-to-3d через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник API для `meshy/meshy-t3-preview-image-to-3d`, предоставляемого Comfy Router от Meshy. **Вход:** Изображение · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов через обычный HTTP. **ID модели:** `meshy/meshy-t3-preview-image-to-3d` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d`

  * Дождаться результата

  * Поставить в очередь и получить позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и использует его повторно при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "meshy/meshy-t3-preview-image-to-3d",
            {
                "image_url": "https://example.invalid/meshy/image-to-3d/input.png",
                "should_texture": False,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и использует его повторно при автоматических повторах.
    const { data } = await comfy.models.run("meshy/meshy-t3-preview-image-to-3d", {
      image_url: "https://example.invalid/meshy/image-to-3d/input.png",
      should_texture: false,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://example.invalid/meshy/image-to-3d/input.png\", \"should_texture\": false}"
    

То же тело, отправленное на `POST https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирают, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и использует его повторно при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "meshy/meshy-t3-preview-image-to-3d",
                {
                    "image_url": "https://example.invalid/meshy/image-to-3d/input.png",
                    "should_texture": False,
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте состояние, пока запрос не завершится, выдерживая Retry-After, который называет сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственная полезная нагрузка провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся с ошибкой или отменённый, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и использует его повторно при автоматических повторах.
    const handle = await comfy.models.submit("meshy/meshy-t3-preview-image-to-3d", {
      image_url: "https://example.invalid/meshy/image-to-3d/input.png",
      should_texture: false,
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте состояние, пока запрос не завершится, выдерживая Retry-After, который называет сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся с ошибкой или отменённый, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://example.invalid/meshy/image-to-3d/input.png\", \"should_texture\": false}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая число секунд Retry-After, указанное в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

add_low_poly

boolean

по умолчанию:"false"

Также вернуть запечённую низкополигональную модель в output.low_poly. Требуется ai_model meshy-7.5 или latest.

ai_model

string

Модель Meshy. В маршруте Comfy Router она задаётся путём (`/v2/models/meshy/{model}`), поэтому её можно опустить или отправить как null. После валидации Router записывает сюда модель, указанную в пути.

auto_polycount

boolean

Позволить Meshy выбрать количество граней по входному изображению. Применяется только к meshy-t2.5 и meshy-t3-preview. При любом другом ai_model или вместе с target_polycount Meshy отклоняет запрос с кодом 400.

auto_size

boolean

по умолчанию:"false"

Оценить реальную высоту объекта и масштабировать модель под неё.

decimation_mode

integer

Уровень сокращения граней. 1: ультра, 2: высокий, 3: средний, 4: низкий.Возможные значения: `1`, `2`, `3`, `4`

enable_pbr

boolean

по умолчанию:"false"

Создавать карты металличности, шероховатости и нормалей в дополнение к базовому цвету.

geometry_resolution

string

по умолчанию:"\"standard\""

Разрешение геометрии сетки. 2k и 4k запускают проход Ultra и требуют ai_model meshy-7.5, meshy-7.1 или latest.Возможные значения: `standard`, `2k`, `4k`

image_enhancement

boolean

по умолчанию:"true"

Позволить Meshy сначала улучшить входное изображение.

image_url

string

Публичный URL или data URI изображения jpg, jpeg или png. Обязательно, если input_task_id не указан.

input_task_id

string

ID успешно завершённой задачи Meshy, изображение которой использует Meshy. Обязательно, если image_url не указан.

low_poly_detail

string

по умолчанию:"\"low\""

Количество граней низкополигональной модели. Требуется add_low_poly со значением true.Возможные значения: `high`, `low`

low_poly_target_formats

`glb`, `fbx`, `usdz`[]

Форматы низкополигональной модели. glb включается всегда. Требуется add_low_poly со значением true.

moderation

boolean

Отфильтровать входные данные на вредоносное содержимое.

multi_view_thumbnails

boolean

Также вернуть изображения предпросмотра с четырёх сторон в output.thumbnail_urls.

origin_at

string

Положение начала координат.Возможные значения: `bottom`, `center`

pose_mode

string

Сгенерировать модель в позе A или позе T.Возможные значения: `a-pose`, `t-pose`

remove_lighting

boolean

Meshy v2 игнорирует этот параметр.

save_pre_remeshed_model

boolean

Также сохранить GLB-файл до этапа ремешинга.

should_remesh

boolean

Запустить этап ремешинга.

should_texture

boolean

по умолчанию:"true"

Если false, Meshy возвращает сетку без текстур и игнорирует параметры текстуры.

target_formats

`glb`, `obj`, `fbx`, `stl`, `usdz`, `3mf`[]

Форматы модели, которые нужно создать. Image to 3D, Multi-Image to 3D, Retexture и Relief возвращают только glb, если этот параметр не указан.

target_polycount

integer

Целевое количество полигонов сетки.

texture_image_url

string

Изображение, направляющее текстуру. Не отправляйте его вместе с texture_prompt.

texture_model

string

Модель текстуры, meshy-7 или meshy-n1. Обязательно, кроме случая, когда should_texture равен false.

texture_prompt

string

Текстовый промпт, направляющий текстуру. Не отправляйте его вместе с texture_image_url.

texture_resolution

string

по умолчанию:"\"2k\""

Разрешение текстуры. 4k и 8k требуют texture_model meshy-7.Возможные значения: `2k`, `4k`, `8k`

thumbnail_resolution

integer

по умолчанию:"512"

Размер изображения предпросмотра в пикселях.Возможные значения: `512`, `1024`

topology

string

по умолчанию:"\"triangle\""

Указать топологию сгенерированной модели.Возможные значения: `quad`, `triangle`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/meshy/meshy-t3-preview-image-to-3d/openapi.json`; это тот же документ, по которому он валидирует вызов перед передачей запроса провайдеру.

### Выходы

consumed_credits

integer

Кредиты Meshy, которые использовала задача. 0 для задачи с ошибкой. Null, если Meshy ещё не смогла прочитать сумму списания.

created_at

integer

Временная метка создания задачи в миллисекундах.Формат: `int64`

expires_at

integer

Временная метка истечения срока действия результата задачи в миллисекундах. Null, если задача не завершена.Формат: `int64`

finished_at

integer

Временная метка завершения задачи в миллисекундах. Null, если задача не завершена.Формат: `int64`

id

string

обязательно

Уникальный идентификатор задачи.

input

object

Входные данные задачи в том виде, как их возвращает Meshy.

output

object

Результат задачи. Null, пока задача не завершится успешно. Набор заполненных полей зависит от типа задачи. Поле, которое задача не создала, равно Null.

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

URL для скачивания арматуры для бега в формате GLB.

output.basic_animations.running_fbx_url

string

URL для скачивания анимации бега в формате FBX.

output.basic_animations.running_glb_url

string

URL для скачивания анимации бега в формате GLB.

output.basic_animations.walking_armature_glb_url

string

URL для скачивания арматуры для ходьбы в формате GLB.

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

Запечённая low-poly модель, которую задача возвращает, когда в запросе задано add_low_poly true. Отправьте её id как input_task_id в Retexture, чтобы добавить цвет.

output.low_poly.id

string

id задачи низкополигональной модели. Null, когда статус имеет значение FAILED.

output.low_poly.model_urls

object

URL для скачивания файлов low-poly модели. glb присутствует всегда; fbx и usdz появляются, когда этого потребовал low_poly_target_formats.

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

Объект ошибки, который содержит сообщение об ошибке, если задача завершилась с ошибкой.

output.low_poly.task_error.message

string

Подробное сообщение об ошибке.

output.low_poly.thumbnail_url

string

URL для скачивания изображения предварительного просмотра low-poly модели без текстуры.

output.model_urls

object

URL для скачивания файлов модели, по одному для каждого формата, созданного задачей. Model Edit даёт один GLB без текстуры. Relief может вернуть пустой объект, если она создала только карту глубины.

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

URL для скачивания файла материала MTL текстурированного OBJ.

output.model_urls.obj

string

URL для скачивания файла OBJ.

output.model_urls.pre_remeshed_glb

string

URL для скачивания файла GLB до этапа ремеша, когда save_pre_remeshed_model имел значение true.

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

URL для скачивания FBX-файла постобработки change_fps. Только для анимации.

output.processed_armature_fbx_url

string

URL для скачивания FBX-файла арматуры постобработки extract_armature. Только для анимации.

output.processed_usdz_url

string

URL для скачивания USDZ-файла постобработки fbx2usdz. Только для анимации.

output.rigged_character_fbx_url

string

URL для скачивания персонажа с риггом в формате FBX. Только для риггинга.

output.rigged_character_glb_url

string

URL для скачивания персонажа с риггом в формате GLB. Только для риггинга.

output.target_polycount

integer

Количество полигонов модели Smart Topology.

output.texture_urls

object[]

Текстурные карты модели. Пусто, если задача не создала текстуры.

output.texture_urls[].base_color

string

URL для скачивания карты базового цвета.

output.texture_urls[].emission

string

URL для скачивания карты эмиссии.

output.texture_urls[].metallic

string

URL для скачивания карты металличности.

output.texture_urls[].metallic_roughness

string

URL для скачивания совмещённой карты металличности и шероховатости.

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

Количество предшествующих задач. Имеет смысл только когда status имеет значение PENDING.

progress

integer

Ход выполнения задачи. 0, если задача не запущена, 100 при успешном завершении.

started_at

integer

Временная метка запуска задачи в миллисекундах. Null, если задача не запущена.Формат: `int64`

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

Ссылка на документацию для этой ошибки.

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

### Вход
    
    
    {
      "image_url": "https://example.invalid/meshy/image-to-3d/input.png",
      "should_texture": false
    }
    

### Выход
    
    
    {
      "consumed_credits": 20,
      "created_at": 1796421600000,
      "expires_at": null,
      "finished_at": 1796421719000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "output": {
        "low_poly": null,
        "model_urls": {
          "glb": "https://example.invalid/meshy/image-to-3d/model.glb"
        },
        "texture_urls": [],
        "thumbnail_url": "https://example.invalid/meshy/image-to-3d/thumbnail.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "image-to-3d"
    }
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code)

[Meshy T2.5](https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-t2-5/code)[Meshy T3 Preview](https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-t3-preview/code)
