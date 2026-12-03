---
url: https://docs.comfy.org/ru/development/comfy-router/models/krea/krea-2-medium-turbo/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Krea 2 Medium Turbo \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:45.094385+00:00
---

# Использовать Krea 2 Medium Turbo с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/krea/krea-2-medium-turbo/code/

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



Krea

# Использовать Krea 2 Medium Turbo с Comfy Router

Копировать страницуКопировать страницу

Вызов krea/krea-2-medium-turbo через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `krea/krea-2-medium-turbo`, предоставляемого Comfy Router от Krea. **Вход:** текст · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `krea/krea-2-medium-turbo` **Эндпоинт:** `POST https://api.comfy.org/v2/models/krea/krea-2-medium-turbo`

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
            "krea/krea-2-medium-turbo",
            {
                "aspect_ratio": "1:1",
                "prompt": "a red circle",
                "resolution": "1K",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("krea/krea-2-medium-turbo", {
      aspect_ratio: "1:1",
      prompt: "a red circle",
      resolution: "1K",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/krea/krea-2-medium-turbo \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"1:1\", \"prompt\": \"a red circle\", \"resolution\": \"1K\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/krea/krea-2-medium-turbo/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. Раздел [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторных попытках.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "krea/krea-2-medium-turbo",
                {
                    "aspect_ratio": "1:1",
                    "prompt": "a red circle",
                    "resolution": "1K",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, ожидая указанный сервером Retry-After.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторных попытках.
    const handle = await comfy.models.submit("krea/krea-2-medium-turbo", {
      aspect_ratio: "1:1",
      prompt: "a red circle",
      resolution: "1K",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, ожидая указанный сервером Retry-After.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/krea/krea-2-medium-turbo/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"1:1\", \"prompt\": \"a red circle\", \"resolution\": \"1K\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, ожидая указанное в каждом ответе число секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/krea/krea-2-medium-turbo/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/krea/krea-2-medium-turbo/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

обязательно

Соотношение сторон. Одно из: 1:1, 4:3, 3:2, 16:9, 2.35:1, 4:5, 2:3, 9:16.Возможные значения: `1:1`, `4:3`, `3:2`, `16:9`, `2.35:1`, `4:5`, `2:3`, `9:16`

creativity

string

по умолчанию:"\"medium\""

Сила интерпретации промпта: raw=0, low=10, medium=50, high=100.Возможные значения: `raw`, `low`, `medium`, `high`

image_style_references

object[]

Референсы стиля, которые нужно использовать для генерации

image_style_references[].strength

number

обязательно

Диапазон: от `-2` до `2`Формат: `double`

image_style_references[].url

string (uri)

Формат: `uri`

moodboards

object[]

Мудборды, которые нужно использовать для генерации. Сейчас поддерживается только один мудборд.

moodboards[].id

string (uuid)

обязательно

Формат: `uuid`

moodboards[].strength

number

по умолчанию:"0.35"

Диапазон: от `-0.5` до `1.5`Формат: `double`

prompt

string

обязательно

resolution

string

обязательно

Масштаб разрешения. Одно из: 1K.Возможные значения: `1K`

seed

number

styles

object[]

Стили (обычно LoRA), которые нужно использовать для генерации

styles[].id

string

обязательно

styles[].strength

number

обязательно

Диапазон: от `-2` до `2`Формат: `double`

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/krea/krea-2-medium-turbo/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

completed_at

string (date-time)

обязательно

Формат: `date-time`

created_at

string (date-time)

обязательно

Формат: `date-time`

error

object

Устанавливается только когда статус failed. У отменённой задачи его нет.

error.code

string

обязательно

Почему задача не выполнена: content_policy, invalid_request, validation_failed, model_unavailable, insufficient_balance, timeout, auto_cancelled, provider_error, internal или node_app_node_failed. Неизвестный код следует трактовать как internal.

error.message

string

Необязательно. Произвольный текст провайдера для provider_error и internal.

error.param

string

Параметр запроса, который нужно изменить; присутствует при invalid_request и validation_failed.

job_id

string (uuid)

обязательно

Формат: `uuid`

result

object

обязательно

Завершённая генерация. Здесь значение не может быть null, в отличие от `KreaJob`: терминальная задача, у которой `result` не содержит `urls`, возвращается как ошибка Comfy Router, поэтому ответ `200` всегда его содержит.

result.style_id

string

Устанавливается задачами loraTraining, а не генерацией; ответ `200` для этих моделей содержит `urls`.

result.urls

string (uri)[]

обязательно

Сгенерированные изображения в виде ссылок для скачивания. Хотя бы одна, поскольку задача со статусом `completed` и пустым `urls` считается `success_without_output` и никогда не доходит до этого документа.

status

string

обязательно

В этом документе всегда `completed`: это единственный статус, который Router сообщает как успех, а словарь Krea сопоставляется без приведения регистра.Возможные значения: `completed`

## Примеры

### Входы
    
    
    {
      "aspect_ratio": "1:1",
      "prompt": "a red circle",
      "resolution": "1K"
    }
    

### Выходы
    
    
    {
      "completed_at": "2027-01-01T00:00:37Z",
      "created_at": "2027-01-01T00:00:00Z",
      "job_id": "7f1c2e84-5b90-4a37-8d61-2c0f9ab4e153",
      "result": {
        "urls": [
          "https://example.invalid/krea/krea-2/generated.png"
        ]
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/krea/krea-2-medium-turbo/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/krea/krea-2-medium-turbo/code)

[Krea 2 Large](https://docs.comfy.org/ru/development/comfy-router/models/krea/krea-2-large/code)[Krea 2 Medium](https://docs.comfy.org/ru/development/comfy-router/models/krea/krea-2-medium/code)
