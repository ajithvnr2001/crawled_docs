---
url: https://docs.comfy.org/ru/development/comfy-router/models/fal/crystal-upscaler/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Crystal Upscaler \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:38.145529+00:00
---

# Использовать Crystal Upscaler с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/fal/crystal-upscaler/code/

## На этой странице

Наверх

  * Быстрый старт
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Вход
    * Выход
  * Перед публикацией



fal

# Использовать Crystal Upscaler с Comfy Router

Копировать страницуКопировать страницу

Вызов fal/crystal-upscaler через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `fal/crystal-upscaler`, предоставляемый Comfy Router от fal. **Вход:** Изображение · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL представляет собой тот же вызов напрямую по HTTP. **ID модели:** `fal/crystal-upscaler` **Эндпоинт:** `POST https://api.comfy.org/v2/models/fal/crystal-upscaler`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "fal/crystal-upscaler",
            {
                "image_url": "https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png",
                "scale_factor": 2,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("fal/crystal-upscaler", {
      image_url: "https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png",
      scale_factor: 2,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/fal/crystal-upscaler \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png\", \"scale_factor\": 2}"
    

То же самое тело запроса, отправленное на `POST https://api.comfy.org/v2/models/fal/crystal-upscaler/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или из другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "fal/crystal-upscaler",
                {
                    "image_url": "https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png",
                    "scale_factor": 2,
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("fal/crystal-upscaler", {
      image_url: "https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png",
      scale_factor: 2,
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/fal/crystal-upscaler/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png\", \"scale_factor\": 2}"
    
    # 2. Опрос, пока статус не станет COMPLETED, с ожиданием Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/fal/crystal-upscaler/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/fal/crystal-upscaler/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

creativity

number

по умолчанию:"0"

Сколько новых деталей модель может придумать. При `0` результат остаётся максимально близким к входному изображению.Диапазон: от `0` до `10`

image_url

string

обязательно

URL входного изображения (JPEG, PNG, WebP, GIF или AVIF, не более 100 МБ).

output_format

string

по умолчанию:"\"jpg\""

Формат выходного изображения: png или jpg.

scale_factor

number

по умолчанию:"2"

Множитель, применяемый к каждой стороне входного изображения. fal берёт плату за каждый выходной мегапиксель, поэтому цена растёт пропорционально квадрату этого значения.Диапазон: от `1` до `200`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/fal/crystal-upscaler/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

images

object[]

обязательно

Увеличенные изображения.

images[].content_type

string

MIME-тип файла изображения.

images[].file_name

string

Имя файла изображения.

images[].file_size

integer

Размер файла изображения в байтах.

images[].height

integer

Высота изображения в пикселях. fal передаёт null.

images[].url

string

обязательно

URL увеличенного изображения.

images[].width

integer

Ширина изображения в пикселях. fal передаёт null.

## Примеры

### Вход
    
    
    {
      "image_url": "https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png",
      "scale_factor": 2
    }
    

### Выход
    
    
    {
      "images": [
        {
          "content_type": "image/png",
          "file_name": "upscaled.png",
          "file_size": 1412332,
          "height": null,
          "url": "https://example.invalid/fal/crystal-upscaler/upscaled.png",
          "width": null
        }
      ]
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/fal/crystal-upscaler/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/fal/crystal-upscaler/code)

[Eleven V4](https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-v4/code)[Crystal Video Upscaler](https://docs.comfy.org/ru/development/comfy-router/models/fal/crystal-video-upscaler/code)
