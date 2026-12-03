---
url: https://docs.comfy.org/ru/development/comfy-router/models/anthropic/claude-haiku-4-5-20251001/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Claude Haiku 4.5 20251001 \u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:29.186901+00:00
---

# Использовать Claude Haiku 4.5 20251001 в Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/anthropic/claude-haiku-4-5-20251001/code/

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

# Использовать Claude Haiku 4.5 20251001 в Comfy Router

Копировать страницуКопировать страницу

Вызов anthropic/claude-haiku-4-5-20251001 через Comfy Router: конечная точка, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочная информация по API для `anthropic/claude-haiku-4-5-20251001`, предоставляемой Comfy Router от Anthropic. **Вход:** текст, изображение · **Выход:** текст

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `anthropic/claude-haiku-4-5-20251001` **Эндпоинт:** `POST https://api.comfy.org/v2/models/anthropic/claude-haiku-4-5-20251001`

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
            "anthropic/claude-haiku-4-5-20251001",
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
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("anthropic/claude-haiku-4-5-20251001", {
      max_tokens: 16,
      messages: [
        {
          content: "Reply with the single word: ok",
          role: "user",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/anthropic/claude-haiku-4-5-20251001 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"max_tokens\": 16, \"messages\": [{\"content\":\"Reply with the single word: ok\",\"role\":\"user\"}]}"
    

То же тело, отправленное на `POST https://api.comfy.org/v2/models/anthropic/claude-haiku-4-5-20251001/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. Раздел [Queued delivery](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторных попытках.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "anthropic/claude-haiku-4-5-20251001",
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
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторных попытках.
    const handle = await comfy.models.submit("anthropic/claude-haiku-4-5-20251001", {
      max_tokens: 16,
      messages: [
        {
          content: "Reply with the single word: ok",
          role: "user",
        },
      ],
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/anthropic/claude-haiku-4-5-20251001/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"max_tokens\": 16, \"messages\": [{\"content\":\"Reply with the single word: ok\",\"role\":\"user\"}]}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/anthropic/claude-haiku-4-5-20251001/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/anthropic/claude-haiku-4-5-20251001/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

max_tokens

integer

обязательно

Максимальное число токенов для генерации до остановки.

messages

object[]

обязательно

Реплики диалога. Полную классификацию блоков содержимого см. в документации Anthropic Messages API.

messages[].content

object

обязательно

Либо строка-сокращение, либо массив блоков содержимого (text, image, document, tool_use, tool_result, …).

messages[].role

string

обязательно

Возможные значения: `user`, `assistant`

model

string

Идентификатор модели Anthropic (например, `claude-sonnet-5`, `claude-opus-4-7`).

stream

boolean

На маршруте Comfy Router `POST /v2/models/anthropic/{model}` параметр `stream` НЕ ДЕЙСТВУЕТ: Router ПРИВОДИТ его к `false` перед отправкой и всегда возвращает завершённое сообщение одним JSON-документом. На маршруте v1 `POST /proxy/anthropic/v1/messages` значение `true` превращает ответ в `text/event-stream` событий сообщений Anthropic вместо одного JSON-тела. На Router отправляйте `stream` со значением false или опустите его: у части ответа 200 операции `/proxy/` с `text/event-stream` нет аналога в Router.

system

object

Системный промпт верхнего уровня. Либо строка, либо массив блоков содержимого; и то и другое доходит до Anthropic без изменений.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/anthropic/claude-haiku-4-5-20251001/openapi.json`, того же документа, по которому он проверяет вызов перед тем, как запрос достигнет провайдера.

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

Разбивка входных токенов, записанных в кэш, по TTL для вызова Anthropic Messages API.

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

Блоки содержимого ответа по порядку. Присутствуют в каждом завершённом сообщении; пусто, если реплика ничего не дала.

content[].text

string

Текст блока. Присутствует в блоках `text` и отсутствует во всех остальных видах.

content[].type

string

Вид блока. `text` это блок, который несёт `text`; `thinking`, `redacted_thinking`, `tool_use`, `server_tool_use` и блоки результатов инструментов это остальные виды, которые Anthropic отправляет сегодня, и список остаётся открытым.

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
      "model": "claude-haiku-4-5-20251001",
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/anthropic/claude-haiku-4-5-20251001/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/anthropic/claude-haiku-4-5-20251001/code)

[Claude Fable 5](https://docs.comfy.org/ru/development/comfy-router/models/anthropic/claude-fable-5/code)[Claude Opus 4.6](https://docs.comfy.org/ru/development/comfy-router/models/anthropic/claude-opus-4-6/code)
