---
url: https://docs.comfy.org/ru/development/comfy-router/models/ltx/ltx-video-layout-to-render/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c LTX Video Layout To Render \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:37.095089+00:00
---

# Использовать LTX Video Layout To Render с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/ltx/ltx-video-layout-to-render/code/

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



LTX

# Использовать LTX Video Layout To Render с Comfy Router

Копировать страницуКопировать страницу

Вызов ltx/ltx-video-layout-to-render через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `ltx/ltx-video-layout-to-render`, предоставляемой Comfy Router от LTX. **Вход:** Текст, Изображение, Видео · **Выход:** Видео + Аудио

Эта модель работает только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/ltx/ltx-video-layout-to-render/requests` и опрашивайте результат, как показано в примерах ниже. Синхронный маршрут (`POST /v2/models/ltx/ltx-video-layout-to-render`) отвечает `403` / `not_enabled`. Раздел [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает проверку статуса, отмену и получение результата.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по обычному HTTP. **ID модели:** `ltx/ltx-video-layout-to-render` **Эндпоинт:** `POST https://api.comfy.org/v2/models/ltx/ltx-video-layout-to-render/requests` Router отвечает `201` с `request_id`, как только запуск принят, а результат забирают, когда он готов, из этого процесса или другого.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "ltx/ltx-video-layout-to-render",
                {
                    "look_uri": "https://example.com/look.png",
                    "prompt": "A knight walks through a misty forest at dawn.",
                    "video_uri": "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, ожидая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственная полезная нагрузка провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("ltx/ltx-video-layout-to-render", {
      look_uri: "https://example.com/look.png",
      prompt: "A knight walks through a misty forest at dawn.",
      video_uri: "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, ожидая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, который завершился ошибкой или был отменён, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправьте. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/ltx/ltx-video-layout-to-render/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"look_uri\": \"https://example.com/look.png\", \"prompt\": \"A knight walks through a misty forest at dawn.\", \"video_uri\": \"https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, ожидая Retry-After секунд, которые указывает каждый ответ.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ltx/ltx-video-layout-to-render/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получите. 200 с нативным выводом модели, 202 с телом статуса, пока она всё ещё выполняется.
    curl https://api.comfy.org/v2/models/ltx/ltx-video-layout-to-render/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

keyframes

object[]

Стоп-кадры, направляющие рендеринг в заданные моменты времени, в любом порядке.

keyframes[].image_uri

string

обязательно

Стоп-кадр в виде общедоступного HTTPS URL или data URI в base64. PNG, JPEG или WebP, с соотношением сторон в пределах 1% от видео компоновки.

keyframes[].strength

number

по умолчанию:"1"

Степень влияния стоп-кадра на соответствующий кадр.Формат: `double`

keyframes[].time

number

обязательно

Момент времени в видео компоновки, в секундах от его начала, на который влияет этот стоп-кадр. Он округляется до ближайшего исходного кадра, и каждый ключевой кадр должен соответствовать отдельному кадру.Формат: `double`

look_uri

string

обязательно

Референсное изображение внешнего вида в виде общедоступного HTTPS URL или data URI в base64. Оно обрезается по центру и масштабируется до размера видео компоновки.

prompt

string

обязательно

Действие и внешний вид рендеринга.

video_uri

string

обязательно

Видео компоновки в виде общедоступного HTTPS URL или data URI в base64, размером до 200 МБ по URL или до 15 МБ в виде data URI. H.264 или H.265 в MP4, MOV или MKV, постоянная частота от 20 до 60 fps, не более 385 кадров, не более 1920 пикселей по длинной стороне и не менее 512 по короткой.

Создано на основе схемы, которую Router предоставляет по `GET /v2/models/ltx/ltx-video-layout-to-render/openapi.json`, того же документа, с которым он проверяет вызов до того, как запрос поступит провайдеру.

### Выходы

completed_at

string

Временная метка завершения задачи (ISO 8601)

created_at

string

Временная метка создания задачи (ISO 8601)

error

object

Присутствует, когда статус равен failed

error.message

string

error.type

string

id

string

Уникальный идентификатор задачи

result

object

Присутствует, когда статус равен completed; URL выходных данных истекают через 24 часа после завершения

result.video_url

string

URL сгенерированного видео

status

string

Статус задачи (pending, processing, completed, failed)

## Примеры

### Вход
    
    
    {
      "look_uri": "https://example.com/look.png",
      "prompt": "A knight walks through a misty forest at dawn.",
      "video_uri": "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4"
    }
    

### Выход
    
    
    {
      "completed_at": "2026-01-01T00:03:00Z",
      "created_at": "2026-01-01T00:00:00Z",
      "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
      "result": {
        "video_url": "https://example.invalid/ltx/layout-to-render.mp4"
      },
      "status": "completed"
    }
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/ltx/ltx-video-layout-to-render/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/ltx/ltx-video-layout-to-render/code)

[Композиционирование LTX Video](https://docs.comfy.org/ru/development/comfy-router/models/ltx/ltx-video-compositing/code)[LTX Video Shot Edit](https://docs.comfy.org/ru/development/comfy-router/models/ltx/ltx-video-shot-edit/code)
