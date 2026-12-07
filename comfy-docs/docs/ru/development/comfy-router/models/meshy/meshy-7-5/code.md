---
url: https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-7-5/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Meshy 7.5 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:36.737087+00:00
---

# Использовать Meshy 7.5 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-7-5/code/

## На этой странице

Наверх

  * Быстрый старт
  * Схема
    * Входы
    * Вариант preview
    * Вариант refine
    * Выходы
  * Примеры
    * Входы
    * Выходы
  * Перед публикацией



Meshy

# Использовать Meshy 7.5 с Comfy Router

Копировать страницуКопировать страницу

Вызов meshy/meshy-7.5 через Comfy Router: эндпоинт, структура запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `meshy/meshy-7.5`, предоставляемый Comfy Router от Meshy. **Вход:** Текст · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL: тот же вызов напрямую по HTTP. **ID модели:** `meshy/meshy-7.5` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meshy/meshy-7.5`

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
            "meshy/meshy-7.5",
            {
                "add_low_poly": True,
                "art_style": "realistic",
                "mode": "preview",
                "prompt": "a red cube",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("meshy/meshy-7.5", {
      add_low_poly: true,
      art_style: "realistic",
      mode: "preview",
      prompt: "a red cube",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-7.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"add_low_poly\": true, \"art_style\": \"realistic\", \"mode\": \"preview\", \"prompt\": \"a red cube\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/meshy/meshy-7.5/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "meshy/meshy-7.5",
                {
                    "add_low_poly": True,
                    "art_style": "realistic",
                    "mode": "preview",
                    "prompt": "a red cube",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать до завершения запроса, выдерживая Retry-After, который называет сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("meshy/meshy-7.5", {
      add_low_poly: true,
      art_style: "realistic",
      mode: "preview",
      prompt: "a red cube",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать до завершения запроса, выдерживая Retry-After, который называет сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправить. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/meshy/meshy-7.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"add_low_poly\": true, \"art_style\": \"realistic\", \"mode\": \"preview\", \"prompt\": \"a red cube\"}"
    
    # 2. Опрашивать, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-7.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Забрать. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meshy/meshy-7.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

#### Вариант `preview`

add_low_poly

boolean

по умолчанию:"false"

Если true, задача также возвращает запечённую low-poly модель с UV-развёрткой и картой нормалей в `low_poly`. Требуется ai_model meshy-7.5 или latest. Добавляет 10 кредитов Meshy, которые Meshy возвращает, если low-poly модель создать не удаётся.

ai_model

string

Модель Meshy для запуска. На маршруте Comfy Router она задаётся путём (`/v2/models/meshy/{model}`) и может быть опущена или передана как null; Router записывает модель из пути сюда после валидации. На маршруте v1 /proxy см. MeshyTextTo3DPreviewRequest, где она ограничена MeshyAiModel.

art_style

string

по умолчанию:"\"realistic\""

Опишите желаемый художественный стиль объекта.Возможные значения: `realistic`, `sculpture`

geometry_resolution

string

по умолчанию:"\"standard\""

Разрешение геометрии сгенерированной сетки. 2k и 4k запускают проход Ultra для более тонкой детализации поверхности. 2k и 4k требуют ai_model meshy-7.5, meshy-7.1 или latest.Возможные значения: `standard`, `2k`, `4k`

is_a_t_pose

boolean

по умолчанию:"false"

Устаревший. Используйте pose_mode. Нужно ли генерировать модель в A/T-позе.

low_poly_detail

string

по умолчанию:"\"low\""

Количество граней low-poly модели. high сохраняет больше граней, low — меньше. Требуется add_low_poly true.Возможные значения: `high`, `low`

low_poly_target_formats

`glb`, `fbx`, `usdz`[]

Дополнительные форматы для low-poly модели. glb включается всегда. Требуется add_low_poly true.

mode

string

обязательно

При создании задачи предпросмотра это поле должно быть установлено в «preview».Возможные значения: `preview`

moderation

boolean

по умолчанию:"false"

Если true, входное содержимое проверяется на потенциально вредоносный контент.

pose_mode

string

Укажите режим позы для сгенерированной модели.Возможные значения: `a-pose`, `t-pose`, “

prompt

string

обязательно

Опишите, что за объект представляет собой 3D-модель. Максимум 800 символов.

should_remesh

boolean

по умолчанию:"false"

Управляет включением фазы remesh. Если false, возвращается треугольная сетка наивысшей точности. По умолчанию true для Meshy 5 и false для Meshy 6 и 7.

symmetry_mode

string

по умолчанию:"\"auto\""

Управляет поведением симметрии при генерации модели.Возможные значения: `off`, `auto`, `on`

target_polycount

integer

по умолчанию:"30000"

Укажите целевое количество полигонов в сгенерированной модели. Допустимый диапазон: от 100 до 300 000.Диапазон: `100` до `300000`

topology

string

по умолчанию:"\"triangle\""

Укажите топологию сгенерированной модели.Возможные значения: `quad`, `triangle`

ultra_mode

boolean

по умолчанию:"false"

Устаревший. Используйте geometry_resolution; true эквивалентно geometry_resolution 2k. Поддерживается только когда ai_model имеет значение meshy-7, meshy-7.1, meshy-7.5 или latest. Исключение — meshy-7: geometry_resolution 2k требует meshy-7.5, meshy-7.1 или latest, поэтому на meshy-7 ultra_mode true — это способ запросить проход Ultra.

#### Вариант `refine`

ai_model

string

Модель Meshy для запуска. На маршруте Comfy Router она задаётся путём (`/v2/models/meshy/{model}`) и может быть опущена или передана как null; Router записывает модель из пути сюда после валидации. На маршруте v1 /proxy см. MeshyTextTo3DRefineRequest, где она ограничена MeshyAiModel.

enable_pbr

boolean

по умолчанию:"false"

Генерировать PBR-карты (metallic, roughness, normal) в дополнение к базовому цвету. Обратите внимание, что enable_pbr должен быть установлен в false при использовании стиля Sculpture.

mode

string

обязательно

При создании задачи refine это поле должно быть установлено в «refine».Возможные значения: `refine`

moderation

boolean

по умолчанию:"false"

Если true, входное содержимое проверяется на потенциально вредоносный контент.

preview_task_id

string

обязательно

Идентификатор соответствующей задачи предпросмотра. Статус указанной задачи предпросмотра должен быть SUCCEEDED.

texture_image_url

string

Предоставьте 2D-изображение, чтобы направлять процесс текстурирования. Поддерживаются форматы .jpg, .jpeg, .png или base64-encoded data URI.

texture_prompt

string

Предоставьте дополнительный текстовый промпт, чтобы направлять процесс текстурирования. Максимум 800 символов.

texture_resolution

string

по умолчанию:"\"2k\""

Разрешение сгенерированных текстур. Одно из 2k, 4k или 8k. 4k и 8k требуют ai_model meshy-6, meshy-7, meshy-7.1, meshy-7.5 или latest.Возможные значения: `2k`, `4k`, `8k`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/meshy/meshy-7.5/openapi.json`, того же документа, по которому он валидирует вызов, прежде чем запрос доходит до провайдера.

