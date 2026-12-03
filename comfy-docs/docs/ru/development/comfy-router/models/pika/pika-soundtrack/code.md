---
url: https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-soundtrack/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Pika Soundtrack \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:52.228714+00:00
---

# Использовать Pika Soundtrack с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-soundtrack/code/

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



Pika

# Использовать Pika Soundtrack с Comfy Router

Копировать страницуКопировать страницу

Вызов pika/pika-soundtrack через Comfy Router: эндпоинт, структура запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `pika/pika-soundtrack`, предоставляемого Comfy Router от Pika. **Вход:** Видео, Текст · **Выход:** Видео + Аудио

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов по чистому HTTP. **ID модели:** `pika/pika-soundtrack` **Эндпоинт:** `POST https://api.comfy.org/v2/models/pika/pika-soundtrack`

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
            "pika/pika-soundtrack",
            {
                "seed": -1,
                "video": "https://cdn.pika.art/v2/media/uploads/a7112d4d-62ed-4a11-8dee-74e89c2ec037/ae79aabfd458427495cf462f49e1cecc.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("pika/pika-soundtrack", {
      seed: -1,
      video: "https://cdn.pika.art/v2/media/uploads/a7112d4d-62ed-4a11-8dee-74e89c2ec037/ae79aabfd458427495cf462f49e1cecc.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pika/pika-soundtrack \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"seed\": -1, \"video\": \"https://cdn.pika.art/v2/media/uploads/a7112d4d-62ed-4a11-8dee-74e89c2ec037/ae79aabfd458427495cf462f49e1cecc.mp4\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/pika/pika-soundtrack/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "pika/pika-soundtrack",
                {
                    "seed": -1,
                    "video": "https://cdn.pika.art/v2/media/uploads/a7112d4d-62ed-4a11-8dee-74e89c2ec037/ae79aabfd458427495cf462f49e1cecc.mp4",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызовет здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("pika/pika-soundtrack", {
      seed: -1,
      video: "https://cdn.pika.art/v2/media/uploads/a7112d4d-62ed-4a11-8dee-74e89c2ec037/ae79aabfd458427495cf462f49e1cecc.mp4",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, будет отклонён здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/pika/pika-soundtrack/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"seed\": -1, \"video\": \"https://cdn.pika.art/v2/media/uploads/a7112d4d-62ed-4a11-8dee-74e89c2ec037/ae79aabfd458427495cf462f49e1cecc.mp4\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pika/pika-soundtrack/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение результата. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/pika/pika-soundtrack/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

instruction

string

Каким должно быть аудио и как оно следует за действием. Опустите, чтобы звук создавался только по видео.

seed

integer

по умолчанию:"-1"

Seed от -1 до 2147483647. Значение -1 выбирает случайный seed.Диапазон: от `-1` до `2147483647`

video

string

обязательно

URL исходного видео, H.264 или HEVC, не более 1200 секунд и 2 ГБ.

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/pika/pika-soundtrack/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

error

object

Устанавливается при задаче в состоянии `failed`.

error.code

string

Машиночитаемый код ошибки, например invalid_input, content_moderation или provider_error.

error.message

string

Диагностический текст.

id

string

ID задачи, используемый для опроса статуса.

model_id

string

Запись каталога Pika, с которой выполнялась задача.

output

object

Медиафайлы завершённой задачи, заполняется, когда `status` имеет значение `completed`.

output.audio

object

Один сгенерированный медиафайл.

output.audio.content_type

string

MIME-тип файла.

output.audio.url

string

URL для скачивания сгенерированного файла.

output.media_type

string

В каком поле находится файл: video или audio.

output.video

object

Один сгенерированный медиафайл.

output.video.content_type

string

MIME-тип файла.

output.video.url

string

URL для скачивания сгенерированного файла.

status

string

Статус задачи: queued, running, completed или failed.

usage

object

Единицы, которые Pika указала для задачи.

## Примеры

### Входы
    
    
    {
      "seed": -1,
      "video": "https://cdn.pika.art/v2/media/uploads/a7112d4d-62ed-4a11-8dee-74e89c2ec037/ae79aabfd458427495cf462f49e1cecc.mp4"
    }
    

### Выходы
    
    
    {
      "id": "media_8f3a2c91-5b7d-4e0a-9c26-31d4f2a8e6b0",
      "output": {
        "media_type": "video",
        "video": {
          "content_type": "video/mp4",
          "url": "https://example.invalid/pika/video.mp4"
        }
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/pika/pika-soundtrack/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/pika/pika-soundtrack/code)

[Музыка Pika](https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-music/code)[V3.5](https://docs.comfy.org/ru/development/comfy-router/models/pixverse/v3-5/code)
