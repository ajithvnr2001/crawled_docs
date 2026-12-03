---
url: https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-n1/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Meshy N1 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:46.365705+00:00
---

# Использовать Meshy N1 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-n1/code/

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

# Использовать Meshy N1 с Comfy Router

Копировать страницуКопировать страницу

Вызов meshy/meshy-n1 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `meshy/meshy-n1`, предоставляемый Comfy Router от Meshy. **Вход:** изображение, 3D · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую через HTTP. **ID модели:** `meshy/meshy-n1` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meshy/meshy-n1`

  * Дождаться результата

  * Отправить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создает ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "meshy/meshy-n1",
            {
                "image_style_url": "https://example.invalid/meshy/n1/front.png",
                "model_url": "https://cdn.meshy.ai/model/example_model_2.glb",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("meshy/meshy-n1", {
      image_style_url: "https://example.invalid/meshy/n1/front.png",
      model_url: "https://cdn.meshy.ai/model/example_model_2.glb",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-n1 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_style_url\": \"https://example.invalid/meshy/n1/front.png\", \"model_url\": \"https://cdn.meshy.ai/model/example_model_2.glb\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/meshy/meshy-n1/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создает собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "meshy/meshy-n1",
                {
                    "image_style_url": "https://example.invalid/meshy/n1/front.png",
                    "model_url": "https://cdn.meshy.ai/model/example_model_2.glb",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создает собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("meshy/meshy-n1", {
      image_style_url: "https://example.invalid/meshy/n1/front.png",
      model_url: "https://cdn.meshy.ai/model/example_model_2.glb",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/meshy/meshy-n1/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_style_url\": \"https://example.invalid/meshy/n1/front.png\", \"model_url\": \"https://cdn.meshy.ai/model/example_model_2.glb\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-n1/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meshy/meshy-n1/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

ai_model

string

Модель Meshy для запуска. На маршруте Comfy Router она передаётся через путь (`/v2/models/meshy/{model}`) и может быть опущена или отправлена как null; после валидации Router записывает сюда модель из пути.

enable_original_uv

boolean

Использовать оригинальные UV модели вместо генерации новых UV.

enable_pbr

boolean

по умолчанию:"false"

meshy-n1 не генерирует PBR-карты, поэтому принимается только false.Возможные значения: `false`

image_style_url

string

Одно референсное изображение, используемое как вид спереди. Поддерживаются jpg, jpeg, png и webp, а также base64 data URI. Не отправляйте вместе с multiview_image_urls.

input_task_id

string

ID завершённой задачи Meshy, чья сетка будет текстурирована. Обязательно, если model_url не указан.

model_url

string

Публично доступный URL или data URI на 3D-модель. Поддерживаемые форматы: glb, gltf, obj, fbx, stl. Обязательно, если input_task_id не указан. Не более 7,999,999 треугольных граней.

multiview_image_urls

string[]

От одного до четырёх референсных изображений одного и того же объекта. Первое изображение является видом спереди. Не отправляйте вместе с image_style_url.

target_formats

string[]

Форматы модели для генерации. Один или несколько из glb, obj, fbx, stl, usdz и 3mf.

texture_resolution

string

по умолчанию:"\"2k\""

Разрешение текстуры карты базового цвета. meshy-n1 поддерживает только 2k.Возможные значения: `2k`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/meshy/meshy-n1/openapi.json`, того же документа, по которому он валидирует вызов до того, как запрос дойдёт до провайдера.

### Выходы

created_at

integer

Отметка времени создания задачи в миллисекундах.

expires_at

integer

Отметка времени истечения срока действия результата задачи в миллисекундах.

finished_at

integer

Отметка времени завершения задачи в миллисекундах. 0, если задача не завершена.

id

string

обязательно

Уникальный идентификатор задачи.

image_style_url

string

Входное изображение, использованное для создания задачи текстурирования.

model_urls

object

Ссылки для скачивания файлов текстурированной 3D-модели.

model_urls.fbx

string

Ссылка для скачивания файла FBX.

model_urls.glb

string

Ссылка для скачивания файла GLB.

model_urls.mtl

string

Ссылка для скачивания файла материала MTL для файла OBJ.

model_urls.obj

string

Ссылка для скачивания файла OBJ.

model_urls.stl

string

Ссылка для скачивания файла STL.

model_urls.usdz

string

Ссылка для скачивания файла USDZ.

multiview_image_urls

string[]

Референсные изображения, использованные для создания задачи текстурирования.

preceding_tasks

integer

Количество предшествующих задач. Имеет значение только когда status равен PENDING.

progress

integer

Прогресс задачи. 0, если задача не начата, 100 при успешном завершении.Диапазон: от `0` до `100`

started_at

integer

Отметка времени начала задачи в миллисекундах. 0, если задача не начата.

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

text_style_prompt

string

Текстовый промпт, использованный для создания задачи текстурирования.

texture_urls

object[]

Массив объектов URL текстур, сгенерированных в задаче.

texture_urls[].base_color

string

Ссылка для скачивания изображения карты базового цвета.

texture_urls[].metallic

string

Ссылка для скачивания изображения карты металличности.

texture_urls[].normal

string

Ссылка для скачивания изображения карты нормалей.

texture_urls[].roughness

string

Ссылка для скачивания изображения карты шероховатости.

thumbnail_url

string

Ссылка для скачивания изображения миниатюры файла модели.

type

string

Тип задачи Retexture.Возможные значения: `retexture`

## Примеры

### Входы
    
    
    {
      "image_style_url": "https://example.invalid/meshy/n1/front.png",
      "model_url": "https://cdn.meshy.ai/model/example_model_2.glb"
    }
    

### Выходы
    
    
    {
      "created_at": 1767225600000,
      "finished_at": 1767225621000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "model_urls": {
        "fbx": "https://example.invalid/meshy/retexture/model.fbx",
        "glb": "https://example.invalid/meshy/retexture/model.glb"
      },
      "progress": 100,
      "started_at": 1767225601000,
      "status": "SUCCEEDED",
      "texture_urls": [
        {
          "base_color": "https://example.invalid/meshy/retexture/texture_0.png"
        }
      ],
      "thumbnail_url": "https://example.invalid/meshy/retexture/preview.png",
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meshy/meshy-n1/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meshy/meshy-n1/code)

[Meshy 7](https://docs.comfy.org/ru/development/comfy-router/models/meshy/meshy-7/code)[Relief](https://docs.comfy.org/ru/development/comfy-router/models/meshy/relief/code)