### Выходы

art_style

string

Неизменённый art_style, использованный при создании задачи предварительного просмотра.

created_at

integer

Временная метка создания задачи в миллисекундах.Формат: `int64`

finished_at

integer

Временная метка завершения задачи в миллисекундах. 0, если задача не завершена.Формат: `int64`

id

string

обязательно

Уникальный идентификатор задачи.

low_poly

object

Готовая low-poly модель, которую возвращает задача, если в запросе указано add_low_poly true. Передайте её id как input_task_id в Retexture, чтобы добавить цвет.

low_poly.id

string

Идентификатор задачи low-poly модели. Null, если status равен FAILED.

low_poly.model_urls

object

URL для скачивания файлов low-poly модели. glb присутствует всегда; fbx и usdz появляются, если они были запрошены в low_poly_target_formats.

low_poly.model_urls.fbx

string

URL для скачивания файла FBX.

low_poly.model_urls.glb

string

URL для скачивания файла GLB.

low_poly.model_urls.usdz

string

URL для скачивания файла USDZ.

low_poly.status

string

SUCCEEDED или FAILED. При FAILED родительская задача всё равно завершается успешно, а Meshy возвращает кредиты за low-poly.

low_poly.task_error

object

Объект ошибки, содержащий сообщение об ошибке, если задача завершилась неудачей.

