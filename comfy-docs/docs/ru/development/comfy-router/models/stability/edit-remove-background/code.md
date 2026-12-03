---
url: https://docs.comfy.org/ru/development/comfy-router/models/stability/edit-remove-background/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Edit Remove Background \u0432\u043c\u0435\u0441\u0442\u0435 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:56.140852+00:00
---

# Использовать Edit Remove Background вместе с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/stability/edit-remove-background/code/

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

# Использовать Edit Remove Background вместе с Comfy Router

Копировать страницуКопировать страницу

Вызов stability/edit-remove-background через Comfy Router: эндпоинт, структура запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `stability/edit-remove-background`, предоставляемый Comfy Router от Stability. **Вход:** Изображение · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `stability/edit-remove-background` **Эндпоинт:** `POST https://api.comfy.org/v2/models/stability/edit-remove-background`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "stability/edit-remove-background",
            {
                "image": "https://storage.googleapis.com/example-bucket/source.png",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("stability/edit-remove-background", {
      image: "https://storage.googleapis.com/example-bucket/source.png",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/stability/edit-remove-background \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://storage.googleapis.com/example-bucket/source.png\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/stability/edit-remove-background/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. Раздел [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "stability/edit-remove-background",
                {
                    "image": "https://storage.googleapis.com/example-bucket/source.png",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("stability/edit-remove-background", {
      image: "https://storage.googleapis.com/example-bucket/source.png",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/stability/edit-remove-background/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://storage.googleapis.com/example-bucket/source.png\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/stability/edit-remove-background/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/stability/edit-remove-background/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

image

string (uri)

обязательно

Подписанный Comfy URL исходного изображения.Формат: `uri`

output_format

string

Если не указан, используется `png`. `jpeg` и `webp` отдаются только пока в развёртывании включён переключатель форматов вывода stability; в противном случае они отклоняются с кодом 400 до запуска какой-либо задачи. Формат никогда не влияет на цену.Возможные значения: `png`, `jpeg`, `webp`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/stability/edit-remove-background/openapi.json`, того же документа, по которому он проверяет вызов перед тем, как запрос дойдёт до провайдера.

### Выходы

finish_reason

string

обязательно

Всегда SUCCESS при коде 200.

image

string (uri)

обязательно

Подписанный Comfy URL (первого) PNG-изображения, действительный до 24 часов.Формат: `uri`

images

string (uri)[]

Только для SDXL, когда было возвращено больше одного изображения. Все подписанные Comfy URL изображений в порядке вывода, каждый действителен до 24 часов.

seed

integer

обязательно

Сид, с которым было сгенерировано изображение.

## Примеры

### Входы
    
    
    {
      "image": "https://storage.googleapis.com/example-bucket/source.png"
    }
    

### Выходы
    
    
    {
      "finish_reason": "SUCCESS",
      "image": "https://example.invalid/stability/image.png",
      "seed": 12345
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/stability/edit-remove-background/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/stability/edit-remove-background/code)

[Edit Outpaint](https://docs.comfy.org/ru/development/comfy-router/models/stability/edit-outpaint/code)[Edit Replace Background And Relight](https://docs.comfy.org/ru/development/comfy-router/models/stability/edit-replace-background-and-relight/code)
