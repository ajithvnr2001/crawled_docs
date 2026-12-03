---
url: https://docs.comfy.org/ru/development/comfy-router/models/viggle/text-to-motion/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Text To Motion \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:02.572852+00:00
---

# Использовать Text To Motion с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/viggle/text-to-motion/code/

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



Viggle

# Использовать Text To Motion с Comfy Router

Копировать страницуКопировать страницу

Вызов viggle/text-to-motion через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `viggle/text-to-motion`, предоставляемого Comfy Router от Viggle. **Вход:** текст · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL это тот же вызов напрямую по HTTP. **ID модели:** `viggle/text-to-motion` **Эндпоинт:** `POST https://api.comfy.org/v2/models/viggle/text-to-motion`

  * Дождаться результата

  * Отправить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "viggle/text-to-motion",
            {
                "duration_seconds": 5,
                "text": "a person waves with the right hand",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("viggle/text-to-motion", {
      duration_seconds: 5,
      text: "a person waves with the right hand",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/viggle/text-to-motion \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_seconds\": 5, \"text\": \"a person waves with the right hand\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/viggle/text-to-motion/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. Раздел [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "viggle/text-to-motion",
                {
                    "duration_seconds": 5,
                    "text": "a person waves with the right hand",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("viggle/text-to-motion", {
      duration_seconds: 5,
      text: "a person waves with the right hand",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/viggle/text-to-motion/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_seconds\": 5, \"text\": \"a person waves with the right hand\"}"
    
    # 2. Опрос до статуса COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/viggle/text-to-motion/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/viggle/text-to-motion/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

duration_seconds

number

Длина анимации в секундах, от 3 до 60. По умолчанию 5.

guidance_scale

number

Насколько строго анимация следует тексту, от 0 до 30. По умолчанию 5.

name

string

Необязательная отображаемая метка.

smooth

boolean

Сглаживает сгенерированную анимацию. По умолчанию true.

text

string

обязательно

Движение для генерации, от 1 до 400 символов.

Сгенерировано на основе схемы, которую Router предоставляет по адресу `GET /v2/models/viggle/text-to-motion/openapi.json`; это тот же документ, по которому проверяется вызов, прежде чем запрос достигнет провайдера.

### Выходы

credits_used

number

Кредиты Viggle, которые списываются за задачу; устанавливаются, когда задача готова.Формат: `double`

duration_seconds

number

Формат: `double`

error

object

Объект ошибки Viggle; устанавливается, когда задача не выполнена.

error.code

string

error.message

string

error.request_id

string

error.retryable

boolean

fbx

object

URL-адреса скачивания для одного формата файла, по одному на каждый риг.

fbx.metahuman_body_url

string

fbx.metahuman_url

string

fbx.mixamo_url

string

glb

object

URL-адреса скачивания для одного формата файла, по одному на каждый риг.

glb.metahuman_body_url

string

glb.metahuman_url

string

glb.mixamo_url

string

id

string

status

string

Статус: queued, processing, ready или failed.

## Примеры

### Входы
    
    
    {
      "duration_seconds": 5,
      "text": "a person waves with the right hand"
    }
    

### Выходы
    
    
    {
      "credits_used": 30,
      "duration_seconds": 5.04,
      "error": null,
      "fbx": {
        "metahuman_body_url": "https://example.invalid/viggle/metahuman_body.fbx",
        "metahuman_url": "https://example.invalid/viggle/metahuman.fbx",
        "mixamo_url": "https://example.invalid/viggle/mixamo.fbx"
      },
      "glb": {
        "metahuman_body_url": "https://example.invalid/viggle/metahuman_body.glb",
        "metahuman_url": "https://example.invalid/viggle/metahuman.glb",
        "mixamo_url": "https://example.invalid/viggle/mixamo.glb"
      },
      "id": "mot_extract_6d46ca9311eead39",
      "status": "ready"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/viggle/text-to-motion/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/viggle/text-to-motion/code)

[Motion Capture](https://docs.comfy.org/ru/development/comfy-router/models/viggle/motion-capture/code)[Video Remix](https://docs.comfy.org/ru/development/comfy-router/models/viggle/video-remix/code)
