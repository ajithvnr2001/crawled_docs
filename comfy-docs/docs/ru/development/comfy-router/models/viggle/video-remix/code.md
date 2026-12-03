---
url: https://docs.comfy.org/ru/development/comfy-router/models/viggle/video-remix/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Video Remix \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:02.666171+00:00
---

# Использовать Video Remix с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/viggle/video-remix/code/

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

# Использовать Video Remix с Comfy Router

Копировать страницуКопировать страницу

Вызов viggle/video-remix через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `viggle/video-remix`, предоставляемого Comfy Router от Viggle. **Вход:** изображение, видео · **Выход:** Видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `viggle/video-remix` **Эндпоинт:** `POST https://api.comfy.org/v2/models/viggle/video-remix`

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
            "viggle/video-remix",
            {
                "background_mode": "original",
                "image_url": "https://example.invalid/viggle/character.png",
                "motion_video_url": "https://example.invalid/viggle/dance.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("viggle/video-remix", {
      background_mode: "original",
      image_url: "https://example.invalid/viggle/character.png",
      motion_video_url: "https://example.invalid/viggle/dance.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/viggle/video-remix \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"background_mode\": \"original\", \"image_url\": \"https://example.invalid/viggle/character.png\", \"motion_video_url\": \"https://example.invalid/viggle/dance.mp4\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/viggle/video-remix/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. В разделе [Queued delivery](https://docs.comfy.org/ru/development/comfy-router/queue) описаны статус, отмена и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторных попытках.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "viggle/video-remix",
                {
                    "background_mode": "original",
                    "image_url": "https://example.invalid/viggle/character.png",
                    "motion_video_url": "https://example.invalid/viggle/dance.mp4",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызовет здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторных попытках.
    const handle = await comfy.models.submit("viggle/video-remix", {
      background_mode: "original",
      image_url: "https://example.invalid/viggle/character.png",
      motion_video_url: "https://example.invalid/viggle/dance.mp4",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, будет отклонён здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/viggle/video-remix/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"background_mode\": \"original\", \"image_url\": \"https://example.invalid/viggle/character.png\", \"motion_video_url\": \"https://example.invalid/viggle/dance.mp4\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/viggle/video-remix/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/viggle/video-remix/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

background_mode

string

original (по умолчанию), solid или transparent. `transparent` добавляет видео альфа-маски, `alpha_url`.

bg_color

string

Сплошной цвет фона в формате `R,G,B`. Только при `background_mode=solid`.

image_url

string

обязательно

Публичный http(s) URL изображения персонажа.

model

string

Необязательная модель рендеринга: V3 или V4.

motion_video_url

string

обязательно

Публичный http(s) URL управляющего видео, до 100 MiB.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/viggle/video-remix/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

alpha_url

string

Видео альфа-маски прозрачного рендера, когда оно готово.

completed_at

string

created_at

string

credits_used

number

Кредиты Viggle, которые списываются за задачу; устанавливается, когда задача готова.Формат: `double`

duration_seconds

number

Длительность в секундах, на которой основано списание; устанавливается, когда задача готова.Формат: `double`

error

object

Объект ошибки Viggle, устанавливается, когда задача не выполнена.

error.code

string

error.message

string

error.request_id

string

error.retryable

boolean

id

string

Идентификатор рендера (префикс `render_`). Опрашивайте его на маршруте videos.

progress

integer

Прогресс от 0 до 100, если он известен.

stage

string

Обобщённая стадия прогресса, пока идёт рендеринг.

status

string

Статус: queued, processing, ready, failed или cancelled.

video_url

string

Готовое видео, когда рендеринг завершён. URL действует один час.

## Примеры

### Входы
    
    
    {
      "background_mode": "original",
      "image_url": "https://example.invalid/viggle/character.png",
      "motion_video_url": "https://example.invalid/viggle/dance.mp4"
    }
    

### Выходы
    
    
    {
      "alpha_url": null,
      "credits_used": 5.04,
      "duration_seconds": 5.04,
      "error": null,
      "id": "render_job_38d67fcfb717e8d4",
      "progress": 100,
      "status": "ready",
      "video_url": "https://example.invalid/viggle/output.mp4"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/viggle/video-remix/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/viggle/video-remix/code)

[Text To Motion](https://docs.comfy.org/ru/development/comfy-router/models/viggle/text-to-motion/code)[HappyHorse 1.0 I2V](https://docs.comfy.org/ru/development/comfy-router/models/wan/happyhorse-1-0-i2v/code)
