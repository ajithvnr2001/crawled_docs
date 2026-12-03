---
url: https://docs.comfy.org/ru/development/comfy-router/models/anthropic/claude-sonnet-4-6/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Claude Sonnet 4.6 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:30.183778+00:00
---

# Использовать Claude Sonnet 4.6 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/anthropic/claude-sonnet-4-6/code/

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



Anthropic

# Использовать Claude Sonnet 4.6 с Comfy Router

Копировать страницуКопировать страницу

Вызов anthropic/claude-sonnet-4-6 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `anthropic/claude-sonnet-4-6`, предоставляемой через Comfy Router от Anthropic. **Вход:** текст, изображение · **Выход:** текст

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `anthropic/claude-sonnet-4-6` **Эндпоинт:** `POST https://api.comfy.org/v2/models/anthropic/claude-sonnet-4-6`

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
            "anthropic/claude-sonnet-4-6",
            {
                "max_tokens": 16,
                "messages": [
                    {
                        "content": "Reply with the single word: ok",
                        "role": "user",
                    },
                ],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("anthropic/claude-sonnet-4-6", {
      max_tokens: 16,
      messages: [
        {
          content: "Reply with the single word: ok",
          role: "user",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/anthropic/claude-sonnet-4-6 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"max_tokens\": 16, \"messages\": [{\"content\":\"Reply with the single word: ok\",\"role\":\"user\"}]}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/anthropic/claude-sonnet-4-6/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. Страница [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "anthropic/claude-sonnet-4-6",
                {
                    "max_tokens": 16,
                    "messages": [
                        {
                            "content": "Reply with the single word: ok",
                            "role": "user",
                        },
                    ],
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("anthropic/claude-sonnet-4-6", {
      max_tokens: 16,
      messages: [
        {
          content: "Reply with the single word: ok",
          role: "user",
        },
      ],
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/anthropic/claude-sonnet-4-6/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"max_tokens\": 16, \"messages\": [{\"content\":\"Reply with the single word: ok\",\"role\":\"user\"}]}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/anthropic/claude-sonnet-4-6/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/anthropic/claude-sonnet-4-6/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

max_tokens

integer

обязательно

Максимальное число токенов, которое нужно сгенерировать до остановки.

messages

object[]

обязательно

Реплики диалога. Полная таксономия блоков содержимого приведена в документации Anthropic Messages API.

messages[].content

object

обязательно

Либо строка в сокращённой форме, либо массив блоков содержимого (text, image, document, tool_use, tool_result, …).

messages[].role

string

обязательно

Возможные значения: `user`, `assistant`

model

string

Идентификатор модели Anthropic (например, `claude-sonnet-5`, `claude-opus-4-7`).

stream

boolean

На маршруте Router `POST /v2/models/anthropic/{model}` параметр `stream` НЕ ДЕЙСТВУЕТ: Router ПРИВОДИТ его к `false` перед отправкой и всегда возвращает готовое сообщение одним JSON-документом. На маршруте v1 `POST /proxy/anthropic/v1/messages` значение `true` превращает ответ в поток `text/event-stream` событий сообщений Anthropic вместо одного JSON-тела. Передавайте `stream` со значением `false` или не указывайте его в Router: вариант ответа 200 операции `/proxy/` с `text/event-stream` не имеет аналога в Router.

system

object

Системный промпт верхнего уровня. Либо строка, либо массив блоков содержимого; и то, и другое доходит до Anthropic без изменений.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/anthropic/claude-sonnet-4-6/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

id

string

model

string

role

string

stop_reason

string

stop_sequence

string

type

string

usage

object

Использование токенов для вызова Anthropic Messages API.

usage.cache_creation

object

Разбивка по TTL входных токенов, записанных в кэш, для вызова Anthropic Messages API.

usage.cache_creation.ephemeral_1h_input_tokens

integer

usage.cache_creation.ephemeral_5m_input_tokens

integer

usage.cache_creation_input_tokens

integer

usage.cache_read_input_tokens

integer

usage.input_tokens

integer

usage.output_tokens

integer

content

object[]

обязательно

Блоки содержимого ответа по порядку. Присутствуют в каждом завершённом сообщении; пусто, если реплика ничего не произвела.

content[].text

string

Текст блока. Присутствует в блоках `text` и отсутствует во всех остальных типах.

content[].type

string

Тип блока. Только блок `text` несёт `text`; остальные, которые Anthropic присылает сегодня, это `thinking`, `redacted_thinking`, `tool_use`, `server_tool_use` и блоки результатов инструментов, и список остаётся открытым.

## Примеры

### Входы
    
    
    {
      "max_tokens": 16,
      "messages": [
        {
          "content": "Reply with the single word: ok",
          "role": "user"
        }
      ]
    }
    

### Выходы
    
    
    {
      "content": [
        {
          "text": "ok",
          "type": "text"
        }
      ],
      "id": "msg_01ExampleInvalidPlaceholder",
      "model": "claude-sonnet-4-6",
      "role": "assistant",
      "stop_reason": "end_turn",
      "stop_sequence": null,
      "type": "message",
      "usage": {
        "input_tokens": 16,
        "output_tokens": 3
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/anthropic/claude-sonnet-4-6/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/anthropic/claude-sonnet-4-6/code)

[Claude Opus 5](https://docs.comfy.org/ru/development/comfy-router/models/anthropic/claude-opus-5/code)[Claude Sonnet 5.5](https://docs.comfy.org/ru/development/comfy-router/models/anthropic/claude-sonnet-5-5/code)
