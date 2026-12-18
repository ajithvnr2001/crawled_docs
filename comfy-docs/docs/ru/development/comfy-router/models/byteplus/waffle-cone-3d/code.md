---
url: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/waffle-cone-3d/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Waffle Cone 3D \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:52.714963+00:00
---

# Использовать Waffle Cone 3D с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/waffle-cone-3d/code/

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



BytePlus

# Использовать Waffle Cone 3D с Comfy Router

Копировать страницуКопировать страницу

Вызов byteplus/waffle-cone-3d через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `byteplus/waffle-cone-3d`, предоставляемой Comfy Router от BytePlus. **Вход:** Изображение · **Выход:** 3D

Эта модель работает только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests` и опрашивайте результат, как показано во фрагментах ниже. Синхронный маршрут (`POST /v2/models/byteplus/waffle-cone-3d`) возвращает `403` / `not_enabled`. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `byteplus/waffle-cone-3d` **Эндпоинт:** `POST https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests` Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого.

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
                "byteplus/waffle-cone-3d",
                {
                    "content": [
                        {
                            "image_url": {
                                "url": "https://example.invalid/seed3d-3.0/front.png",
                            },
                            "role": "front_view",
                            "type": "image_url",
                        },
                    ],
                    "file_format": "glb",
                    "geometry_quality": "high",
                    "texture": True,
                    "texture_resolution": "4k",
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
    const handle = await comfy.models.submit("byteplus/waffle-cone-3d", {
      content: [
        {
          image_url: {
            url: "https://example.invalid/seed3d-3.0/front.png",
          },
          role: "front_view",
          type: "image_url",
        },
      ],
      file_format: "glb",
      geometry_quality: "high",
      texture: true,
      texture_resolution: "4k",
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
    curl https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"image_url\":{\"url\":\"https://example.invalid/seed3d-3.0/front.png\"},\"role\":\"front_view\",\"type\":\"image_url\"}], \"file_format\": \"glb\", \"geometry_quality\": \"high\", \"texture\": true, \"texture_resolution\": \"4k\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

content

object[]

обязательно

Референсные изображения одного объекта. Сначала укажите вид спереди; добавьте виды сзади и сбоку, чтобы лучше показать части, которые не видны на виде спереди.

content[].image_url

object

content[].image_url.url

string

обязательно

URL-адрес `http(s)` или data URL в формате base64 с изображением.

content[].role

string

Ракурс, который показывает изображение: front_view, back_view, left_view, right_view, top_view или bottom_view.

content[].type

string

обязательно

Тип содержимого. Используйте `image_url`.

file_format

string

Формат вывода: один из glb, obj, fbx, usd, usdz, 3mf или stl. stl используется только для моделей без текстур.

geometry_detail

string

При значениях high, xhigh и ultra: отдавать предпочтение более гладким поверхностям или мелкой детализации поверхности.

geometry_quality

string

Уровень детализации геометрии: low, medium, high, xhigh или ultra. Каждый уровень использует фиксированное количество токенов.

model

string

ID модели. Маршрутизатор заполняет его из пути.

preserve_uv

boolean

Оставить ли существующую UV-развёртку.

texture

boolean

Указывает, следует ли генерировать PBR-текстуры. Установите false для сетки без текстуры.

texture_resolution

string

Разрешение текстуры: 4k (по умолчанию) или 8k.

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/byteplus/waffle-cone-3d/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

content

object

content.file_url

string

URL zip-архива, содержащего файл модели и её текстурные карты.

created_at

integer

id

string

ID задачи.

model

string

ID модели.

status

string

Статус задачи. У завершённой задачи отображается succeeded.

updated_at

integer

usage

object

usage.completion_tokens

integer

usage.total_tokens

integer

## Примеры

### Входы
    
    
    {
      "content": [
        {
          "image_url": {
            "url": "https://example.invalid/seed3d-3.0/front.png"
          },
          "role": "front_view",
          "type": "image_url"
        }
      ],
      "file_format": "glb",
      "geometry_quality": "high",
      "texture": true,
      "texture_resolution": "4k"
    }
    

### Выходы
    
    
    {
      "content": {
        "file_url": "https://example.invalid/seed3d-3.0/result.zip"
      },
      "created_at": 1796745600,
      "id": "cgt-20261208000000-abcde",
      "model": "waffle-cone-3d",
      "status": "succeeded",
      "updated_at": 1796746000,
      "usage": {
        "completion_tokens": 58000,
        "total_tokens": 58000
      }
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/byteplus/waffle-cone-3d/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/byteplus/waffle-cone-3d/code)

[Seedream 5.5 261028](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedream-5-5-261028/code)[Omnihuman 2.0](https://docs.comfy.org/ru/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code)