low_poly.task_error.message

string

Подробное сообщение об ошибке.

low_poly.thumbnail_url

string

URL для скачивания изображения предварительного просмотра low-poly модели без текстуры.

model_urls

object

URL для скачивания файлов текстурированной 3D-модели, сгенерированной Meshy.

model_urls.fbx

string

URL для скачивания файла FBX.

model_urls.glb

string

URL для скачивания файла GLB.

model_urls.mtl

string

URL для скачивания файла MTL.

model_urls.obj

string

URL для скачивания файла OBJ.

model_urls.usdz

string

URL для скачивания файла USDZ.

negative_prompt

string

Устаревшее поле, сохранённое для обратной совместимости.

preceding_tasks

integer

Количество предшествующих задач. Имеет смысл только когда status равен PENDING.

progress

integer

Прогресс задачи. 0, если задача не начата, 100 при успешном завершении.Диапазон: `0` до `100`

prompt

string

Неизменённый промпт, использованный при создании задачи.

started_at

integer

Временная метка запуска задачи в миллисекундах. 0, если задача не начата.Формат: `int64`

status

string

обязательно

Возможные значения: `SUCCEEDED`

task_error

object

Объект ошибки, содержащий сообщение об ошибке, если задача завершилась неудачей.

task_error.message

string

Подробное сообщение об ошибке.

texture_image_url

string

URL для скачивания изображения текстуры, использованного для управления процессом текстурирования.

texture_prompt

string

Дополнительный текстовый промпт, задающий процесс текстурирования на этапе refine.

texture_richness

string

Устаревшее поле, сохранённое для обратной совместимости.

texture_urls

object[]

Массив объектов с URL текстур, сгенерированных в задаче.

texture_urls[].base_color

string

URL для скачивания изображения карты базового цвета.

texture_urls[].metallic

string

URL для скачивания изображения карты металличности.

texture_urls[].normal

string

URL для скачивания изображения карты нормалей.

texture_urls[].roughness

string

URL для скачивания изображения карты шероховатости.

thumbnail_url

string

URL для скачивания изображения-миниатюры файла модели.

type

string

Тип задачи Text to 3D.Возможные значения: `text-to-3d-preview`, `text-to-3d-refine`

video_url

string

Устаревшее поле, возвращающее URL для скачивания видео предварительного просмотра.

## Примеры

### Входы
    
    
    {
      "add_low_poly": true,
      "art_style": "realistic",
      "mode": "preview",
      "prompt": "a red cube"
    }
    

### Выходы
    
    
    {
      "art_style": "realistic",
      "created_at": 1767225600000,
      "finished_at": 1767225719000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "model_urls": {
        "fbx": "https://example.invalid/meshy/text-to-3d/model.fbx",
        "glb": "https://example.invalid/meshy/text-to-3d/model.glb",
        "mtl": "https://example.invalid/meshy/text-to-3d/model.mtl",
        "obj": "https://example.invalid/meshy/text-to-3d/model.obj",
        "usdz": "https://example.invalid/meshy/text-to-3d/model.usdz"
      },
      "progress": 100,
      "prompt": "a red cube",
      "started_at": 1767225601000,
      "status": "SUCCEEDED",
      "thumbnail_url": "https://example.invalid/meshy/text-to-3d/thumbnail.png",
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meshy/meshy-7-5/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meshy/meshy-7-5/code)

[Meshy 7.1](https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-7-1/code)[Meshy 7](https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-7/code)
