---
url: https://docs.comfy.org/ru/development/comfy-router/models/freepik/ai-image-upscaler-precision-v2/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c AI Image Upscaler Precision V2 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:39.197509+00:00
---

# Использовать AI Image Upscaler Precision V2 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/freepik/ai-image-upscaler-precision-v2/code/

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



Freepik

# Использовать AI Image Upscaler Precision V2 с Comfy Router

Копировать страницуКопировать страницу

Вызов freepik/ai-image-upscaler-precision-v2 через Comfy Router: эндпоинт, структура запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `freepik/ai-image-upscaler-precision-v2`, предоставляемого Comfy Router от Freepik. **Вход:** изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. В сниппетах Python и TypeScript используются SDK Comfy (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL представляет собой тот же вызов по обычному HTTP. **ID модели:** `freepik/ai-image-upscaler-precision-v2` **Эндпоинт:** `POST https://api.comfy.org/v2/models/freepik/ai-image-upscaler-precision-v2`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "freepik/ai-image-upscaler-precision-v2",
            {
                "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
                "scale_factor": 8,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("freepik/ai-image-upscaler-precision-v2", {
      image: "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      scale_factor: 8,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/freepik/ai-image-upscaler-precision-v2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\", \"scale_factor\": 8}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/freepik/ai-image-upscaler-precision-v2/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "freepik/ai-image-upscaler-precision-v2",
                {
                    "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
                    "scale_factor": 8,
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся с ошибкой или отменённый, вызовет здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("freepik/ai-image-upscaler-precision-v2", {
      image: "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      scale_factor: 8,
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся с ошибкой или отменённый, вызовет здесь отклонение промиса.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/freepik/ai-image-upscaler-precision-v2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\", \"scale_factor\": 8}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/freepik/ai-image-upscaler-precision-v2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/freepik/ai-image-upscaler-precision-v2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

flavor

string

Режим обработки изображения:

  * sublime: оптимизирован для художественных и иллюстрированных изображений
  * photo: оптимизирован для фотографических изображений
  * photo_denoiser: предназначен для фотографий со снижением шума Возможные значения: `sublime`, `photo`, `photo_denoiser`



image

string

обязательно

Исходное изображение для увеличения разрешения. Принимает одно из двух:

  * публично доступный HTTPS-URL, указывающий на изображение
  * строку с изображением в кодировке base64



scale_factor

integer

Коэффициент масштабирования изображения. Определяет, насколько больше будет выход по сравнению со входом.Диапазон: от `2` до `16`

sharpen

integer

по умолчанию:"7"

Управление интенсивностью резкости изображения. Большие значения повышают чёткость границ и ясность.Диапазон: от `0` до `100`

smart_grain

integer

по умолчанию:"7"

Интеллектуальное усиление зерна и текстуры. Большие значения добавляют более мелкую текстуру.Диапазон: от `0` до `100`

ultra_detail

integer

по умолчанию:"30"

Уровень усиления сверхдетализации. Большие значения создают более сложные детали.Диапазон: от `0` до `100`

webhook_url

string (uri)

Необязательный URL обратного вызова, на который будут приходить асинхронные уведомления о завершении задачи увеличения разрешения.Формат: `uri`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/freepik/ai-image-upscaler-precision-v2/openapi.json`, то есть из того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

data

object

обязательно

data.generated

string (uri)[]

обязательно

URL изображений завершённой генерации. Присутствует и не пуст в документе, который возвращает Router; этот список и есть результат. Ссылки принадлежат Freepik и имеют срок действия.

data.status

string

обязательно

Возможные значения: `COMPLETED`

data.task_id

string (uuid)

Формат: `uuid`

## Примеры

### Входы
    
    
    {
      "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      "scale_factor": 8
    }
    

### Выходы
    
    
    {
      "data": {
        "generated": [
          "https://example.invalid/freepik/ai-image-upscaler-precision-v2/upscaled.png"
        ],
        "status": "COMPLETED",
        "task_id": "046b6c7f-0b8a-43b9-b35d-6489e6daee91"
      }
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/freepik/ai-image-upscaler-precision-v2/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/freepik/ai-image-upscaler-precision-v2/code)

[AI Image Style Transfer](https://docs.comfy.org/ru/development/comfy-router/models/freepik/ai-image-style-transfer/code)[AI Skin Enhancer Creative](https://docs.comfy.org/ru/development/comfy-router/models/freepik/ai-skin-enhancer-creative/code)
