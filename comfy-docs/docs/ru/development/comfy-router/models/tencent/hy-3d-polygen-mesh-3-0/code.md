---
url: https://docs.comfy.org/ru/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Hy 3D Polygen Mesh 3.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:52.261384+00:00
---

# Использовать Hy 3D Polygen Mesh 3.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code/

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

# Использовать Hy 3D Polygen Mesh 3.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов tencent/hy-3d-polygen-mesh-3.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `tencent/hy-3d-polygen-mesh-3.0`, предоставляемой Comfy Router от Tencent. **Вход:** 3D · **Выход:** 3D

Эта модель работает только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests` и опрашивайте результат, как показано во фрагментах ниже. Синхронный маршрут (`POST /v2/models/tencent/hy-3d-polygen-mesh-3.0`) возвращает `403` / `not_enabled`. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `tencent/hy-3d-polygen-mesh-3.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests` Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "tencent/hy-3d-polygen-mesh-3.0",
                {
                    "glb_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/input.glb",
                    "num_of_faces": 20000,
                    "polygon_type": "triangle",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("tencent/hy-3d-polygen-mesh-3.0", {
      glb_url: "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/input.glb",
      num_of_faces: 20000,
      polygon_type: "triangle",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"glb_url\": \"https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/input.glb\", \"num_of_faces\": 20000, \"polygon_type\": \"triangle\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

ascii_fbx_url

string

URL входной модели в формате ASCII FBX. До 150 МБ и 2000000 граней.

disable_normalization

boolean

True отключает нормализацию выходной модели. По умолчанию false.

fbx_url

string

URL входной модели в двоичном формате FBX. До 150 МБ и 2000000 граней.

glb_url

string

URL входной модели в формате GLB. До 150 МБ и 2000000 граней.

model

string

Модель для запуска. В маршруте Comfy Router она передаётся через путь (`/v2/models/tencent/{model}`) и может быть опущена или отправлена как null; Router записывает сюда модель из пути после валидации.

num_of_faces

integer

Целевое количество граней, от 100 до 60000. По умолчанию 20000. При значении 0 используется значение по умолчанию.Диапазон: `0`–`60000`

obj_url

string

URL входной модели в формате OBJ. До 150 МБ и 2000000 граней.

polygon_type

string

Тип граней выходной модели. По умолчанию triangle.Возможные значения: `triangle`, `quadrilateral`

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/tencent/hy-3d-polygen-mesh-3.0/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

completed_at

integer

Временная метка Unix в секундахФормат: `int64`

created_at

integer

Временная метка Unix в секундахФормат: `int64`

data

object[]

Файлы результатов завершённой задачи

data[].fbx_url

string

Только для hy-3d-polygen-mesh-3.0. URL файла FBX, действителен в течение 24 часов

data[].glb_url

string

Только для hy-3d-polygen-mesh-3.0. URL файла GLB, действителен в течение 24 часов

data[].image_url

string

Только для hy-3d-polygen-mesh-3.0. URL рендера выходной модели

data[].obj_url

string

Только для hy-3d-polygen-mesh-3.0. URL файла OBJ, действителен в течение 24 часов

data[].preview_image_url

string

URL предварительного просмотра изображения

data[].quads_info

string

Только для hy-3d-polygen-mesh-3.0. Данные четырёхугольных граней, если polygon_type имеет значение quadrilateral

data[].type

string

Тип файла, например obj или glb

data[].url

string

URL файла, действителен в течение 24 часов

error

object

Детали ошибки. Присутствует только при запросе с ошибкой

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

Статус задачи. Одно из значений: В очереди, выполняется, Завершено, Ошибка.

## Примеры

### Входы
    
    
    {
      "glb_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/input.glb",
      "num_of_faces": 20000,
      "polygon_type": "triangle"
    }
    

### Выходы
    
    
    {
      "completed_at": 1784884900,
      "created_at": 1784884760,
      "data": [
        {
          "fbx_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/model.fbx",
          "glb_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/model.glb",
          "image_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/render.png",
          "obj_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/model.obj"
        }
      ],
      "id": "1472100321",
      "object": "3d_job",
      "request_id": "0d5a2f0c-7b1e-4c0a-9a53-3f1c1f0a7d11",
      "status": "completed"
    }
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Последнее изменение 24 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code)

[Hy 3D 3.6](https://docs.comfy.org/ru/development/comfy-router/models/tencent/hy-3d-3-6/code)[P1 20260311 Image To Model](https://docs.comfy.org/ru/development/comfy-router/models/tripo/p1-20260311-image-to-model/code)
