---
url: https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/video-edit-v1/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Video Edit V1 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:32.263830+00:00
---

# Использовать Video Edit V1 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/video-edit-v1/code/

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



Black Forest Labs

# Использовать Video Edit V1 с Comfy Router

Копировать страницуКопировать страницу

Вызов bfl/video-edit-v1 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `bfl/video-edit-v1`, предоставляемый Comfy Router от Black Forest Labs. **Вход:** Видео, Текст · **Выход:** Видео

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по raw HTTP. **ID модели:** `bfl/video-edit-v1` **Эндпоинт:** `POST https://api.comfy.org/v2/models/bfl/video-edit-v1`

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
            "bfl/video-edit-v1",
            {
                "prompt": "Remove the orange bucket.",
                "video": "https://example.com/clip.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("bfl/video-edit-v1", {
      prompt: "Remove the orange bucket.",
      video: "https://example.com/clip.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/video-edit-v1 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Remove the orange bucket.\", \"video\": \"https://example.com/clip.mp4\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/bfl/video-edit-v1/requests`. Router отвечает `201` с `request_id` сразу после того, как запуск принят, а результат забирается, когда он готов, из этого или другого процесса. В разделе [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описаны статус, отмена и получение результата.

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
                "bfl/video-edit-v1",
                {
                    "prompt": "Remove the orange bucket.",
                    "video": "https://example.com/clip.mp4",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивает статус, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, возбуждает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("bfl/video-edit-v1", {
      prompt: "Remove the orange bucket.",
      video: "https://example.com/clip.mp4",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивает статус, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/bfl/video-edit-v1/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Remove the orange bucket.\", \"video\": \"https://example.com/clip.mp4\"}"
    
    # 2. Опрос, пока статус не станет COMPLETED, с ожиданием Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/video-edit-v1/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/bfl/video-edit-v1/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

prompt

string

обязательно

Инструкция к редактированию. Указывает объекты, обстановку, стиль, текст на экране или диалог, которые нужно изменить; всё, что не указано, сохраняется.

safety_tolerance

integer

по умолчанию:"2"

Уровень допуска для модерации входа и выхода, `0` соответствует самой строгой модерации.Диапазон: от `0` до `4`

video

string

обязательно

Видео для редактирования: HTTP(S) URL или MP4 в кодировке base64. Не более 15 секунд исходного материала и 50 MiB, каждая сторона не менее 160 пикселей; источники выше 720p уменьшаются до 720p.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/bfl/video-edit-v1/openapi.json`, того же документа, по которому он валидирует вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

cost

number

Стоимость в кредитах, сообщённая провайдером; заполняется, когда задача переходит в состояние Готов.Формат: `float`

id

string

обязательно

Идентификатор задачи BFL.

progress

number

Необязательный прогресс генерации, сообщаемый BFL.Диапазон: от `0` до `1`Формат: `float`

result

object

обязательно

Завершённая генерация. Здесь не может быть null: запись `required` этого компонента обещает, что ответ `200` содержит результат, а nullable `result` свёл бы её к проверке одного лишь наличия ключа.

result.cost

number

Стоимость генерации, сообщённая провайдером. Это число BFL, а не списание Comfy.Формат: `double`

result.duration

number

Длительность генерации в секундах, сообщённая провайдером.Формат: `double`

result.end_time

number

Время завершения генерации, сообщённое провайдером, в секундах с начала эпохи Unix. `double` по той же причине, что и `start_time`.Формат: `double`

result.prompt

string

Промпт, с которым генерация фактически выполнялась, после любого апсэмплинга промпта.

result.sample

string (uri)

Подписанный URL сгенерированного ресурса. Router переносит ресурс в хранилище Comfy и переписывает это поле, поэтому обычно здесь URL на хосте Comfy, действительный до 24 часов: подписан на 24 часа при создании и переиспользуется из 23-часового кэша, так что более поздний опрос может вернуть ссылку, которой остался всего час; лист, для которого перенос выполнить не удалось, вместо этого сохраняет собственный короткоживущий URL доставки BFL: примерно два часа для видео и примерно десять минут для изображений. В любом случае ссылка истекает, поэтому скачайте ресурс, а не сохраняйте URL.Формат: `uri`

result.seed

integer

Сид, использованный генерацией, переданный или выбранный провайдером. Объявлен как `int64`, потому что BFL возвращает сиды больше 2^31 (например, 2784347701), которые неформатированный `integer` во многих генераторах SDK создаёт как 32-битное поле.Формат: `int64`

result.start_time

number

Время начала генерации, сообщённое провайдером, в секундах с начала эпохи Unix. `double`, а не `float`: шаг float32 около современного значения эпохи составляет ~128 секунд, что схлопывает весь интервал генерации в одно декодированное значение.Формат: `double`

status

string

обязательно

Статус задачи: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error или Task not found.

## Примеры

### Входы
    
    
    {
      "prompt": "Remove the orange bucket.",
      "video": "https://example.com/clip.mp4"
    }
    

### Выходы
    
    
    {
      "cost": null,
      "id": "b2e0c1a4-0f2f-4a55-9f2e-2f9a1c0d4e77",
      "progress": null,
      "result": {
        "cost": null,
        "duration": 3.4,
        "end_time": 1767225603.4,
        "prompt": "A watercolor painting of a lighthouse at dawn, soft light on the water",
        "sample": "https://example.invalid/bfl/flux-pro-1.1/sample.png",
        "seed": 2784347701,
        "start_time": 1767225600
      },
      "status": "Ready"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/black-forest-labs/video-edit-v1/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/black-forest-labs/video-edit-v1/code)

[FLUX Video Upscale](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-video-upscale/code)[VTO V1](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/vto-v1/code)
