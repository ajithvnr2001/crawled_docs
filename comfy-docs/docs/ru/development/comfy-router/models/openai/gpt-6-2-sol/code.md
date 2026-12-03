---
url: https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-6-2-sol/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c GPT 6.2 Sol \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:50.007367+00:00
---

# Использовать GPT 6.2 Sol с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-6-2-sol/code/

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



OpenAI

# Использовать GPT 6.2 Sol с Comfy Router

Копировать страницуКопировать страницу

Вызов openai/gpt-6.2-sol через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `openai/gpt-6.2-sol`, который предоставляет Comfy Router от OpenAI. **Вход:** текст, изображение · **Выход:** текст

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL — это тот же вызов по обычному HTTP. **ID модели:** `openai/gpt-6.2-sol` **Эндпоинт:** `POST https://api.comfy.org/v2/models/openai/gpt-6.2-sol`

  * Дождаться результата

  * Отправить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "openai/gpt-6.2-sol",
            {
                "input": "Reply with the single word: ok",
                "max_output_tokens": 1024,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("openai/gpt-6.2-sol", {
      input: "Reply with the single word: ok",
      max_output_tokens: 1024,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/openai/gpt-6.2-sol \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"max_output_tokens\": 1024}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/openai/gpt-6.2-sol/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "openai/gpt-6.2-sol",
                {
                    "input": "Reply with the single word: ok",
                    "max_output_tokens": 1024,
                },
            )
            print("request_id:", handle.request_id)  # с ID модели другому процессу больше ничего не нужно
    
            # Опрос до завершения запроса с ожиданием Retry-After, указанного сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызовет здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("openai/gpt-6.2-sol", {
      input: "Reply with the single word: ok",
      max_output_tokens: 1024,
    });
    console.log("requestId:", handle.requestId); // с ID модели другому процессу больше ничего не нужно
    
    // Опрос до завершения запроса с ожиданием Retry-After, указанного сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклонится здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/openai/gpt-6.2-sol/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"max_output_tokens\": 1024}"
    
    # 2. Опрос до статуса COMPLETED с ожиданием Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/openai/gpt-6.2-sol/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/openai/gpt-6.2-sol/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

include

string[]

Дополнительные выходные данные, которые нужно включить в ответ модели.

input

string | object[]

обязательно

Входы модели в виде текста, изображения или файла, используемые для генерации ответа. Единственное поле этого контракта, которое Router не может подставить, и единственная запись в `required` ниже.

instructions

string

Вставляет системное сообщение (или сообщение разработчика) первым элементом в контекст модели.

max_output_tokens

integer

Верхняя граница числа токенов, генерируемых для ответа, включая видимые выходные токены и токены рассуждений. Для reasoning-id этот потолок делится со скрытыми токенами рассуждений, поэтому небольшое значение может израсходовать весь бюджет ещё до появления любого видимого текста. Именно поэтому smoke-тесты reasoning отправляют 1024, а чат-тесты: 16.Диапазон: от `1` до `…`

model

string

Идентификатор модели OpenAI. В Comfy Router это поле НЕОБЯЗАТЕЛЬНО, и Router заполняет его из сегмента пути `{model}`; явный `null` заменяется тем же способом. Отправка значения, не совпадающего с путём, отклоняется.

parallel_tool_calls

boolean

Разрешать ли модели выполнять вызовы инструментов параллельно.

previous_response_id

string

Идентификатор предыдущего ответа для многоходовых диалогов.

reasoning

object

ТОЛЬКО ДЛЯ REASONING-УРОВНЯ. Конфигурация для reasoning-моделей, например `{"effort": "medium"}`. Передаётся без изменений; допустимые ключи см. в руководстве OpenAI по рассуждениям. Id чат-уровня её игнорирует.

store

boolean

Сохраняет ли OpenAI сгенерированный ответ для последующего получения.

stream

boolean

Объявлено, чтобы вызов с этим полем не отклонялся, но НЕ ДЕЙСТВУЕТ на этой поверхности: Router ПРИВОДИТ его к `false` перед отправкой, поскольку он захватывает ответ провайдера, а не ретранслирует `text/event-stream`, который не может декодировать, поэтому потоковая генерация была бы оплачена OpenAI, но никем не учтена. Ни одна поверхность Comfy не отдаёт поток: вход v1 `POST /proxy/openai/v1/responses` отклоняет `stream: true` с кодом 400 и никогда не пересылает запрос наверх, поэтому опустите поле или отправьте `false` на любой поверхности и читайте завершённый ответ как одно тело JSON.

