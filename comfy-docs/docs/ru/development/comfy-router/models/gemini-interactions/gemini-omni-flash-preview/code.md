---
url: https://docs.comfy.org/ru/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Gemini Omni Flash Preview \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-30T14:56:36.071324+00:00
---

# Использовать Gemini Omni Flash Preview с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code/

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



Gemini Interactions

# Использовать Gemini Omni Flash Preview с Comfy Router

Копировать страницуКопировать страницу

Вызов gemini-interactions/gemini-omni-flash-preview через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `gemini-interactions/gemini-omni-flash-preview`, предоставляемой Comfy Router от Gemini Interactions. **Вход:** Текст, Изображение, Аудио, Видео · **Выход:** Текст + Видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `gemini-interactions/gemini-omni-flash-preview` **Эндпоинт:** `POST https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-flash-preview`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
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
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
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
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-flash-preview/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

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
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("gemini-interactions/gemini-omni-flash-preview", {
      input: "Reply with the single word: ok",
      stream: false,
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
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

Либо строка промпта, либо массив типизированных частей содержимого (текст, изображение, аудио, видео, документ), необязательно сгруппированных в ходы `{role, content}`. Часть с видео можно передать встроенно, `{"type":"video","data":"<base64>","mime_type":"video/mp4"}`, где `mime_type` принимает одно из значений: `video/mp4`, `video/mpeg`, `video/mpg`, `video/mov`, `video/avi`, `video/x-flv`, `video/webm`, `video/wmv` или `video/3gpp`, а Gemini Omni принимает клипы длительностью до 15 с. Часть с видео также можно задать с помощью подписанного Comfy URL ресурса в поле `uri`. Такое видео загружается на стороне сервера (до 20 MiB для каждого и 40 MiB суммарно, не более 4 таких частей, в форматах mp4, mov, webm, mpeg или 3gpp) и отправляется в Google встроенно, при этом остальные поля части сохраняются. Любой другой `uri` видео с http(s) отклоняется с кодом 400, прежде чем он попадёт в Google (URI Gemini Files API на `generativelanguage.googleapis.com` или URL YouTube передаются в Google без изменений). Части с изображением и аудио по-прежнему можно задавать через `uri`.

model

string

Идентификатор модели Gemini: `gemini-omni-1.2-flash` или `gemini-omni-1.1-flash` (общедоступные), устаревший `gemini-omni-flash-preview` или `lyria-3.5` (генерация полных песен Google Lyria 3.5, оплата за каждую песню). В маршруте Comfy Router `POST /v2/models/gemini-interactions/{model}` он передаётся из пути и может быть опущен. Эти четыре варианта написания (набор, который Comfy Router адресует как `gemini-interactions/<model>`) и есть то, что обслуживает эта операция (supportedGeminiInteractionModels); здесь они перечислены явно, а не ограничены перечислением (enum), поскольку прокси сам проверяет модель и возвращает собственный 400 для варианта написания, который он не обслуживает.

previous_interaction_id

string

ID ранее сохранённого взаимодействия, позволяющий выполнять многоходовое редактирование видео с сохранением состояния.

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/gemini-interactions/gemini-omni-flash-preview/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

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

В ответе Router всегда возвращается `completed`. Другие статусы провайдера (`in_progress`, `requires_action`, `failed`, `cancelled`, `incomplete`, `budget_exceeded`) не доходят до вызывающей стороны через Router с кодом 200; они возвращаются как ошибка Comfy Router с телом ответа провайдера.Возможные значения: `completed`

steps

object[]

обязательно

Временная шкала взаимодействия, в порядке следования. Здесь она уточнена по сравнению с нетипизированным `steps` в `GeminiInteraction`, чтобы конечный элемент вывода был адресуемым; провайдер продолжает добавлять типы шагов, поэтому элемент описан как `additionalProperties: true`, а объявлены только поля, которые читает вызывающий код Router.

steps[].content

object[]

Типизированные блоки содержимого этого шага.

steps[].content[].data

string

Встроенные медиаданные в кодировке Base64 в блоке медиаданных, передаваемом встроенно. Google ограничивает размер встроенных медиаданных значением 4 MB и требует указать `delivery: uri` выше этого блока.

steps[].content[].mime_type

string

Тип медиа для `data` или `uri` в блоке медиа.

steps[].content[].text

string

Сгенерированный текст. Присутствует в блоке `text`; это конечный элемент, который проверяет ночной сценарий Router SDK, а именно шаг `model_output` (`steps[type=model_output].content[].text`).

steps[].content[].type

string

Тип блока: `text`, `image`, `audio`, `video` или `document`.

steps[].content[].uri

string

Ссылка на медиаданные, переданные вне основного канала: вызывающая сторона получает их по URI, указанному в ссылке.

steps[].type

string

Тип шага. `model_output` обозначает сгенерированный ответ; `user_input` обозначает собственную реплику вызывающей стороны, возвращаемую маршрутом извлечения; `thought` обозначает внутренние рассуждения. Шаги инструментов (`function_call`, `function_result`, `code_execution_call`, `google_search_call`, …) открыты для расширения, и Google добавляет к ним новые.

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

### Входы
    
    
    {
      "input": "Reply with the single word: ok",
      "stream": false
    }
    

### Выходы
    
    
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

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Последнее изменение 30 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code)

[Gemini Omni 1.2 Flash](https://docs.comfy.org/ru/development/comfy-router/models/gemini-interactions/gemini-omni-1-2-flash/code)[Lyria 3.5](https://docs.comfy.org/ru/development/comfy-router/models/gemini-interactions/lyria-3-5/code)
