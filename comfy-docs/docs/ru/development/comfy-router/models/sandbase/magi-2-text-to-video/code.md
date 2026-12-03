---
url: https://docs.comfy.org/ru/development/comfy-router/models/sandbase/magi-2-text-to-video/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Magi 2 Text To Video \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:55.446838+00:00
---

# Использовать Magi 2 Text To Video с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/sandbase/magi-2-text-to-video/code/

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



Sandbase

# Использовать Magi 2 Text To Video с Comfy Router

Копировать страницуКопировать страницу

Вызов sandbase/magi-2-text-to-video через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `sandbase/magi-2-text-to-video`, предоставляемый Comfy Router от Sandbase. **Вход:** текст · **Выход:** видео + аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по «сырому» HTTP. **ID модели:** `sandbase/magi-2-text-to-video` **Эндпоинт:** `POST https://api.comfy.org/v2/models/sandbase/magi-2-text-to-video`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "sandbase/magi-2-text-to-video",
            {
                "aspect_ratio": "16:9",
                "duration": 5,
                "generate_audio": True,
                "prompt": "At dawn, waves break gently against the rocks as the camera slowly moves forward.",
                "resolution": "1080p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("sandbase/magi-2-text-to-video", {
      aspect_ratio: "16:9",
      duration: 5,
      generate_audio: true,
      prompt: "At dawn, waves break gently against the rocks as the camera slowly moves forward.",
      resolution: "1080p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/sandbase/magi-2-text-to-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"generate_audio\": true, \"prompt\": \"At dawn, waves break gently against the rocks as the camera slowly moves forward.\", \"resolution\": \"1080p\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/sandbase/magi-2-text-to-video/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "sandbase/magi-2-text-to-video",
                {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "generate_audio": True,
                    "prompt": "At dawn, waves break gently against the rocks as the camera slowly moves forward.",
                    "resolution": "1080p",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("sandbase/magi-2-text-to-video", {
      aspect_ratio: "16:9",
      duration: 5,
      generate_audio: true,
      prompt: "At dawn, waves break gently against the rocks as the camera slowly moves forward.",
      resolution: "1080p",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/sandbase/magi-2-text-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"generate_audio\": true, \"prompt\": \"At dawn, waves break gently against the rocks as the camera slowly moves forward.\", \"resolution\": \"1080p\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/sandbase/magi-2-text-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/sandbase/magi-2-text-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"16:9\""

Соотношение сторон выходного видео.Возможные значения: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`

duration

integer

по умолчанию:"5"

Длительность видео в секундах, от 4 до 30. Списание средств идет за каждую секунду.Диапазон: от `4` до `30`

generate_audio

boolean

по умолчанию:"true"

Генерировать аудио вместе с видео. Цена одинакова с аудио и без него.

prompt

string

обязательно

Опишите сцену, движение и звук. До 15 000 символов.

resolution

string

по умолчанию:"\"1080p\""

Разрешение выходного видео. Доступно только 1080p.Возможные значения: `1080p`

seed

integer

Необязательный seed для воспроизводимости. Пропустите его, чтобы получить случайный seed.Диапазон: от `0` до `4294967295`Формат: `int64`

Документ сгенерирован из схемы, которую Router отдает по адресу `GET /v2/models/sandbase/magi-2-text-to-video/openapi.json`, и по тому же документу он проверяет вызов, прежде чем запрос попадет к провайдеру.

### Выходы

error

object

Заполняется при сбое или превышении времени ожидания запуска.

error.message

string

error.type

string

id

string

обязательно

Непрозрачный id запуска. Используйте его ровно в том виде, в каком он возвращен.

model

string

Id модели Sandbase, например `sandai/magi-2/text-to-video`.

outputs

object[]

Сгенерированные выходы. Не возвращаются, пока запуск не завершен, а также у завершенного запуска, выход которого Sandbase ещё не передал.

outputs[].content_type

string

MIME-тип выхода.

outputs[].url

string

URL выхода.

status

string

обязательно

Статус: pending, running, completed, failed или timeout.

usage

object

Детали использования, специфичные для модели, если Sandbase их сообщает.

## Примеры

### Вход
    
    
    {
      "aspect_ratio": "16:9",
      "duration": 5,
      "generate_audio": true,
      "prompt": "At dawn, waves break gently against the rocks as the camera slowly moves forward.",
      "resolution": "1080p"
    }
    

### Выход
    
    
    {
      "id": "7b14644a-2110-4c80-951a-b216233e04fb",
      "model": "sandai/magi-2/text-to-video",
      "outputs": [
        {
          "content_type": "video/mp4",
          "url": "https://example.invalid/sandbase/magi-2/output.mp4"
        }
      ],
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/sandbase/magi-2-text-to-video/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/sandbase/magi-2-text-to-video/code)

[Magi 2 Reference To Video](https://docs.comfy.org/ru/development/comfy-router/models/sandbase/magi-2-reference-to-video/code)[Control Sketch](https://docs.comfy.org/ru/development/comfy-router/models/stability/control-sketch/code)
