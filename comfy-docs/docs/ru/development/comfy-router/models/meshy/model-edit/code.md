---
url: https://docs.comfy.org/ru/development/comfy-router/models/meshy/model-edit/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Model Edit \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:37.906156+00:00
---

# Использовать Model Edit с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meshy/model-edit/code/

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

# Использовать Model Edit с Comfy Router

Копировать страницуКопировать страницу

Вызов meshy/model-edit через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `meshy/model-edit`, предоставляемой Comfy Router от Meshy. **Вход:** Текст, Изображение, 3D · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`), а фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `meshy/model-edit` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meshy/model-edit`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "meshy/model-edit",
            {
                "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
                "prompt": "Make the cube taller.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("meshy/model-edit", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      prompt: "Make the cube taller.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/model-edit \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\", \"prompt\": \"Make the cube taller.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/meshy/model-edit/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "meshy/model-edit",
                {
                    "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
                    "prompt": "Make the cube taller.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос с ошибкой или отменённый запрос вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("meshy/model-edit", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      prompt: "Make the cube taller.",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос с ошибкой или отменённый запрос отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/meshy/model-edit/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\", \"prompt\": \"Make the cube taller.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After (в секундах), указанный в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/model-edit/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meshy/model-edit/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input_task_id

string

ID успешно завершённой задачи Meshy без текстуры, например задачи предпросмотра Text to 3D, задачи Image to 3D со значением should_texture false, задачи Remesh или ранее созданной задачи Model Edit. Обязательно, если model_url не указан.

model_url

string

Публичный URL, путь которого заканчивается на .glb (не более 400 MB), или data URI файла GLB (не более 100 MB). Модель должна быть без текстуры и замкнутой (watertight), без сжатия Draco. Обязательно, если input_task_id не указан.

prompt

string

обязательно

Одно предложение, описывающее изменение, не более 600 символов.

reference_image_urls

string[]

До 5 ссылочных изображений; каждое из них: публичный URL или data URI изображения PNG, JPEG или WebP размером не более 20 MB.

selection_face_indices

integer[]

Индексы граней, которые нужно редактировать. Оставьте поле пустым, чтобы редактировать всю модель.

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/meshy/model-edit/openapi.json`, того же документа, по которому проверяется вызов до того, как запрос поступит провайдеру.

### Выходы

consumed_credits

integer

Кредиты Meshy, использованные задачей. 0 для задачи с ошибкой. Null, если Meshy ещё не смог получить информацию о списании.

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

Входные данные задачи в том виде, в каком их возвращает Meshy.

output

object

Результат задачи. Null, пока задача не завершится успешно. Набор заполненных полей зависит от типа задачи. Поле, которое задача не создала, равно null.

output.alpha_thumbnail_url

string

URL-адрес для скачивания изображения предварительного просмотра с прозрачным фоном. Только для Text to 3D.

output.animation_fbx_url

string

URL-адрес для скачивания анимации в формате FBX. Только для Animation.

output.animation_glb_url

string

URL-адрес для скачивания анимации в формате GLB. Только для Animation.

output.basic_animations

object

Анимации ходьбы и бега, которые Meshy добавляет персонажу с ригом.

output.basic_animations.running_armature_glb_url

string

URL-адрес для скачивания арматуры бега в формате GLB.

output.basic_animations.running_fbx_url

string

URL-адрес для скачивания анимации бега в формате FBX.

output.basic_animations.running_glb_url

string

URL-адрес для скачивания анимации бега в формате GLB.

output.basic_animations.walking_armature_glb_url

string

URL-адрес для скачивания арматуры ходьбы в формате GLB.

output.basic_animations.walking_fbx_url

string

URL-адрес для скачивания анимации ходьбы в формате FBX.

output.basic_animations.walking_glb_url

string

URL-адрес для скачивания анимации ходьбы в формате GLB.

output.depth_map_url

string

URL-адрес для скачивания изображения карты глубины. Только для Relief.

output.duration_ms

integer

Длительность входного видео в миллисекундах, измеренная Meshy при создании задачи. Только для Video to Motion.

output.low_poly

object

Запечённая low-poly модель, которую задача возвращает, когда в запросе для add_low_poly задано true. Отправьте её id как input_task_id в Retexture, чтобы добавить цвет.

output.low_poly.id

string

ID задачи low-poly модели. Null, когда статус равен FAILED.

output.low_poly.model_urls

object

URL-адреса для скачивания файлов low-poly модели. glb всегда присутствует; fbx и usdz появляются, когда их запросил low_poly_target_formats.

output.low_poly.model_urls.fbx

string

URL-адрес для скачивания файла FBX.

output.low_poly.model_urls.glb

string

URL-адрес для скачивания файла GLB.

output.low_poly.model_urls.usdz

string

URL-адрес для скачивания файла USDZ.

output.low_poly.status

string

SUCCEEDED или FAILED. При FAILED родительская задача всё равно завершается успешно, а Meshy возвращает кредиты за low-poly.

output.low_poly.task_error

object

Объект ошибки, содержащий сообщение об ошибке, если задача завершилась с ошибкой.

output.low_poly.task_error.message

string

Подробное сообщение об ошибке.

output.low_poly.thumbnail_url

string

URL-адрес для скачивания изображения предварительного просмотра low-poly модели без текстуры.

output.model_urls

object

URL-адреса для скачивания файлов модели, по одному на каждый формат, созданный задачей. Model Edit выдаёт один GLB без текстуры. Relief может вернуть пустой объект, если создана только карта глубины.

output.model_urls.3mf

string

URL-адрес для скачивания файла 3MF.

output.model_urls.blend

string

URL-адрес для скачивания файла Blender. Только для Remesh.

output.model_urls.fbx

string

URL-адрес для скачивания файла FBX.

output.model_urls.glb

string

URL-адрес для скачивания файла GLB.

output.model_urls.mtl

string

URL-адрес для скачивания файла материала MTL текстурированного OBJ.

output.model_urls.obj

string

URL-адрес для скачивания файла OBJ.

output.model_urls.pre_remeshed_glb

string

URL-адрес для скачивания файла GLB до этапа ремеша, когда save_pre_remeshed_model имел значение true.

output.model_urls.stl

string

URL-адрес для скачивания файла STL.

output.model_urls.usdz

string

URL-адрес для скачивания файла USDZ.

output.motion_format

string

Формат клипа движения, всегда glb. Только для Video to Motion.

output.motion_url

string

URL для скачивания GLB-клипа движения с частотой 30 кадров в секунду. Только для Video to Motion.

output.processed_animation_fps_fbx_url

string

URL для скачивания FBX-файла после постобработки change_fps. Только для Animation.

output.processed_armature_fbx_url

string

URL для скачивания FBX-файла арматуры после постобработки extract_armature. Только для Animation.

output.processed_usdz_url

string

URL для скачивания USDZ-файла после постобработки fbx2usdz. Только для Animation.

output.rigged_character_fbx_url

string

URL для скачивания модели персонажа с ригом в формате FBX. Только для Rigging.

output.rigged_character_glb_url

string

URL для скачивания модели персонажа с ригом в формате GLB. Только для Rigging.

output.target_polycount

integer

Количество полигонов модели Smart Topology.

output.texture_urls

object[]

Карты текстур модели. Пусто, если задача не создала текстур.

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

Изображения предварительного просмотра с четырёх сторон, если multi_view_thumbnails имеет значение true.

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

Прогресс задачи. 0, если задача не запущена, 100 при успешном завершении.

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
      "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      "prompt": "Make the cube taller."
    }
    

### Выходы
    
    
    {
      "consumed_credits": 20,
      "created_at": 1796421600000,
      "expires_at": 1796680872000,
      "finished_at": 1796421672000,
      "id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      "output": {
        "model_urls": {
          "glb": "https://example.invalid/meshy/model-edit/model.glb"
        },
        "thumbnail_url": "https://example.invalid/meshy/model-edit/preview.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "model-edit"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meshy/model-edit/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meshy/model-edit/code)

[Meshy T3 Preview](https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-t3-preview/code)[Relief](https://docs.comfy.org/ru/development/comfy-router/models/meshy/relief/code)
