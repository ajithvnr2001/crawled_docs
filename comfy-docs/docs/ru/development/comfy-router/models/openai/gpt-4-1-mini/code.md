---
url: https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-4-1-mini/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c GPT 4.1 Mini \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:47.367514+00:00
---

# Использовать GPT 4.1 Mini с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-4-1-mini/code/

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

# Использовать GPT 4.1 Mini с Comfy Router

Копировать страницуКопировать страницу

Вызов openai/gpt-4.1-mini через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `openai/gpt-4.1-mini`, предоставляемой Comfy Router от OpenAI. **Вход:** Текст, Изображение · **Выход:** Текст

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL это тот же вызов по чистому HTTP. **ID модели:** `openai/gpt-4.1-mini` **Эндпоинт:** `POST https://api.comfy.org/v2/models/openai/gpt-4.1-mini`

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
            "openai/gpt-4.1-mini",
            {
                "input": "Reply with the single word: ok",
                "max_output_tokens": 1024,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("openai/gpt-4.1-mini", {
      input: "Reply with the single word: ok",
      max_output_tokens: 1024,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/openai/gpt-4.1-mini \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"max_output_tokens\": 1024}"
    

То же тело, отправленное на `POST https://api.comfy.org/v2/models/openai/gpt-4.1-mini/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "openai/gpt-4.1-mini",
                {
                    "input": "Reply with the single word: ok",
                    "max_output_tokens": 1024,
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("openai/gpt-4.1-mini", {
      input: "Reply with the single word: ok",
      max_output_tokens: 1024,
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/openai/gpt-4.1-mini/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"max_output_tokens\": 1024}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/openai/gpt-4.1-mini/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/openai/gpt-4.1-mini/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

include

string[]

Дополнительные данные, которые нужно включить в ответ модели.

input

string | object[]

обязательно

Текстовые, графические или файловые входные данные для модели, используемые для генерации ответа. Это единственное поле контракта, которое Router не может заполнить самостоятельно, и единственная запись в `required` ниже.

instructions

string

Вставляет системное сообщение (или сообщение разработчика) первым элементом в контекст модели.

max_output_tokens

integer

Верхняя граница числа токенов, генерируемых для ответа, включая видимые токены выходных данных и токены рассуждения. Для reasoning-id этот предел делится с скрытыми токенами рассуждения, поэтому небольшое значение может израсходовать весь бюджет ещё до появления любого видимого текста. Именно поэтому смоук-тесты рассуждения отправляют 1024, тогда как чат-тесты отправляют 16.Диапазон: от `1` до `…`

model

string

Идентификатор модели OpenAI. В Comfy Router это поле НЕОБЯЗАТЕЛЬНО, и Router заполняет его из сегмента пути `{model}`; явный `null` заменяется тем же способом. Отправка значения, не совпадающего с путём, отклоняется.

parallel_tool_calls

boolean

Разрешать ли модели выполнять вызовы инструментов параллельно.

previous_response_id

string

ID предыдущего ответа для многоходовых диалогов.

reasoning

object

ТОЛЬКО ДЛЯ УРОВНЯ РАССУЖДЕНИЯ. Конфигурация для моделей рассуждения, например `{"effort": "medium"}`. Передаётся без изменений; допустимые ключи см. в руководстве OpenAI по рассуждению. Чат-id её игнорирует.

store

boolean

Сохраняет ли OpenAI сгенерированный ответ для последующего получения.

stream

boolean

Объявлено, чтобы вызывающая сторона, отправившая его, не получила отказ, но на этой поверхности поле БЕЗДЕЙСТВУЕТ: Router ПРИВОДИТ его к `false` перед отправкой, поскольку он захватывает ответ провайдера, а не ретранслирует `text/event-stream`, который он не может декодировать, поэтому потоковая генерация была бы оплачена OpenAI и не учтена никем. Ни одна поверхность Comfy не поддерживает поток: вход `POST /proxy/openai/v1/responses` в v1 отклоняет `stream: true` с ответом 400 и никогда не пересылает запрос вышестоящему провайдеру, поэтому опустите поле или отправьте `false` на любой поверхности и читайте завершённый ответ как одно тело JSON.

temperature

number

Температура выборки. ТОЛЬКО ДЛЯ ЧАТ-УРОВНЯ: reasoning-id серии o (`o1`, `o1-pro`, `o3`, `o4-mini`) отклоняют этот параметр в OpenAI. Router не отклоняет его за них, см. примечание этого компонента о том, почему оба уровня используют одну схему, поэтому вызов рассуждения с этим параметром получает ответ в виде собственной ошибки OpenAI.Диапазон: от `0` до `2`

text

object

Конфигурация формата вывода, например `{"format": {"type": "json_schema", ...}}` для Structured Outputs. Передаётся без изменений.

tool_choice

string | object

Как модель должна выбирать используемый инструмент. Либо строковый режим, либо объект, называющий инструмент.

tools

object[]

Определения инструментов, которые модель может вызывать. Router не сужает таксономию инструментов; допустимые формы см. в справочнике OpenAI по Responses API.

top_p

number

Отсечение при нуклеусной выборке. ТОЛЬКО ДЛЯ ЧАТ-УРОВНЯ, на тех же условиях, что и `temperature`.Диапазон: от `0` до `1`

truncation

string

Стратегия усечения, когда контекст превышает окно модели. Перечисление здесь ДЕЙСТВИТЕЛЬНО проверяется, в отличие от трёх словарей выше, потому что эти два значения составляют полный набор, документированный OpenAI, и он не расширялся. Явный `null` по-прежнему принимается на тех же условиях, что и поля выше.Возможные значения: `auto`, `disabled`

usage

object

Оболочка использования токенов. Присутствует в этом контракте, потому что операция v1 объявляет её в теле запроса; OpenAI заполняет её в ОТВЕТЕ, поэтому у вызывающей стороны нет причин её отправлять.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/openai/gpt-4.1-mini/openapi.json`, из того же документа, по которому он проверяет вызов перед тем, как запрос достигнет провайдера.

### Выходы

instructions

string

Вставляет системное сообщение (или сообщение разработчика) в качестве первого элемента в контекст модели.При использовании вместе с `previous_response_id` инструкции из предыдущего ответа не будут перенесены в следующий ответ. Это упрощает замену системных сообщений (или сообщений разработчика) в новых ответах.

max_output_tokens

integer

Верхняя граница числа токенов, которые можно сгенерировать для ответа, включая видимые выходные токены и [токены рассуждений](https://platform.openai.com/docs/guides/reasoning).

model

string

Модель, используемая для генерации ответа

temperature

number

по умолчанию:"1"

Управляет случайностью в ответеДиапазон: от `0` до `2`

top_p

number

по умолчанию:"1"

Управляет разнообразием ответа с помощью ядерной выборкиДиапазон: от `0` до `1`

truncation

string

по умолчанию:"\"disabled\""

Стратегия усечения, используемая для ответа модели.

  * `auto`: если контекст этого и предыдущих ответов превышает размер окна контекста модели, модель усечёт ответ, чтобы вписать его в окно контекста, удалив входные элементы в середине диалога.
  * `disabled` (по умолчанию): если ответ модели превысит размер окна контекста модели, запрос завершится ошибкой 400. Возможные значения: `auto`, `disabled`



previous_response_id

string

Уникальный ID предыдущего ответа модели. Используйте его, чтобы создавать многоходовые диалоги. Узнать больше о [состоянии диалога](https://platform.openai.com/docs/guides/conversation-state).

reasoning

object

**Только для моделей серии o** Параметры конфигурации для [моделей рассуждений](https://platform.openai.com/docs/guides/reasoning).

reasoning.context

string

Управляет тем, какие элементы рассуждений передаются обратно модели в последующих ходах, например `auto`, `current_turn` или `all_turns`.

reasoning.effort

string

по умолчанию:"\"medium\""

**Только для моделей серии o** Ограничивает усилия, затрачиваемые на рассуждения, для [моделей рассуждений](https://platform.openai.com/docs/guides/reasoning). Сейчас поддерживаются значения `low`, `medium` и `high`. Снижение усилий на рассуждения может привести к более быстрым ответам и меньшему числу токенов, используемых на рассуждения в ответе.Возможные значения: `low`, `medium`, `high`

reasoning.generate_summary

string

**Устарело:** используйте `summary` вместо этого.Сводка рассуждений, выполненных моделью. Это может быть полезно для отладки и понимания процесса рассуждений модели. Одно из значений: `auto`, `concise` или `detailed`.Возможные значения: `auto`, `concise`, `detailed`

reasoning.mode

string

Режим рассуждений, используемый для ответа.

reasoning.summary

string

Сводка рассуждений, выполненных моделью. Это может быть полезно для отладки и понимания процесса рассуждений модели. Одно из значений: `auto`, `concise` или `detailed`.Возможные значения: `auto`, `concise`, `detailed`

text

object

text.format

object

Объект, задающий формат, который должна выводить модель.Настройка `{ "type": "json_schema" }` включает Structured Outputs, благодаря чему вывод модели будет соответствовать предоставленной вами схеме JSON. Узнать больше в [руководстве по Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs).Формат по умолчанию: `{ "type": "text" }` без дополнительных параметров.**Не рекомендуется для gpt-4o и более новых моделей:** Установка `{ "type": "json_object" }` включает старый режим JSON, который гарантирует, что сообщение, сгенерированное моделью, будет корректным JSON. Для моделей, которые его поддерживают, предпочтительнее использовать `json_schema`.

text.verbosity

string

Ограничивает подробность ответа модели. Одно из значений: `low`, `medium` или `high`.

tool_choice

`none`, `auto`, `required` | object

Как модель должна выбирать инструмент (или инструменты) для использования при генерации ответа. О том, как указать, какие инструменты может вызывать модель, см. параметр `tools`.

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

Отметка времени Unix (в секундах), когда этот ответ был завершён. Присутствует, только когда статус равен `completed`.

created_at

number

Отметка времени Unix (в секундах), когда этот ответ был создан.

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

Штрафует новые токены в зависимости от того, как часто они уже встречались в тексте.

id

string

Уникальный идентификатор этого ответа.

incomplete_details

object

Детали, объясняющие, почему ответ неполный.

incomplete_details.reason

string

Причина, по которой ответ неполный.Возможные значения: `max_output_tokens`, `content_filter`

max_tool_calls

integer

Максимальное общее количество вызовов встроенных инструментов, которые могут быть обработаны в одном ответе.

metadata

object

Набор пар ключ-значение, которые можно прикрепить к ответу.

moderation

object

Результаты модерации входных и выходных данных ответа, если запрошены модерируемые завершения.

object

string

Тип объекта этого ресурса. Всегда имеет значение `response`.Возможные значения: `response`

output

object[]

Массив элементов содержимого, сгенерированных моделью.

  * Длина и порядок элементов в массиве `output` зависят от ответа модели.
  * Вместо того чтобы обращаться к первому элементу массива `output` и предполагать, что это сообщение `assistant` с содержимым, сгенерированным моделью, можно рассмотреть использование свойства `output_text`, где это поддерживается в SDK.



output_text

string

Удобное свойство, доступное только в SDK, которое содержит объединенный текстовый вывод из всех элементов `output_text` в массиве `output`, если они присутствуют. Поддерживается в Python и JavaScript SDK.

parallel_tool_calls

boolean

по умолчанию:"true"

Разрешать ли модели выполнять вызовы инструментов параллельно.

presence_penalty

number

Штрафует новые токены в зависимости от того, встречались ли они уже в тексте.

prompt_cache_key

string

Используется OpenAI для кэширования ответов на похожие запросы, чтобы оптимизировать частоту попаданий в кэш. Заменяет поле `user`.

prompt_cache_retention

string

Политика хранения для кэша промптов, например `in_memory` или `24h`.

safety_identifier

string

Стабильный идентификатор, который помогает выявлять пользователей вашего приложения, возможно нарушающих правила использования OpenAI.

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

Использование токенов и запросов в разрезе встроенных инструментов.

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

Максимальное количество наиболее вероятных токенов, возвращаемых в каждой позиции токена, каждый с соответствующей логарифмической вероятностью.

usage

object

Представляет сведения об использовании токенов, включая входные токены, выходные токены, разбивку выходных токенов и общее количество использованных токенов.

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

Запись в кэш в разбивке по времени жизни кэша. Два значения в сумме дают `cache_write_tokens`.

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

Устаревший идентификатор конечного пользователя. Заменено на `safety_identifier` и `prompt_cache_key`.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/openai/gpt-4-1-mini/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/openai/gpt-4-1-mini/code)

[MiniMax H3](https://docs.comfy.org/ru/development/comfy-router/models/minimax/minimax-h3/code)[GPT 4.1](https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-4-1/code)