temperature

number

Температура выборки. ТОЛЬКО ЧАТ-УРОВЕНЬ: reasoning-id серии o (`o1`, `o1-pro`, `o3`, `o4-mini`) отклоняют этот параметр в OpenAI. Router не отклоняет его за них (см. примечание к этому компоненту о том, почему два уровня используют одну схему), поэтому на reasoning-вызов, отправивший его, отвечает собственная ошибка OpenAI.Диапазон: от `0` до `2`

text

object

Конфигурация формата выхода, например `{"format": {"type": "json_schema", ...}}` для Structured Outputs. Передаётся без изменений.

tool_choice

string | object

Как модель должна выбирать инструмент. Либо строковый режим, либо объект с именем инструмента.

tools

object[]

Определения инструментов, которые модель может вызвать. Router не сужает таксономию инструментов; допустимые формы см. в справочнике OpenAI Responses API.

top_p

number

Порог нуклеусной выборки. ТОЛЬКО ЧАТ-УРОВЕНЬ, на тех же условиях, что и `temperature`.Диапазон: от `0` до `1`

truncation

string

Стратегия усечения, когда контекст превышает окно модели. Здесь перечисление ДЕЙСТВИТЕЛЬНО проверяется, в отличие от трёх наборов выше, потому что эти два значения составляют полный набор, задокументированный OpenAI, и он не расширялся. Явный `null` по-прежнему принимается на тех же условиях, что и поля выше.Возможные значения: `auto`, `disabled`

usage

object

Конверт использования токенов. Присутствует в этом контракте, потому что операция v1 объявляет его в теле запроса; OpenAI заполняет его в ОТВЕТЕ, поэтому у вызывающей стороны нет причин его отправлять.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/openai/gpt-6.2-sol/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

instructions

string

Вставляет системное (или developer) сообщение первым элементом в контекст модели.При использовании вместе с `previous_response_id` инструкции из предыдущего ответа не переносятся в следующий ответ. Это позволяет легко заменять системные (или developer) сообщения в новых ответах.

max_output_tokens

integer

