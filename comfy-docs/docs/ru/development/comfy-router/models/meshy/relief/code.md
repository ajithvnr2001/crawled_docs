---
url: https://docs.comfy.org/ru/development/comfy-router/models/meshy/relief/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Relief \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:47.154990+00:00
---

# Использовать Relief с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meshy/relief/code/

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

# Использовать Relief с Comfy Router

Копировать страницуКопировать страницу

Вызов meshy/relief через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `meshy/relief`, предоставляемого Comfy Router от Meshy. **Вход:** изображение · **Выход:** изображение + 3D

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по «сырому» HTTP. **ID модели:** `meshy/relief` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meshy/relief`

  * Дождаться результата

  * Поставить в очередь и получить позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "meshy/relief",
            {
                "image_url": "https://example.invalid/meshy/relief/logo.png",
                "variant": "low",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("meshy/relief", {
      image_url: "https://example.invalid/meshy/relief/logo.png",
      variant: "low",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/relief \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://example.invalid/meshy/relief/logo.png\", \"variant\": \"low\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/meshy/relief/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "meshy/relief",
                {
                    "image_url": "https://example.invalid/meshy/relief/logo.png",
                    "variant": "low",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указал сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера: то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("meshy/relief", {
      image_url: "https://example.invalid/meshy/relief/logo.png",
      variant: "low",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указал сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/meshy/relief/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://example.invalid/meshy/relief/logo.png\", \"variant\": \"low\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/relief/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meshy/relief/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

base_thickness_mm

number

Толщина базовой пластины в миллиметрах, от 0.1 до 10. Если remove_base равен true, не указывайте её или отправьте 0.Диапазон: от `0` до `10`

bend_angle

number

по умолчанию:"60"

Угол изгиба в градусах. При значении меньше 1 рельеф остаётся плоским.Диапазон: от `0` до `360`

bend_axis

string

`xz` (по умолчанию, изгибает левое и правое ребра) или `yz` (изгибает верхнее и нижнее ребра). Применяется только когда bend_mode равен convex или concave.

bend_mode

string

`off` (по умолчанию), `convex` или `concave`.

carving_depth_mm

number

Глубина гравировки в миллиметрах. По умолчанию 6 для variant high и 3 для variant low.Диапазон: от `0` до `60`

carving_mode

string

`emboss` (по умолчанию) или `engrave`.

color_mapping

boolean

по умолчанию:"false"

Раскрасить модель по изображению. GLB, OBJ, FBX и USDZ передают цвет, STL и 3MF остаются белыми. Стоимость не меняется.

image_url

string

обязательно

Публичный URL или data URI изображения jpg, jpeg, png или webp. Не более 20 MB и не менее 32 x 32 пикселей. Прозрачные области заполняются чёрным цветом.

mesh_resolution

integer

по умолчанию:"1024"

Количество точек по длинной стороне. Большие значения дают значительно более крупные файлы (около 150 MB GLB и 300 MB STL при 2048).Диапазон: от `512` до `2048`

removal_threshold

number

по умолчанию:"0.01"

Порог удаления фона. Применяется только когда remove_base равен true.Диапазон: от `0.01` до `1`

remove_base

boolean

по умолчанию:"false"

Срезать фон, чтобы у рельефа не было базовой пластины.

should_generate_model

boolean

по умолчанию:"true"

Установите false, чтобы получить только карту глубины, без модели и без предпросмотра. Стоимость не меняется.

size_mm

number

по умолчанию:"60"

Длина длинной стороны в миллиметрах.Диапазон: от `20` до `250`

target_formats

string[]

Форматы модели для генерации. Один или несколько из glb, obj, fbx, stl, usdz и 3mf. По умолчанию glb и stl.

variant

string

`low` (по умолчанию) даёт небольшую глубину и более мелкие детали, для лазерной обработки или работ на CNC. `high` даёт более глубокий, скульптурный рельеф, для 3D-печати. Он также задаёт значение carving_depth_mm по умолчанию.

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/meshy/relief/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

consumed_credits

integer

Кредиты Meshy, использованные задачей. 0 для задачи с ошибкой.

created_at

integer

Метка времени создания задачи в миллисекундах.Формат: `int64`

depth_map_url

string

URL для скачивания PNG-файла карты глубины 2k, 16-бит, в градациях серого. Значения относительные, не в миллиметрах.

expires_at

integer

Метка времени истечения срока действия результата задачи в миллисекундах. 0, если задача не завершена.Формат: `int64`

finished_at

integer

Метка времени завершения задачи в миллисекундах. 0, если задача не завершена.Формат: `int64`

id

string

обязательно

Уникальный идентификатор задачи.

model_urls

object

URL для скачивания файлов модели рельефа, по одному на каждый запрошенный формат. Пусто для задачи только с картой глубины.

model_urls.3mf

string

URL для скачивания файла 3MF.

model_urls.fbx

string

URL для скачивания файла FBX.

model_urls.glb

string

URL для скачивания файла GLB, в метрах.

model_urls.mtl

string

URL для скачивания файла материала MTL для файла OBJ.

model_urls.obj

string

URL для скачивания файла OBJ.

model_urls.stl

string

URL для скачивания бинарного файла STL, в миллиметрах.

model_urls.usdz

string

URL для скачивания файла USDZ.

preceding_tasks

integer

Количество предшествующих задач. Имеет смысл только когда статус имеет значение PENDING.

progress

integer

Прогресс задачи. 0, если задача не начата, 100 при успешном завершении.Диапазон: от `0` до `100`

started_at

integer

Метка времени начала задачи в миллисекундах. 0, если задача не начата.Формат: `int64`

status

string

обязательно

Возможные значения: `SUCCEEDED`

task_error

object

Объект ошибки, содержащий сообщение об ошибке, если задача завершилась с ошибкой.

task_error.message

string

Подробное сообщение об ошибке.

texture_urls

object[]

URL текстур. Присутствует только при color_mapping true.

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

URL для скачивания изображения предварительного просмотра. Пусто для задачи только с картой глубины.

type

string

Тип задачи. Всегда relief.

## Примеры

### Входы
    
    
    {
      "image_url": "https://example.invalid/meshy/relief/logo.png",
      "variant": "low"
    }
    

### Выходы
    
    
    {
      "consumed_credits": 20,
      "created_at": 1767225600000,
      "depth_map_url": "https://example.invalid/meshy/relief/depth.png",
      "finished_at": 1767225663000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "model_urls": {
        "glb": "https://example.invalid/meshy/relief/model.glb",
        "stl": "https://example.invalid/meshy/relief/model.stl"
      },
      "progress": 100,
      "started_at": 1767225601000,
      "status": "SUCCEEDED",
      "thumbnail_url": "https://example.invalid/meshy/relief/preview.png",
      "type": "relief"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meshy/relief/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meshy/relief/code)

[Meshy N1](https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-n1/code)[Remesh](https://docs.comfy.org/ru/development/comfy-router/models/meshy/remesh/code)
