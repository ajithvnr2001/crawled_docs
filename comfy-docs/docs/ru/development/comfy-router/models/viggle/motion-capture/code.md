---
url: https://docs.comfy.org/ru/development/comfy-router/models/viggle/motion-capture/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Motion Capture \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:02.057778+00:00
---

# Использовать Motion Capture с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/viggle/motion-capture/code/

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

# Использовать Motion Capture с Comfy Router

Копировать страницуКопировать страницу

Вызов viggle/motion-capture через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `viggle/motion-capture`, предоставляемый Comfy Router от Viggle. **Вход:** Видео · **Выход:** 3D

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов напрямую по HTTP. **ID модели:** `viggle/motion-capture` **Эндпоинт:** `POST https://api.comfy.org/v2/models/viggle/motion-capture`

  * Дождаться результата

  * Поставить в очередь и забрать результат позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "viggle/motion-capture",
            {
                "motion_video_url": "https://example.invalid/viggle/dance.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("viggle/motion-capture", {
      motion_video_url: "https://example.invalid/viggle/dance.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/viggle/motion-capture \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"motion_video_url\": \"https://example.invalid/viggle/dance.mp4\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/viggle/motion-capture/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "viggle/motion-capture",
                {
                    "motion_video_url": "https://example.invalid/viggle/dance.mp4",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, возбуждает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("viggle/motion-capture", {
      motion_video_url: "https://example.invalid/viggle/dance.mp4",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/viggle/motion-capture/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"motion_video_url\": \"https://example.invalid/viggle/dance.mp4\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/viggle/motion-capture/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/viggle/motion-capture/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

apply_std_joints

boolean

Применяет нормализацию стандартных суставов.

enable_smoothing

boolean

Сглаживает извлечённое движение суставов.

motion_video_url

string

обязательно

Публичный URL видео с движущимся человеком по протоколу http(s), размером до 100 MiB.

smooth_velocity_threshold

number

Порог скорости сглаживания. Только при `enable_smoothing`.

target_fps

number

Частота кадров 3D-анимации.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/viggle/motion-capture/openapi.json`, того же документа, по которому проверяется вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

credits_used

number

Кредиты Viggle, списываемые за задачу; устанавливаются, когда задача готова.Формат: `double`

duration_seconds

number

Формат: `double`

error

object

Объект ошибки Viggle, устанавливается, если задача не выполнена.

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

URL-адреса для скачивания одного формата файлов, по одному на каждый риг.

fbx.metahuman_body_url

string

fbx.metahuman_url

string

fbx.mixamo_url

string

glb

object

URL-адреса для скачивания одного формата файлов, по одному на каждый риг.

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
      "motion_video_url": "https://example.invalid/viggle/dance.mp4"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/viggle/motion-capture/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/viggle/motion-capture/code)

[Jst 2 Scene](https://docs.comfy.org/ru/development/comfy-router/models/viggle/jst-2-scene/code)[Text To Motion](https://docs.comfy.org/ru/development/comfy-router/models/viggle/text-to-motion/code)