Верхняя граница количества токенов, которые могут быть сгенерированы для ответа, включая видимые токены вывода и [токены рассуждения](https://platform.openai.com/docs/guides/reasoning).

model

string

Модель, использованная для генерации ответа

temperature

number

по умолчанию:"1"

Управляет случайностью в ответеДиапазон: от `0` до `2`

top_p

number

по умолчанию:"1"

Управляет разнообразием ответа посредством нуклеарной выборкиДиапазон: от `0` до `1`

truncation

string

по умолчанию:"\"disabled\""

Стратегия усечения, используемая для ответа модели.

  * `auto`: Если контекст этого ответа и предыдущих превышает размер контекстного окна модели, модель усечёт ответ, чтобы уложиться в контекстное окно, удалив входные элементы из середины разговора.
  * `disabled` (по умолчанию): Если ответ модели превысит размер контекстного окна для модели, запрос завершится ошибкой 400. Возможные значения: `auto`, `disabled`



previous_response_id

string

Уникальный ID предыдущего ответа модели. Используйте его для создания многоходовых разговоров. Узнать больше о [состоянии разговора](https://platform.openai.com/docs/guides/conversation-state).

reasoning

object

**Только для моделей o-series** Параметры конфигурации для [моделей рассуждения](https://platform.openai.com/docs/guides/reasoning).

reasoning.context

string

Управляет тем, какие элементы рассуждения возвращаются модели в последующих ходах, например `auto`, `current_turn` или `all_turns`.

reasoning.effort

string

по умолчанию:"\"medium\""

**Только для моделей o-series** Ограничивает уровень усилий на рассуждение для [моделей рассуждения](https://platform.openai.com/docs/guides/reasoning). Сейчас поддерживаются значения `low`, `medium` и `high`. Снижение усилий на рассуждение может привести к более быстрым ответам и меньшему количеству токенов, затрачиваемых на рассуждение в ответе.Возможные значения: `low`, `medium`, `high`

reasoning.generate_summary

string

**Устарело:** используйте `summary` вместо этого.Сводка рассуждений, выполненных моделью. Это может быть полезно для отладки и понимания процесса рассуждения модели. Одно из значений: `auto`, `concise` или `detailed`.Возможные значения: `auto`, `concise`, `detailed`

reasoning.mode

string

Режим рассуждения, используемый для ответа.

reasoning.summary

string

Сводка рассуждений, выполненных моделью. Это может быть полезно для отладки и понимания процесса рассуждения модели. Одно из значений: `auto`, `concise` или `detailed`.Возможные значения: `auto`, `concise`, `detailed`

text

object

text.format

object

Объект, задающий формат, который модель должна выводить.Настройка `{ "type": "json_schema" }` включает Structured Outputs, что гарантирует соответствие модели предоставленной вами JSON-схеме. Узнать больше в [руководстве по Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs).Формат по умолчанию: `{ "type": "text" }` без дополнительных параметров.**Не рекомендуется для gpt-4o и более новых моделей:** Установка `{ "type": "json_object" }` включает более старый режим JSON, который гарантирует, что сгенерированное моделью сообщение является корректным JSON. Для моделей, которые его поддерживают, предпочтительнее использовать `json_schema`.

text.verbosity

string

Ограничивает подробность ответа модели. Одно из значений: `low`, `medium` или `high`.

tool_choice

`none`, `auto`, `required` | object

Как модель должна выбирать, какой инструмент (или инструменты) использовать при генерации ответа. См. параметр `tools`, чтобы узнать, как указать, какие инструменты может вызывать модель.

tools

object[]

background

boolean

Выполняется ли ответ модели в фоне.

billing

object

Информация о выставлении счетов за ответ.

billing.payer

string

Сторона, ответственная за оплату ответа.

completed_at

number

Временная метка Unix (в секундах) момента завершения этого ответа. Присутствует только при статусе `completed`.

created_at

number

Временная метка Unix (в секундах) момента создания этого ответа.

error

object

Объект ошибки, возвращаемый, когда модели не удаётся сгенерировать ответ.

error.code

string

обязательно

Код ошибки для ответа. Возможные значения: `server_error`, `rate_limit_exceeded`, `invalid_prompt`, `vector_store_timeout`, `invalid_image`, `invalid_image_format`, `invalid_base64_image`, `invalid_image_url`, `image_too_large`, `image_too_small`, `image_parse_error`, `image_content_policy_violation`, `invalid_image_mode`, `image_file_too_large`, `unsupported_image_media_type`, `empty_image_file`, `failed_to_download_image`, `image_file_not_found`

error.message

string

обязательно

Понятное человеку описание ошибки.

frequency_penalty

number

Штрафует новые токены в зависимости от частоты их появления в уже сгенерированном тексте.

id

string

Уникальный идентификатор этого ответа.

incomplete_details

object

Детали того, почему ответ неполный.

incomplete_details.reason

string

Причина, по которой ответ неполный.Возможные значения: `max_output_tokens`, `content_filter`

max_tool_calls

integer

Максимальное общее число вызовов встроенных инструментов, которые можно обработать в одном ответе.

metadata

object

Набор пар ключ-значение, которые можно прикрепить к ответу.

moderation

object

Результаты модерации входных и выходных данных ответа, если была запрошена модерация завершений.

object

string

Тип объекта этого ресурса. Всегда имеет значение `response`.Возможные значения: `response`

output

object[]

Массив элементов содержимого, сгенерированных моделью.

  * Длина и порядок элементов в массиве `output` зависят от ответа модели.
  * Вместо доступа к первому элементу массива `output` и предположения, что это сообщение `assistant` с содержимым, сгенерированным моделью, можно использовать свойство `output_text`, где оно поддерживается в SDK.



output_text

string

Удобное свойство только для SDK, содержащее агрегированный текстовый вывод из всех элементов `output_text` в массиве `output`, если они присутствуют. Поддерживается в Python и JavaScript SDK.

parallel_tool_calls

boolean

по умолчанию:"true"

Разрешать ли модели выполнять вызовы инструментов параллельно.

presence_penalty

number

Штрафует новые токены в зависимости от того, встречаются ли они в уже сгенерированном тексте.

prompt_cache_key

string

Используется OpenAI для кэширования ответов на похожие запросы, чтобы оптимизировать частоту попаданий в кэш. Заменяет поле `user`.

prompt_cache_retention

string

Политика хранения кэша промптов, например `in_memory` или `24h`.

safety_identifier

string

Стабильный идентификатор, помогающий выявлять пользователей вашего приложения, которые могут нарушать правила использования OpenAI.

service_tier

string

Уровень обработки, используемый для обслуживания запроса, например `auto`, `default`, `flex`, `scale` или `priority`.

status

string

Статус генерации ответа. Одно из значений: `completed`, `failed`, `in_progress`, `cancelled`, `queued` или `incomplete`.Возможные значения: `completed`, `failed`, `in_progress`, `cancelled`, `queued`, `incomplete`

store

boolean

Сохраняется ли ответ для последующего получения через API.

tool_usage

object

Использование токенов и запросов в разбивке по встроенным инструментам.

tool_usage.image_gen

object

Использование токенов инструментом генерации изображений.

tool_usage.image_gen.input_tokens

integer

tool_usage.image_gen.input_tokens_details

object

tool_usage.image_gen.input_tokens_details.image_tokens

integer

tool_usage.image_gen.input_tokens_details.text_tokens

integer

tool_usage.image_gen.output_tokens

integer

tool_usage.image_gen.output_tokens_details

object

tool_usage.image_gen.output_tokens_details.image_tokens

integer

tool_usage.image_gen.output_tokens_details.text_tokens

integer

tool_usage.image_gen.total_tokens

integer

tool_usage.web_search

object

Использование инструмента веб-поиска.

tool_usage.web_search.num_requests

integer

top_logprobs

integer

Максимальное число наиболее вероятных токенов, возвращаемых для каждой позиции токена, каждый со связанной логарифмической вероятностью.

usage

object

Представляет сведения об использовании токенов, включая входные токены, выходные токены, разбивку выходных токенов и общее число использованных токенов.

usage.input_tokens

integer

обязательно

Количество входных токенов.

usage.input_tokens_details

object

обязательно

Подробная разбивка входных токенов.

usage.input_tokens_details.cache_write_tokens

integer

Количество входных токенов, записанных в кэш.

usage.input_tokens_details.cache_write_tokens_details

object

Запись в кэш в разбивке по времени жизни кэша. Два этих значения в сумме дают `cache_write_tokens`.

usage.input_tokens_details.cache_write_tokens_details.ttl_12h_tokens

integer

Количество входных токенов, записанных в кэш со временем жизни 12 часов.

usage.input_tokens_details.cache_write_tokens_details.ttl_30m_tokens

integer

Количество входных токенов, записанных в кэш со временем жизни 30 минут.

usage.input_tokens_details.cached_tokens

integer

обязательно

Количество токенов, полученных из кэша. [Подробнее о кэшировании промптов](https://platform.openai.com/docs/guides/prompt-caching).

usage.output_tokens

integer

обязательно

Количество выходных токенов.

usage.output_tokens_details

object

обязательно

Подробная разбивка выходных токенов.

usage.output_tokens_details.reasoning_tokens

integer

обязательно

Количество токенов рассуждения.

usage.total_tokens

integer

обязательно

Общее количество использованных токенов.

user

string

Устаревший идентификатор конечного пользователя. Заменён на `safety_identifier` и `prompt_cache_key`.

## Примеры

### Входы
    
    
    {
      "input": "Reply with the single word: ok",
      "max_output_tokens": 1024
    }
    

### Выходы
    
    
    {
      "completed_at": 1767225601,
      "created_at": 1767225600,
      "id": "resp_0a1b2c3d4e5f6a7b8c9d0e1f",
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
      "output_text": "ok",
      "status": "completed",
      "usage": {
        "input_tokens": 14,
        "input_tokens_details": {
          "cached_tokens": 0
        },
        "output_tokens": 2,
        "output_tokens_details": {
          "reasoning_tokens": 0
        },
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/openai/gpt-6-2-sol/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/openai/gpt-6-2-sol/code)

[GPT 6.2 Astra](https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-6-2-astra/code)[GPT 6 Astra](https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-6-astra/code)
