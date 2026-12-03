---
url: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seed-2-0-mini-260215/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Seed 2.0 Mini 260215 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:35.684993+00:00
---

# Использовать Seed 2.0 Mini 260215 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seed-2-0-mini-260215/code/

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



BytePlus

# Использовать Seed 2.0 Mini 260215 с Comfy Router

Копировать страницуКопировать страницу

Вызов byteplus/seed-2-0-mini-260215 через Comfy Router: эндпоинт, форма запроса и ответ, возвращаемый Router.

Копировать страницуКопировать страницу

Справочник по API для `byteplus/seed-2-0-mini-260215`, доступной через Comfy Router от BytePlus. **Вход:** текст, изображение · **Выход:** текст

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`), а фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `byteplus/seed-2-0-mini-260215` **Эндпоинт:** `POST https://api.comfy.org/v2/models/byteplus/seed-2-0-mini-260215`

  * Дождаться результата

  * Поставить в очередь и получить позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "byteplus/seed-2-0-mini-260215",
            {
                "input": "Reply with the single word: ok",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("byteplus/seed-2-0-mini-260215", {
      input: "Reply with the single word: ok",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/seed-2-0-mini-260215 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/byteplus/seed-2-0-mini-260215/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "byteplus/seed-2-0-mini-260215",
                {
                    "input": "Reply with the single word: ok",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("byteplus/seed-2-0-mini-260215", {
      input: "Reply with the single word: ok",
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
    curl https://api.comfy.org/v2/models/byteplus/seed-2-0-mini-260215/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\"}"
    
    # 2. Опрашивайте, пока status не станет COMPLETED, выжидая указанное в каждом ответе число секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/seed-2-0-mini-260215/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/byteplus/seed-2-0-mini-260215/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

caching

object

Конфигурация кэша контекста.

caching.prefix

boolean

по умолчанию:"false"

Если задано значение true, создаётся только публичный префиксный кэш; модель не отвечает.

caching.type

string

Возможные значения: `enabled`, `disabled`

context_management

object

Стратегии управления контекстом (`clear_thinking`, `clear_tool_uses`), применяемые для того, чтобы окно контекста оставалось управляемым.

context_management.edits

object[]

Одна стратегия редактирования контекста, определяемая по `type`.

expire_at

integer

Метка времени Unix (секунды, UTC), при достижении которой сохранённый ответ и кэш истекают. Диапазон (creation_time, creation_time + 604800]. По умолчанию: creation_time + 259200 (3 дня).

include

string[]

Дополнительные поля вывода, которые нужно включить. Сейчас поддерживается: `reasoning.encrypted_content` (зашифрованные и сжатые рассуждения для ручного многоходового повторного использования).

input

string | object[]

обязательно

Текстовое содержимое или список элементов ввода, переданных модели.

instructions

string

Системное сообщение или сообщение разработчика, добавляемое как первая инструкция. Несовместимо с `caching`: если `caching.type` равен `enabled`, установка `instructions` возвращает ошибку.

max_output_tokens

integer

Максимальное число токенов вывода (ответ + цепочка рассуждений).

max_tool_calls

integer

Диапазон: от `1` до `10`

model

string

ID модели или Endpoint ID. Список моделей см. на <https://docs.byteplus.com/en/docs/ModelArk/1330310>, а Endpoint ID на <https://docs.byteplus.com/en/docs/ModelArk/1099522>. Прямой вызов v1 к POST /proxy/byteplus/api/v3/responses ОБЯЗАН его передавать: прокси отклоняет любое значение вне собственного списка разрешённых, а также его отсутствие, с кодом 400. Его НЕТ в списках `required` входных схем Comfy Router, поскольку Router подставляет его из сегмента пути `{model}` в /v2/models/byteplus/{model}, поэтому вызывающая сторона Router его опускает.

previous_response_id

string

ID предыдущего ответа, используемый для продолжения многоходового диалога. Вставляйте паузу ~100ms между запросами, чтобы избежать сбоев.

reasoning

object

Ограничивает нагрузку глубокого мышления.

reasoning.effort

string

`minimal` полностью отключает рассуждения. При `thinking.type = disabled` допускается только `minimal`.Возможные значения: `minimal`, `low`, `medium`, `high`

store

boolean

по умолчанию:"true"

Если задано значение true, ответ сохраняется и может быть получен по ID для многоходового использования.

temperature

number

по умолчанию:"1"

Диапазон: от `0` до `2`Формат: `float`

text

object

Конфигурация формата вывода.

text.format

object

Формат текстового вывода, определяемый по `type`. `text` возвращает естественный язык, `json_object` возвращает JSON-объект произвольной формы, `json_schema` ограничивает вывод схемой JSON Schema, заданной вызывающей стороной.

thinking

object

Управляет режимом глубокого мышления.

thinking.type

string

`enabled`: всегда рассуждать перед ответом. `disabled`: отвечать без дополнительных рассуждений. `auto`: модель решает для каждого запроса.Возможные значения: `enabled`, `disabled`, `auto`

tool_choice

`none`, `auto`, `required` | object

Режим выбора инструмента. Это поле поддерживают только модели seed-1-6.

tools

object[]

Инструмент, который модель может вызвать. Сейчас поддерживается только `function`.

tools[].description

string

tools[].name

string

обязательно

tools[].parameters

object

обязательно

JSON Schema, описывающая параметры функции.

tools[].type

string

по умолчанию:"\"function\""

обязательно

Возможные значения: `function`

top_p

number

по умолчанию:"0.7"

Диапазон: от `0` до `1`Формат: `float`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/byteplus/seed-2-0-mini-260215/openapi.json`: тот же документ, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

caching

object

caching.prefix

boolean

caching.type

string

Возможные значения: `enabled`, `disabled`

context_management

object

Стратегии управления контекстом, которые были фактически применены при формировании этого ответа. В отличие от запрашиваемого `BytePlusResponseContextManagement` (который только настраивает стратегии), здесь возвращаются стратегии, вызванные сервером, с указанием объёма очищенных данных.

context_management.applied_edits

object[]

Одно применённое изменение контекста, различаемое по `type`.

created_at

integer

обязательно

Unix-временная метка (в секундах) момента создания ответа.

error

object

Детали ошибки. Равно null, если ответ сформирован успешно.

error.code

string

обязательно

error.message

string

обязательно

expire_at

integer

Unix-временная метка (в секундах) истечения срока хранения ответа.

id

string

обязательно

Уникальный ID ответа. Используйте его как `previous_response_id`, чтобы продолжить разговор.

incomplete_details

object

Заполняется, когда `status` имеет значение `incomplete`.

incomplete_details.reason

string

Например, `max_output_tokens`, `content_filter`.

instructions

string

Копия поля `instructions` из запроса.

max_output_tokens

integer

max_tool_calls

integer

metadata

object

model

string

обязательно

ID модели, сгенерировавшей ответ.

object

string

по умолчанию:"\"response\""

обязательно

Возможные значения: `response`

output

object[]

обязательно

Упорядоченные элементы вывода, созданные моделью.

previous_response_id

string

reasoning

object

reasoning.effort

string

Возможные значения: `minimal`, `low`, `medium`, `high`

service_tier

string

Использование пакета с гарантией TPM. `default` означает отсутствие такого пакета.Возможные значения: `default`

status

string

обязательно

Возможные значения: `in_progress`, `completed`, `incomplete`, `failed`, `cancelled`

store

boolean

stream

boolean

temperature

number

Формат: `float`

text

object

Копия поля `text` из запроса.

text.format

object

Формат текстового вывода, различаемый по `type`. `text` возвращает естественный язык, `json_object` возвращает JSON-объект произвольной формы, `json_schema` ограничивает вывод JSON-схемой, переданной вызывающей стороной.

thinking

object

thinking.type

string

Возможные значения: `enabled`, `disabled`, `auto`

tool_choice

`none`, `auto`, `required` | object

tools

object[]

Инструмент, который модель может вызвать. Сейчас поддерживается только `function`.

tools[].description

string

tools[].name

string

обязательно

tools[].parameters

object

обязательно

JSON-схема, описывающая параметры функции.

tools[].type

string

по умолчанию:"\"function\""

обязательно

Возможные значения: `function`

top_p

number

Формат: `float`

usage

object

Разбивка использования токенов для выставления счетов и мониторинга.

usage.input_tokens

integer

обязательно

Всего токенов в запросе.

usage.input_tokens_details

object

Разбивка входных токенов (попадания в кэш и т. д.).

usage.input_tokens_details.cached_tokens

integer

Токены, полученные из кэша контекста.

usage.output_tokens

integer

обязательно

Всего токенов, сгенерированных моделью.

usage.output_tokens_details

object

Разбивка выходных токенов (рассуждения и т. д.).

usage.output_tokens_details.reasoning_tokens

integer

Токены, затраченные на цепочку рассуждений.

usage.tool_usage

object

Количество вызовов по каждому инструменту.

usage.tool_usage.image_process

integer

Количество вызовов инструмента обработки изображений.

usage.tool_usage.mcp

integer

Количество вызовов инструментов MCP.

usage.tool_usage.web_search

integer

Количество вызовов инструмента веб-поиска.

usage.tool_usage_details

object

Разбивка количества вызовов вложенных инструментов по каждому инструменту.

usage.tool_usage_details.image_process

object

Например, `{"zoom":1,"point":1,"grounding":1}`.

usage.tool_usage_details.mcp

object

Например, `{"mcp_server_tos":1,"mcp_server_tls":1}`.

usage.tool_usage_details.web_search

object

Например, `{"toutiao":1,"moji":1,"search_engine":1}`.

usage.total_tokens

integer

обязательно

input_tokens + output_tokens.

## Примеры

### Входы
    
    
    {
      "input": "Reply with the single word: ok"
    }
    

### Выходы
    
    
    {
      "created_at": 1767225600,
      "id": "resp_0a1b2c3d4e5f6a7b8c9d0e1f",
      "model": "seed-2-0-mini-260215",
      "object": "response",
      "output": [
        {
          "content": [
            {
              "annotations": [],
              "text": "ok",
              "type": "output_text"
            }
          ],
          "id": "msg_0a1b2c3d4e5f6a7b8c9d0e1f",
          "role": "assistant",
          "status": "completed",
          "type": "message"
        }
      ],
      "status": "completed",
      "usage": {
        "input_tokens": 14,
        "input_tokens_details": {
          "cached_tokens": 0
        },
        "output_tokens": 2,
        "total_tokens": 16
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/byteplus/seed-2-0-mini-260215/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/byteplus/seed-2-0-mini-260215/code)

[Seed 2.0 Lite 260228](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seed-2-0-lite-260228/code)[Seed 2.0 Pro 260328](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seed-2-0-pro-260328/code)
