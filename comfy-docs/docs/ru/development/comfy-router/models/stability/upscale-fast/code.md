---
url: https://docs.comfy.org/ru/development/comfy-router/models/stability/upscale-fast/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Upscale Fast \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:58.167889+00:00
---

# Использовать Upscale Fast с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/stability/upscale-fast/code/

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

# Использовать Upscale Fast с Comfy Router

Копировать страницуКопировать страницу

Вызов stability/upscale-fast через Comfy Router: эндпоинт, форма запроса и ответ, возвращаемый Router.

Копировать страницуКопировать страницу

Справочник по API для `stability/upscale-fast`, предоставляемый через Comfy Router от Stability. **Вход:** Изображение · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. В сниппетах Python и TypeScript используются SDK Comfy (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL — тот же вызов по «сырому» HTTP. **Идентификатор модели:** `stability/upscale-fast` **Эндпоинт:** `POST https://api.comfy.org/v2/models/stability/upscale-fast`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    with Comfy() as client:
        result = client.models.run(
            "stability/upscale-fast",
            {
                "image": "https://storage.googleapis.com/example-bucket/source.png",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("stability/upscale-fast", {
      image: "https://storage.googleapis.com/example-bucket/source.png",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/stability/upscale-fast \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://storage.googleapis.com/example-bucket/source.png\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/stability/upscale-fast/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он будет готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторных попытках.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "stability/upscale-fast",
                {
                    "image": "https://storage.googleapis.com/example-bucket/source.png",
                },
            )
            print("request_id:", handle.request_id)  # вместе с идентификатором модели это всё, что нужно другому процессу
    
            # Опрашивает до завершения запроса, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторных попытках.
    const handle = await comfy.models.submit("stability/upscale-fast", {
      image: "https://storage.googleapis.com/example-bucket/source.png",
    });
    console.log("requestId:", handle.requestId); // вместе с идентификатором модели это всё, что нужно другому процессу
    
    // Опрашивает до завершения запроса, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/stability/upscale-fast/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://storage.googleapis.com/example-bucket/source.png\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая указанное в каждом ответе число секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/stability/upscale-fast/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/stability/upscale-fast/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

image

string (uri)

обязательно

Подписанный Comfy URL ресурса исходного изображения.Формат: `uri`

output_format

string

Если параметр опущен, используется `png`. `jpeg` и `webp` отдаются, только пока в развёртывании включён переключатель форматов вывода stability; иначе они отклоняются с кодом 400 до запуска любой задачи. Формат никогда не влияет на цену.Возможные значения: `png`, `jpeg`, `webp`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/stability/upscale-fast/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

finish_reason

string

обязательно

Всегда SUCCESS при ответе 200.

image

string (uri)

обязательно

Подписанный Comfy URL (первого) PNG-изображения, действительный до 24 часов.Формат: `uri`

images

string (uri)[]

Только для SDXL, когда возвращено больше одного изображения. Все подписанные Comfy URL изображений в порядке вывода, каждый действителен до 24 часов.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/stability/upscale-fast/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/stability/upscale-fast/code)

[Upscale Creative](https://docs.comfy.org/ru/development/comfy-router/models/stability/upscale-creative/code)[Sync 3](https://docs.comfy.org/ru/development/comfy-router/models/synclabs/sync-3/code)
