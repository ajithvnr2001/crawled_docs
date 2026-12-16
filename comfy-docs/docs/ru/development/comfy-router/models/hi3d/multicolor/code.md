---
url: https://docs.comfy.org/ru/development/comfy-router/models/hi3d/multicolor/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Multicolor \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:36.421971+00:00
---

# Использовать Multicolor с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/hi3d/multicolor/code/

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



Hi3d

# Использовать Multicolor с Comfy Router

Копировать страницуКопировать страницу

Вызов hi3d/multicolor через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `hi3d/multicolor`, предоставляемого Comfy Router от Hi3d. **Вход:** 3D · **Выход:** 3D

Эта модель работает только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/hi3d/multicolor/requests` и опрашивайте результат, как показано во фрагментах ниже. Синхронный маршрут (`POST /v2/models/hi3d/multicolor`) отвечает `403` / `not_enabled`. В разделе [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описаны статус, отмена и получение результата.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. В примерах на Python и TypeScript используются Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); пример cURL выполняет тот же вызов по обычному HTTP. **ID модели:** `hi3d/multicolor` **Эндпоинт:** `POST https://api.comfy.org/v2/models/hi3d/multicolor/requests` Router отвечает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Считывает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и повторно использует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "hi3d/multicolor",
                {
                    "format": "6",
                    "mesh_url": "https://example.invalid/hi3d/textured.glb",
                    "number_color": 4,
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте до завершения запроса, ожидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Считывает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и повторно использует его при автоматических повторах.
    const handle = await comfy.models.submit("hi3d/multicolor", {
      format: "6",
      mesh_url: "https://example.invalid/hi3d/textured.glb",
      number_color: 4,
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте до завершения запроса, ожидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправьте запрос. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/hi3d/multicolor/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"format\": \"6\", \"mesh_url\": \"https://example.invalid/hi3d/textured.glb\", \"number_color\": 4}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, ожидая указанное в каждом ответе количество секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/hi3d/multicolor/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получите результат. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/hi3d/multicolor/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

format

string

Формат вывода. 1: obj (по умолчанию), 2: glb, 4: fbx, 6: 3mf.Возможные значения: `1`, `2`, `4`, `6`

mesh_url

string

обязательно

Публичный http(s) URL текстурированного GLB.

min_region_faces

integer

Наименьшая область цвета, в гранях.

number_color

integer

Количество цветов, от 1 до 8, или 0 для максимума.Диапазон: от `0` до `8`

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/hi3d/multicolor/openapi.json`; это тот же документ, по которому Router проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

code

integer

Код результата Hi3D. 200 означает успех.

data

object

data.cover_url

string

URL изображения предварительного просмотра. Действителен в течение одного часа.

data.credits_consumed

number

Кредиты Hi3D, использованные задачей.Формат: `double`

data.id

string

Идентификатор результата.

data.state

string

created, queueing, processing, success или failed.

data.task_id

string

data.url

string

URL файла результата. Действителен в течение одного часа.

msg

string

## Примеры

### Входы
    
    
    {
      "format": "6",
      "mesh_url": "https://example.invalid/hi3d/textured.glb",
      "number_color": 4
    }
    

### Выходы
    
    
    {
      "code": 200,
      "data": {
        "cover_url": "https://example.invalid/hi3d/cover.png",
        "id": "1001",
        "state": "success",
        "task_id": "8f2c1d0e-4b6a-4c55-9a77-1f0e2d3c4b5a",
        "url": "https://example.invalid/hi3d/output.glb"
      },
      "msg": "success"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/hi3d/multicolor/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/hi3d/multicolor/code)

[Hi3dv3.0](https://docs.comfy.org/ru/development/comfy-router/models/hi3d/hi3dv3-0/code)[Relief](https://docs.comfy.org/ru/development/comfy-router/models/hi3d/relief/code)
