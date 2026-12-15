---
url: https://docs.comfy.org/ru/development/comfy-router/models/meshy/video-to-motion/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Video To Motion \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:20:00.922311+00:00
---

# Использовать Video To Motion с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meshy/video-to-motion/code/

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

# Использовать Video To Motion с Comfy Router

Копировать страницуКопировать страницу

Вызов meshy/video-to-motion через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `meshy/video-to-motion`, предоставляемого Comfy Router от Meshy. **Вход:** Видео · **Выход:** 3D

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. В сниппетах Python и TypeScript используются SDK Comfy (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL выполняет тот же вызов по «сырому» HTTP. **ID модели:** `meshy/video-to-motion` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meshy/video-to-motion`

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
            "meshy/video-to-motion",
            {
                "video_url": "https://example.invalid/meshy/video-to-motion/dance.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("meshy/video-to-motion", {
      video_url: "https://example.invalid/meshy/video-to-motion/dance.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/video-to-motion \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"video_url\": \"https://example.invalid/meshy/video-to-motion/dance.mp4\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/meshy/video-to-motion/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "meshy/video-to-motion",
                {
                    "video_url": "https://example.invalid/meshy/video-to-motion/dance.mp4",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("meshy/video-to-motion", {
      video_url: "https://example.invalid/meshy/video-to-motion/dance.mp4",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправьте запрос. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/meshy/video-to-motion/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"video_url\": \"https://example.invalid/meshy/video-to-motion/dance.mp4\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд из каждого ответа.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/video-to-motion/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Заберите результат. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meshy/video-to-motion/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

video_url

string

обязательно

Публичный URL видео по протоколу http или https либо его data URI. Meshy списывает 5 кредитов за каждую секунду видео с округлением до целого кредита.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/meshy/video-to-motion/openapi.json`. Это тот же документ, по которому он проверяет вызов, прежде чем запрос доходит до провайдера.

### Выходы

consumed_credits

integer

Кредиты Meshy, израсходованные задачей. 0 для задачи с ошибкой. Null, если Meshy ещё не смогла прочитать списание.

created_at

integer

Метка времени создания задачи в миллисекундах.Формат: `int64`

expires_at

integer

Метка времени истечения срока действия результата задачи в миллисекундах. Null, если задача не завершена.Формат: `int64`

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

Запечённая low-poly модель, которую возвращает задача, если в запросе задано add_low_poly true. Передайте её id как input_task_id в Retexture, чтобы добавить цвет.

output.low_poly.id

string

id задачи low-poly модели. Null, когда статус FAILED.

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

Объект ошибки, содержащий сообщение об ошибке, если задача завершилась с ошибкой.

output.low_poly.task_error.message

string

Подробное сообщение об ошибке.

output.low_poly.thumbnail_url

string

URL для скачивания изображения предварительного просмотра low-poly модели без текстуры.

output.model_urls

object

URL для скачивания файлов модели, по одному на каждый созданный формат. Model Edit даёт один GLB без текстуры. Relief может вернуть пустой объект, если создана только карта глубины.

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

URL для скачивания файла материала MTL для OBJ с текстурой.

output.model_urls.obj

string

URL для скачивания файла OBJ.

output.model_urls.pre_remeshed_glb

string

URL для скачивания файла GLB до этапа ремеша, когда save_pre_remeshed_model было true.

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

URL для скачивания персонажа с ригом в формате FBX. Только для Rigging.

output.rigged_character_glb_url

string

URL для скачивания персонажа с ригом в формате GLB. Только для Rigging.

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

Изображения предварительного просмотра с четырёх сторон, если multi_view_thumbnails имел значение true.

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

Количество предшествующих задач. Имеет смысл, только когда статус PENDING.

progress

integer

Прогресс задачи. 0, если задача не запущена, 100 при успешном завершении.

started_at

integer

Временная метка запуска задачи в миллисекундах. Null, если задача не запущена.Format: `int64`

status

string

обязательно

Возможные значения: `SUCCEEDED`

task_error

object

Причина, по которой задача завершилась с ошибкой. Null, если статус не FAILED.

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

### Вход
    
    
    {
      "video_url": "https://example.invalid/meshy/video-to-motion/dance.mp4"
    }
    

### Выход
    
    
    {
      "consumed_credits": 21,
      "created_at": 1796421600000,
      "expires_at": 1796680890000,
      "finished_at": 1796421690000,
      "id": "019ae4c1-7d2a-7b10-8c4e-5a9f3d2b6e18",
      "output": {
        "duration_ms": 4200,
        "motion_format": "glb",
        "motion_url": "https://example.invalid/meshy/video-to-motion/motion.glb"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "video-to-motion"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meshy/video-to-motion/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meshy/video-to-motion/code)

[Rigging](https://docs.comfy.org/ru/development/comfy-router/models/meshy/rigging/code)[MiniMax H3 Image Highspeed](https://docs.comfy.org/ru/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)
