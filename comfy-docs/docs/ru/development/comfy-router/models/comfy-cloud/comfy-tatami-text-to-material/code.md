---
url: https://docs.comfy.org/ru/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Comfy Tatami Text To Material \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-22T14:51:55.441581+00:00
---

# Использовать Comfy Tatami Text To Material с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code/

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



Comfy Cloud

# Использовать Comfy Tatami Text To Material с Comfy Router

Копировать страницуКопировать страницу

Вызов comfy-cloud/comfy-tatami-text-to-material через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `comfy-cloud/comfy-tatami-text-to-material`, предоставляемой Comfy Router от Comfy Cloud. **Вход:** Текст · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `comfy-cloud/comfy-tatami-text-to-material` **Эндпоинт:** `POST https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    with Comfy() as client:
        result = client.models.run(
            "comfy-cloud/comfy-tatami-text-to-material",
            {
                "prompt": "Weathered red brick with pale mortar",
                "seed": 42,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("comfy-cloud/comfy-tatami-text-to-material", {
      prompt: "Weathered red brick with pale mortar",
      seed: 42,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Weathered red brick with pale mortar\", \"seed\": 42}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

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
                "comfy-cloud/comfy-tatami-text-to-material",
                {
                    "prompt": "Weathered red brick with pale mortar",
                    "seed": 42,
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
    const handle = await comfy.models.submit("comfy-cloud/comfy-tatami-text-to-material", {
      prompt: "Weathered red brick with pale mortar",
      seed: 42,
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
    curl https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Weathered red brick with pale mortar\", \"seed\": 42}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

prompt

string

обязательно

Опишите материал и детали его поверхности. Укажите хотя бы один непробельный символ.

seed

integer

по умолчанию:"42"

Беззнаковый 64-битный сид для генерации исходной текстуры. Для запросов в очереди используйте значения от 0 до 9007199254740991, чтобы сид сохранился точно.Диапазон: `0`–`…`

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/comfy-cloud/comfy-tatami-text-to-material/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

output_urls

object

обязательно

output_urls.ao

string (uri)

обязательно

Фоновое затенение (ambient occlusion).Формат: `uri`

output_urls.basecolor

string (uri)

обязательно

Базовый цвет без освещения.Формат: `uri`

output_urls.height

string (uri)

обязательно

Высота поверхности в виде 16-битного PNG.Формат: `uri`

output_urls.normal

string (uri)

обязательно

Нормали поверхности.Формат: `uri`

output_urls.roughness

string (uri)

обязательно

Шероховатость поверхности.Формат: `uri`

output_urls.texture

string (uri)

обязательно

Исходная текстура, сгенерированная по промпту.Формат: `uri`

progress

number

Прогресс, сообщаемый рабочим процессом, если он доступен.

status

string

обязательно

Возможные значения: `completed`

task_id

string

обязательно

Идентификатор завершённой задачи.

## Примеры

### Входы
    
    
    {
      "prompt": "Weathered red brick with pale mortar",
      "seed": 42
    }
    

### Выходы
    
    
    {
      "output_urls": {
        "ao": "https://example.invalid/material/ao.png",
        "basecolor": "https://example.invalid/material/basecolor.png",
        "height": "https://example.invalid/material/height.png",
        "normal": "https://example.invalid/material/normal.png",
        "roughness": "https://example.invalid/material/roughness.png",
        "texture": "https://example.invalid/material/texture.png"
      },
      "progress": 100,
      "status": "completed",
      "task_id": "tok_synthetic_1"
    }
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Последнее изменение 22 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code)

[Comfy Tatami Image To Material](https://docs.comfy.org/ru/development/comfy-router/models/comfy-cloud/comfy-tatami-image-to-material/code)[Eleven Multilingual V2](https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code)
