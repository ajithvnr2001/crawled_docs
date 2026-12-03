---
url: https://docs.comfy.org/ru/development/comfy-router/models/beeble/switchx/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c SwitchX \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:30.742765+00:00
---

# Использовать SwitchX с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/beeble/switchx/code/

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



Beeble

# Использовать SwitchX с Comfy Router

Копировать страницуКопировать страницу

Вызов beeble/switchx через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `beeble/switchx`, предоставляемого Comfy Router от Beeble. **Вход:** изображение, видео, текст · **Выход:** изображение + видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. В сниппетах Python и TypeScript используются Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `beeble/switchx` **Эндпоинт:** `POST https://api.comfy.org/v2/models/beeble/switchx`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "beeble/switchx",
            {
                "alpha_mode": "auto",
                "generation_type": "image",
                "max_resolution": 720,
                "prompt": "A cinematic product photo of a glass lamp on a marble table",
                "source_uri": "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("beeble/switchx", {
      alpha_mode: "auto",
      generation_type: "image",
      max_resolution: 720,
      prompt: "A cinematic product photo of a glass lamp on a marble table",
      source_uri: "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/beeble/switchx \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"alpha_mode\": \"auto\", \"generation_type\": \"image\", \"max_resolution\": 720, \"prompt\": \"A cinematic product photo of a glass lamp on a marble table\", \"source_uri\": \"https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/beeble/switchx/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "beeble/switchx",
                {
                    "alpha_mode": "auto",
                    "generation_type": "image",
                    "max_resolution": 720,
                    "prompt": "A cinematic product photo of a glass lamp on a marble table",
                    "source_uri": "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, ожидая Retry-After, который называет сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, возбуждает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("beeble/switchx", {
      alpha_mode: "auto",
      generation_type: "image",
      max_resolution: 720,
      prompt: "A cinematic product photo of a glass lamp on a marble table",
      source_uri: "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, ожидая Retry-After, который называет сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправьте запрос. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/beeble/switchx/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"alpha_mode\": \"auto\", \"generation_type\": \"image\", \"max_resolution\": 720, \"prompt\": \"A cinematic product photo of a glass lamp on a marble table\", \"source_uri\": \"https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, ожидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/beeble/switchx/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Заберите результат. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/beeble/switchx/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

alpha_mode

string

обязательно

Режим альфа-канала: auto, fill, custom или selectВозможные значения: `auto`, `fill`, `custom`, `select`

alpha_uri

string

URI пользовательской альфа-маски. Обязательно, если alpha_mode равен custom или select. Игнорируется для auto или fill.

callback_url

string

HTTPS-URL для уведомления через вебхук о завершении или ошибке.

generation_type

string

обязательно

Тип выходных данных: изображение или видеоВозможные значения: `image`, `video`

idempotency_key

string

Ключ идемпотентности для безопасных повторных попыток. Если задача с тем же ключом уже существует для вашей учётной записи, API возвращает статус существующей задачи вместо создания дубликата.

max_resolution

integer

по умолчанию:"1080"

Максимальное разрешение выходных данных: 720 или 1080 (по умолчанию: 1080).

prompt

string

Текстовое описание желаемого результата (максимум 2,000 символов). Требуется хотя бы одно из полей prompt или reference_image_uri.

reference_image_uri

string

URI референсного изображения для переноса стиля. Принимает те же типы URI, что и source_uri.

source_uri

string

обязательно

URI исходного изображения или видео. Принимает beeble://uploads/{id}/{filename}, URL-адреса https или URI data:{mime};base64 (максимум 50 MB).

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/beeble/switchx/openapi.json`: это тот же документ, по которому он проверяет вызов до того, как запрос доходит до провайдера.

### Выходы

alpha_mode

string

auto, fill, custom или select

completed_at

string

Отметка времени ISO 8601, когда задача была выполнена или завершилась с ошибкой.

created_at

string

Отметка времени ISO 8601, когда задача была создана.

error

string

Сообщение об ошибке (присутствует, когда статус равен failed).

generation_type

string

image или video

id

string

обязательно

Идентификатор задачи (swx_…)

modified_at

string

Отметка времени ISO 8601 последнего изменения статуса.

output

object

Подписанные URL для выходов задачи SwitchX.

output.alpha

string

URL альфа-маски.

output.render

string

URL скомпонованного результата.

output.source

string

URL предварительно обработанного источника.

progress

integer

Процент выполнения (0-100).

status

string

обязательно

Текущий статус задачи.Возможные значения: `in_queue`, `processing`, `completed`, `failed`

webhook

object

Статус доставки вебхука для задачи SwitchX.

webhook.attempts

integer

Количество попыток доставки на данный момент.

webhook.last_error

string

Сообщение об ошибке последней неудачной попытки доставки.

webhook.status

string

pending, delivered или failed

## Примеры

### Вход
    
    
    {
      "alpha_mode": "auto",
      "generation_type": "image",
      "max_resolution": 720,
      "prompt": "A cinematic product photo of a glass lamp on a marble table",
      "source_uri": "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80"
    }
    

### Выход
    
    
    {
      "alpha_mode": "auto",
      "completed_at": "2027-01-01T00:01:04Z",
      "created_at": "2027-01-01T00:00:00Z",
      "generation_type": "image",
      "id": "swx_1a2b3c4d5e6f7a8b",
      "modified_at": "2027-01-01T00:01:04Z",
      "output": {
        "alpha": "https://example.invalid/beeble/switchx/alpha.png",
        "render": "https://example.invalid/beeble/switchx/render.png",
        "source": "https://example.invalid/beeble/switchx/source.png"
      },
      "progress": 100,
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/beeble/switchx/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/beeble/switchx/code)

[Claude Sonnet 5](https://docs.comfy.org/ru/development/comfy-router/models/anthropic/claude-sonnet-5/code)[Erase V1](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/erase-v1/code)
