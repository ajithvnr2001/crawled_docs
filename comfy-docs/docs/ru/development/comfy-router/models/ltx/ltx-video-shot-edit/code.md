---
url: https://docs.comfy.org/ru/development/comfy-router/models/ltx/ltx-video-shot-edit/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c LTX Video Shot Edit \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:36.570306+00:00
---

# Использовать LTX Video Shot Edit с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/ltx/ltx-video-shot-edit/code/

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



LTX

# Использовать LTX Video Shot Edit с Comfy Router

Копировать страницуКопировать страницу

Вызов ltx/ltx-video-shot-edit через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `ltx/ltx-video-shot-edit`, предоставляемого Comfy Router от LTX. **Вход:** текст, изображение, видео · **Выход:** видео + аудио

Эта модель доступна только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests` и опрашивайте результат, как показано в примерах ниже. Синхронный маршрут (`POST /v2/models/ltx/ltx-video-shot-edit`) возвращает `403` / `not_enabled`. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает работу со статусом, отменой и получением результата.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов напрямую по HTTP. **ID модели:** `ltx/ltx-video-shot-edit` **Эндпоинт:** `POST https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests` Router отвечает `201` с `request_id` сразу после того, как запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "ltx/ltx-video-shot-edit",
                {
                    "keyframes": [
                        {
                            "image_uri": "https://example.com/edited-first-frame.png",
                            "time": 0,
                        },
                    ],
                    "prompt": "Change the jacket from blue to red.",
                    "video_uri": "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать до завершения запроса, выдерживая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("ltx/ltx-video-shot-edit", {
      keyframes: [
        {
          image_uri: "https://example.com/edited-first-frame.png",
          time: 0,
        },
      ],
      prompt: "Change the jacket from blue to red.",
      video_uri: "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать до завершения запроса, выдерживая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"keyframes\": [{\"image_uri\":\"https://example.com/edited-first-frame.png\",\"time\":0}], \"prompt\": \"Change the jacket from blue to red.\", \"video_uri\": \"https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4\"}"
    
    # 2. Опрашивать до статуса COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

edit_strength

number

по умолчанию:"1"

Насколько сильно применяется правка.Формат: `double`

keyframes

object[]

обязательно

Отредактированные кадры, в любом порядке.

keyframes[].image_uri

string

обязательно

Отредактированный кадр в виде общедоступного HTTPS-URL или data URI в base64. PNG, JPEG или WebP, с отображаемым соотношением сторон в пределах 1% от исходного видео.

keyframes[].time

number

обязательно

Момент в исходном видео, в секундах от его начала, который заменяет этот кадр. Значение округляется до ближайшего исходного кадра, и каждый ключевой кадр должен соответствовать разному кадру.Формат: `double`

prompt

string

обязательно

Визуальное изменение, которое показывают отредактированные кадры.

video_uri

string

обязательно

Исходное видео в виде общедоступного HTTPS-URL или data URI в base64, до 200 МБ по URL или 15 МБ в виде data URI. Постоянная частота от 20 до 30 fps, не более 241 кадра, не более 1920 пикселей по длинной стороне и 1080 по короткой.

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/ltx/ltx-video-shot-edit/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

completed_at

string

Метка времени завершения задачи (ISO 8601)

created_at

string

Метка времени создания задачи (ISO 8601)

error

object

Присутствует, когда статус failed

error.message

string

error.type

string

id

string

Уникальный идентификатор задачи

result

object

Присутствует, когда статус completed; URL результатов истекают через 24 часа после завершения

result.video_url

string

URL сгенерированного видео

status

string

Статус задачи (pending, processing, completed, failed)

## Примеры

### Входы
    
    
    {
      "keyframes": [
        {
          "image_uri": "https://example.com/edited-first-frame.png",
          "time": 0
        }
      ],
      "prompt": "Change the jacket from blue to red.",
      "video_uri": "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4"
    }
    

### Выходы
    
    
    {
      "completed_at": "2026-01-01T00:02:30Z",
      "created_at": "2026-01-01T00:00:00Z",
      "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
      "result": {
        "video_url": "https://example.invalid/ltx/shot-edit.mp4"
      },
      "status": "completed"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/ltx/ltx-video-shot-edit/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/ltx/ltx-video-shot-edit/code)

[Композиционирование LTX Video](https://docs.comfy.org/ru/development/comfy-router/models/ltx/ltx-video-compositing/code)[LTX Video To Video Hdr](https://docs.comfy.org/ru/development/comfy-router/models/ltx/ltx-video-to-video-hdr/code)
