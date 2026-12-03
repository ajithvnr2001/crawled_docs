---
url: https://docs.comfy.org/ru/development/comfy-router/models/tencent/hy-3d-3-6/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Hy 3D 3.6 \u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:59.012958+00:00
---

# Использовать Hy 3D 3.6 в Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/tencent/hy-3d-3-6/code/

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



Tencent

# Использовать Hy 3D 3.6 в Comfy Router

Копировать страницуКопировать страницу

Вызов tencent/hy-3d-3.6 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для модели `tencent/hy-3d-3.6`, предоставляемой Comfy Router от Tencent. **Вход:** текст, изображение · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `tencent/hy-3d-3.6` **Эндпоинт:** `POST https://api.comfy.org/v2/models/tencent/hy-3d-3.6`

  * Дождаться результата

  * Поставить в очередь и забрать результат позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "tencent/hy-3d-3.6",
            {
                "generate_type": "Geometry",
                "image_url": "https://example.invalid/tencent/hy-3d-3.6/input.png",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("tencent/hy-3d-3.6", {
      generate_type: "Geometry",
      image_url: "https://example.invalid/tencent/hy-3d-3.6/input.png",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tencent/hy-3d-3.6 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"generate_type\": \"Geometry\", \"image_url\": \"https://example.invalid/tencent/hy-3d-3.6/input.png\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "tencent/hy-3d-3.6",
                {
                    "generate_type": "Geometry",
                    "image_url": "https://example.invalid/tencent/hy-3d-3.6/input.png",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, ожидая указанный сервером Retry-After.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("tencent/hy-3d-3.6", {
      generate_type: "Geometry",
      image_url: "https://example.invalid/tencent/hy-3d-3.6/input.png",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, ожидая указанный сервером Retry-After.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправьте запрос. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"generate_type\": \"Geometry\", \"image_url\": \"https://example.invalid/tencent/hy-3d-3.6/input.png\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, ожидая указанное в каждом ответе число секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Заберите результат. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

ao_strength

number

Сила ambient occlusion, от 0 до 1. Только для multi-view входа. По умолчанию 0.Диапазон: от `0` до `1`

bake_lighting

boolean

Истина сохраняет освещение и тени изображения. Ложь удаляет их. Только для Normal. По умолчанию ложь.

enable_pbr

boolean

Возвращать результаты PBR-текстур. Только для Normal. По умолчанию ложь.

face_count

integer

Целевое количество граней. По умолчанию 2000000.Диапазон: от `1000` до `2000000`

face_strict_mode

boolean

Истина задаёт точное целевое количество граней. Иначе количество корректируется по геометрической ошибке.

generate_type

string

Normal (модель с текстурами, по умолчанию) или Geometry (только геометрия). С учётом регистра.Возможные значения: `Normal`, `Geometry`

image_base64

string

Входное изображение в кодировке Base64. Те же форматы и размеры, что у image_url, до 6 МБ.

image_url

string

URL входного изображения. JPG, PNG, JPEG или WebP, от 128 до 5000 px по каждой стороне, до 10 МБ. Обязателен как вид спереди вместе с multi_view_images.

model

string

Модель для запуска. На маршруте Comfy Router она задаётся путём (`/v2/models/tencent/{model}`) и может быть опущена или отправлена как null; после валидации Router записывает сюда модель из пути.

multi_view_images

object[]

Дополнительные виды объекта, по одному изображению на каждый вид. Требует вид спереди в image_url.

multi_view_images[].view_image_url

string

обязательно

URL изображения для этого вида. JPG или PNG

multi_view_images[].view_type

string

обязательно

Вид. Одно из значений: back, left, right, top, bottom, left_front, right_front. Каждый вид не более одного раза

prompt

string

Промпт для text-to-3D, до 1024 символов UTF-8. Не отправляйте вместе с изображением.

seam_less

boolean

Истина даёт меньше швов. Ложь сохраняет больше деталей. Только для Normal. По умолчанию ложь.

style

string

Только для текстового ввода. По умолчанию нет.Возможные значения: `qinghuaci`, `china_style`, `sculpture`, `cartoon`, `cyberpunk`

tex_fmt

string

Формат текстур. Только для Normal. По умолчанию jpeg.Возможные значения: `png`, `jpeg`, `jpg`, `webp`

tex_res

string

Разрешение текстур. Только для Normal. По умолчанию 4k.Возможные значения: `2k`, `4k`, `8k`

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/tencent/hy-3d-3.6/openapi.json`, тот же документ, по которому он валидирует вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

completed_at

integer

Временная метка Unix в секундахФормат: `int64`

created_at

integer

Временная метка Unix в секундахФормат: `int64`

data

object[]

Файлы результата завершённой задачи

data[].preview_image_url

string

URL изображения предпросмотра

data[].type

string

Тип файла, например obj или glb

data[].url

string

URL файла, действителен 24 часа

error

object

Детали ошибки. Присутствует только при неудачном запросе

error.code

string

Код ошибки

error.message

string

Сообщение об ошибке

error.request_id

string

Уникальный идентификатор запроса

error.type

string

Тип ошибки

id

string

ID задачи

object

string

Тип объекта. Значение: 3d_job

request_id

string

Уникальный идентификатор запроса

status

string

Статус задачи. Одно из значений: queued, in_progress, completed, failed

## Примеры

### Входы
    
    
    {
      "generate_type": "Geometry",
      "image_url": "https://example.invalid/tencent/hy-3d-3.6/input.png"
    }
    

### Выходы
    
    
    {
      "completed_at": 1784884900,
      "created_at": 1784884760,
      "data": [
        {
          "preview_image_url": "https://example.invalid/tencent/hy-3d-3.6/preview_0.png",
          "type": "obj",
          "url": "https://example.invalid/tencent/hy-3d-3.6/model_0.zip"
        },
        {
          "preview_image_url": "https://example.invalid/tencent/hy-3d-3.6/preview_0.png",
          "type": "glb",
          "url": "https://example.invalid/tencent/hy-3d-3.6/model_0.glb"
        }
      ],
      "id": "1472100320",
      "object": "3d_job",
      "request_id": "ab3beaeb-b4aa-4387-b5aa-e2ec1bba4ef0",
      "status": "completed"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/tencent/hy-3d-3-6/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/tencent/hy-3d-3-6/code)

[Hunyuan Image 3.5](https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-image-3-5/code)[P1 20260311 Image To Model](https://docs.comfy.org/ru/development/comfy-router/models/tripo/p1-20260311-image-to-model/code)
