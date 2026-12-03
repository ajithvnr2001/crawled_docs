---
url: https://docs.comfy.org/ru/development/comfy-router/models/stability/stable-fast-3d/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Stable Fast 3D \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:57.930721+00:00
---

# Использовать Stable Fast 3D с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/stability/stable-fast-3d/code/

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



Stability

# Использовать Stable Fast 3D с Comfy Router

Копировать страницуКопировать страницу

Вызов stability/stable-fast-3d через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `stability/stable-fast-3d`, предоставляемого Comfy Router от Stability. **Вход:** изображение · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Во фрагментах на Python и TypeScript используются Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL представляет собой тот же вызов по обычному HTTP. **ID модели:** `stability/stable-fast-3d` **Эндпоинт:** `POST https://api.comfy.org/v2/models/stability/stable-fast-3d`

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
            "stability/stable-fast-3d",
            {
                "foreground_ratio": 0.85,
                "image": "https://storage.googleapis.com/example-bucket/source.png",
                "remesh": "none",
                "texture_resolution": 1024,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("stability/stable-fast-3d", {
      foreground_ratio: 0.85,
      image: "https://storage.googleapis.com/example-bucket/source.png",
      remesh: "none",
      texture_resolution: 1024,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/stability/stable-fast-3d \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"foreground_ratio\": 0.85, \"image\": \"https://storage.googleapis.com/example-bucket/source.png\", \"remesh\": \"none\", \"texture_resolution\": 1024}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/stability/stable-fast-3d/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. В разделе [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описаны статус, отмена и получение результата.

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
                "stability/stable-fast-3d",
                {
                    "foreground_ratio": 0.85,
                    "image": "https://storage.googleapis.com/example-bucket/source.png",
                    "remesh": "none",
                    "texture_resolution": 1024,
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивает статус до завершения запроса, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос с ошибкой или отменённый запрос вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("stability/stable-fast-3d", {
      foreground_ratio: 0.85,
      image: "https://storage.googleapis.com/example-bucket/source.png",
      remesh: "none",
      texture_resolution: 1024,
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивает статус до завершения запроса, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос с ошибкой или отменённый запрос отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/stability/stable-fast-3d/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"foreground_ratio\": 0.85, \"image\": \"https://storage.googleapis.com/example-bucket/source.png\", \"remesh\": \"none\", \"texture_resolution\": 1024}"
    
    # 2. Опрос до статуса COMPLETED с ожиданием Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/stability/stable-fast-3d/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/stability/stable-fast-3d/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

foreground_ratio

number

Какую часть кадра занимает объект. По умолчанию 0.85.Диапазон: от `0.1` до `1`

image

string (uri)

обязательно

Подписанный Comfy URL ресурса исходного изображения.Формат: `uri`

remesh

string

Режим ремеша. По умолчанию `none`.Возможные значения: `none`, `triangle`, `quad`

texture_resolution

integer

Размер текстуры. По умолчанию 1024.Возможные значения: `512`, `1024`, `2048`

vertex_count

integer

Целевое количество вершин. Значение -1 оставляет собственное количество графа. По умолчанию -1.Диапазон: от `-1` до `20000`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/stability/stable-fast-3d/openapi.json`, того же документа, по которому он проверяет вызов перед тем, как запрос reaches провайдера.

### Выходы

finish_reason

string

обязательно

Всегда SUCCESS при ответе 200.

model

string (uri)

обязательно

Подписанный Comfy URL файла GLB, действительный до 24 часов.Формат: `uri`

## Примеры

### Входы
    
    
    {
      "foreground_ratio": 0.85,
      "image": "https://storage.googleapis.com/example-bucket/source.png",
      "remesh": "none",
      "texture_resolution": 1024
    }
    

### Выходы
    
    
    {
      "finish_reason": "SUCCESS",
      "model": "https://example.invalid/stability/model.glb"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/stability/stable-fast-3d/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/stability/stable-fast-3d/code)

[Sdxl 1.0 Text To Image](https://docs.comfy.org/ru/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code)[Stable Point Aware 3D](https://docs.comfy.org/ru/development/comfy-router/models/stability/stable-point-aware-3d/code)
