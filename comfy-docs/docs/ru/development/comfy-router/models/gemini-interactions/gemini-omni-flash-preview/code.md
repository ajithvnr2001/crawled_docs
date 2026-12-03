---
url: https://docs.comfy.org/ru/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Gemini Omni Flash Preview \u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:39.298280+00:00
---

# Использовать Gemini Omni Flash Preview в Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code/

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



Gemini Interactions

# Использовать Gemini Omni Flash Preview в Comfy Router

Копировать страницуКопировать страницу

Вызывайте gemini-interactions/gemini-omni-flash-preview через Comfy Router: конечная точка, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `gemini-interactions/gemini-omni-flash-preview`, который обслуживается Comfy Router из Gemini Interactions. **Вход:** текст, изображение, аудио, видео · **Выход:** текст + изображение + аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL это тот же вызов напрямую по HTTP. **ID модели:** `gemini-interactions/gemini-omni-flash-preview` **Эндпоинт:** `POST https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-flash-preview`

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
            "gemini-interactions/gemini-omni-flash-preview",
            {
                "input": "Reply with the single word: ok",
                "stream": False,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("gemini-interactions/gemini-omni-flash-preview", {
      input: "Reply with the single word: ok",
      stream: false,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-flash-preview \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"stream\": false}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-flash-preview/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. Раздел [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "gemini-interactions/gemini-omni-flash-preview",
                {
                    "input": "Reply with the single word: ok",
                    "stream": False,
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("gemini-interactions/gemini-omni-flash-preview", {
      input: "Reply with the single word: ok",
      stream: false,
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-flash-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"stream\": false}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-flash-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-flash-preview/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Либо строка промпта, либо массив типизированных частей содержимого (text, image, audio, video, document), при необходимости сгруппированных в ходы `{role, content}`. Часть с видео принимается встроенно: `{"type":"video","data":"<base64>","mime_type":"video/mp4"}`, где `mime_type` это одно из значений `video/mp4`, `video/mpeg`, `video/mpg`, `video/mov`, `video/avi`, `video/x-flv`, `video/webm`, `video/wmv` или `video/3gpp`, а Gemini Omni принимает клипы длительностью до 15 с. Часть с видео также может быть задана подписанным Comfy URL ресурса в `uri`. Такое видео загружается на сервере (до 20 MiB каждое и 40 MiB суммарно, не более 4 таких частей, в форматах mp4, mov, webm, mpeg или 3gpp) и отправляется в Google встроенно с сохранением остальных полей части. Любой другой http(s) `uri` видео отклоняется с ошибкой 400, прежде чем достигнет Google (uri Gemini Files API на `generativelanguage.googleapis.com` или URL YouTube передаётся в Google без изменений). Части с изображением и аудио по-прежнему можно задавать через `uri`.

model

string

Идентификатор модели Gemini: `gemini-omni-1.2-flash` или `gemini-omni-1.1-flash` (общедоступные), либо устаревший `gemini-omni-flash-preview`. На маршруте Comfy Router `POST /v2/models/gemini-interactions/{model}` он берётся из пути и может быть опущен. Именно эти три написания (набор, который Comfy Router адресует как `gemini-interactions/<model>`) обслуживает эта операция (supportedGeminiInteractionModels); здесь они перечислены явно, а не ограничены перечислением, потому что прокси сам проверяет модель и отвечает собственным 400 на написание, которое он не обслуживает.

previous_interaction_id

string

ID ранее сохранённого взаимодействия, позволяющий вести многоходовое редактирование видео с сохранением состояния.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/gemini-interactions/gemini-omni-flash-preview/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос достигнет провайдера.

### Выходы

id

string

model

string

object

string

status

string

обязательно

В ответе Router всегда `completed`. Остальные статусы провайдера (`in_progress`, `requires_action`, `failed`, `cancelled`, `incomplete`, `budget_exceeded`) не доходят до вызывающей стороны через Router со статусом 200; они возвращаются как ошибка Comfy Router с телом ответа провайдера.Возможные значения: `completed`

steps

object[]

обязательно

Хронология взаимодействия по порядку. Здесь она сужена по сравнению с нетипизированным `steps` в `GeminiInteraction`, чтобы конечный элемент вывода был адресуемым; провайдер продолжает добавлять типы шагов, поэтому элемент имеет `additionalProperties: true`, а объявлены только те поля, которые читает вызывающая сторона Router.

steps[].content

object[]

Типизированные блоки содержимого этого шага.

steps[].content[].data

string

Медиа в кодировке Base64, если медиаблок доставлен встроенно. Google ограничивает встроенные медиа 4 MB и требует `delivery: uri` сверх этого.

steps[].content[].mime_type

string

Тип медиа для `data` или `uri` в медиаблоке.

steps[].content[].text

string

Сгенерированный текст. Присутствует в блоке `text`, и именно этот конечный элемент проверяет ночной тест-кейс Router SDK, причём конкретно на шаге `model_output` (`steps[type=model_output].content[].text`).

steps[].content[].type

string

Вид блока: `text`, `image`, `audio`, `video` или `document`.

steps[].content[].uri

string

Ссылка на медиа, доставленные вне основного канала, которые вызывающая сторона получает по указанному URI.

steps[].type

string

Вид шага. `model_output` это сгенерированный ответ; `user_input` это собственный ход вызывающей стороны, возвращённый маршрутом извлечения; `thought` это внутренние рассуждения. Шаги инструментов (`function_call`, `function_result`, `code_execution_call`, `google_search_call`, …) открыты, и Google добавляет к ним новые.

usage

object

Использование токенов для взаимодействия с Gemini.

usage.input_tokens_by_modality

object[]

Количество токенов для одной модальности.

usage.input_tokens_by_modality[].modality

string

Одно из значений: `text`, `image`, `audio`, `video`, `document`.

usage.input_tokens_by_modality[].tokens

integer

usage.output_tokens_by_modality

object[]

Количество токенов для одной модальности.

usage.output_tokens_by_modality[].modality

string

Одно из значений: `text`, `image`, `audio`, `video`, `document`.

usage.output_tokens_by_modality[].tokens

integer

usage.total_cached_tokens

integer

usage.total_input_tokens

integer

usage.total_output_tokens

integer

usage.total_thought_tokens

integer

usage.total_tokens

integer

## Примеры

### Вход
    
    
    {
      "input": "Reply with the single word: ok",
      "stream": false
    }
    

### Выход
    
    
    {
      "id": "interactions/3f6c1a90-2b47-4d18-9a55-7c0e8b21d4f3",
      "object": "interaction",
      "status": "completed",
      "steps": [
        {
          "content": [
            {
              "text": "ok",
              "type": "text"
            }
          ],
          "type": "model_output"
        }
      ],
      "usage": {
        "input_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 9
          }
        ],
        "output_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 2
          }
        ],
        "total_cached_tokens": 0,
        "total_input_tokens": 9,
        "total_output_tokens": 2,
        "total_thought_tokens": 0,
        "total_tokens": 11
      }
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code)

[Gemini Omni 1.2 Flash](https://docs.comfy.org/ru/development/comfy-router/models/gemini-interactions/gemini-omni-1-2-flash/code)[Gemini 2.5 Flash Image](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-2-5-flash-image/code)
