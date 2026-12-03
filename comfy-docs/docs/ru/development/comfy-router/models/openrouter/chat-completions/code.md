---
url: https://docs.comfy.org/ru/development/comfy-router/models/openrouter/chat-completions/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Chat Completions \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:50.989381+00:00
---

# Использовать Chat Completions с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/openrouter/chat-completions/code/

## На этой странице

Наверх

  * Настройка запроса
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Выходы
  * Перед публикацией



Openrouter

# Использовать Chat Completions с Comfy Router

Копировать страницуКопировать страницу

Вызов openrouter/chat-completions через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `openrouter/chat-completions`, который предоставляет Comfy Router от Openrouter. **Вход:** текст, изображение · **Выход:** текст

## Настройка запроса

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Для Python выполните `pip install comfy-sdk`. Для TypeScript выполните `npm install @comfyorg/sdk`. В cURL используется обычный HTTP. **ID модели:** `openrouter/chat-completions` **Эндпоинт:** `POST https://api.comfy.org/v2/models/openrouter/chat-completions`

Для этой модели нет готового примера запроса. Соберите тело запроса по документации входов ниже, а затем используйте его вместе с [кратким руководством по Router](https://docs.comfy.org/ru/development/comfy-router/quickstart).

## Схема

### Входы

cache_control

object

Включает автоматическое кэширование промпта. Если задано на верхнем уровне, система автоматически расставляет точки разрыва кэша на последнем кэшируемом блоке запроса. Сейчас поддерживается для моделей Anthropic Claude.

cache_control.ttl

string

Возможные значения: `5m`, `1h`

cache_control.type

string

обязательно

Возможные значения: `ephemeral`

debug

object

Параметры отладки для проверки преобразований запроса (только в потоковом режиме)

debug.echo_upstream_body

boolean

Если true, в отладочный чанк в начале потока включается преобразованное тело запроса к вышестоящему провайдеру. Работает только в потоковом режиме.

frequency_penalty

number

Штраф за частоту (-2.0 до 2.0)Формат: `double`

image_config

object | string | number | object[]

logit_bias

object

Корректировки logit bias для токенов

logprobs

boolean

Возвращать логарифмические вероятности

max_completion_tokens

integer

Максимальное число токенов в ответе

max_tokens

integer

Максимальное число токенов (устаревший параметр, используйте max_completion_tokens). Примечание: некоторые провайдеры требуют минимум 16.

messages

object[]

обязательно

Список сообщений беседы

metadata

object

Пары ключ-значение для дополнительной информации об объекте (максимум 16 пар, ключи до 64 символов, значения до 512 символов)

modalities

`text`, `image`, `audio`[]

Модальности вывода для ответа. Поддерживаемые значения: “text”, “image” и “audio”.

model

string

Модель, используемая для генерации ответа

models

string[]

Модели, используемые для генерации ответа

parallel_tool_calls

boolean

Включать ли параллельный вызов функций при использовании инструментов. Если true, модель может сгенерировать несколько вызовов инструментов в одном ответе.

plugins

object[]

Плагины, которые вы хотите включить для этого запроса, вместе с их настройками.

presence_penalty

number

Штраф за присутствие (-2.0 до 2.0)Формат: `double`

provider

object

Если доступно несколько провайдеров моделей, можно указать предпочтения по маршрутизации.

provider.allow_fallbacks

boolean

Разрешать ли резервным провайдерам обслуживать запросы

  * true: (по умолчанию) когда основной провайдер (или ваши пользовательские провайдеры в “order”) недоступен, используется следующий лучший провайдер.
  * false: использовать только основной или пользовательский провайдер; если он недоступен, возвращается ошибка вышестоящего провайдера.



provider.data_collection

`deny`, `allow`

Настройка сбора данных. Если ни один доступный провайдер моделей не отвечает требованию, запрос вернёт ошибку.

  * allow: (по умолчанию) разрешить провайдеров, которые нетранзиентно хранят данные пользователей и могут обучаться на них
  * deny: использовать только провайдеров, которые не собирают данные пользователей.



provider.enforce_distillable_text

boolean

Ограничивать ли маршрутизацию только моделями, допускающими дистилляцию текста. Если true, будут использоваться только модели, автор которых разрешил дистилляцию.

provider.ignore

`AkashML`, `AI21`, `AionLabs`, `Alibaba`, `Ambient`, `Baidu`, `Amazon Bedrock`, `Amazon Nova`, `Anthropic`, `Arcee AI`, `AtlasCloud`, `Avian`, `Azure`, `BaseTen`, `BytePlus`, `Black Forest Labs`, `Cerebras`, `Chutes`, `Cirrascale`, `Clarifai`, `Cloudflare`, `Cohere`, `Crucible`, `Crusoe`, `DeepInfra`, `DeepSeek`, `DekaLLM`, `Featherless`, `Fireworks`, `Friendli`, `GMICloud`, `Google`, `Google AI Studio`, `Groq`, `Hyperbolic`, `Inception`, `Inceptron`, `InferenceNet`, `Ionstream`, `Infermatic`, `Io Net`, `Inflection`, `Liquid`, `Mara`, `Mancer 2`, `Minimax`, `ModelRun`, `Mistral`, `Modular`, `Moonshot AI`, `Morph`, `NCompass`, `Nebius`, `Nex AGI`, `NextBit`, `Novita`, `Nvidia`, `OpenAI`, `OpenInference`, `Parasail`, `Poolside`, `Perceptron`, `Perplexity`, `Phala`, `Recraft`, `Reka`, `Relace`, `SambaNova`, `Seed`, `SiliconFlow`, `Sourceful`, `StepFun`, `Stealth`, `StreamLake`, `Switchpoint`, `Together`, `Upstage`, `Venice`, `WandB`, `Xiaomi`, `xAI`, `Z.AI`, `FakeProvider` | string[]

Список слагов провайдеров, которые нужно игнорировать. Если он указан, список объединяется с настройками игнорируемых провайдеров вашего аккаунта для этого запроса.

provider.max_price

object

Объект, задающий максимальную цену, которую вы готовы заплатить за этот запрос. Цена в USD за миллион токенов, для промпта и ответа.

provider.max_price.audio

string

Цена за миллион токенов промпта

provider.max_price.completion

string

Цена за миллион токенов промпта

provider.max_price.image

string

Цена за миллион токенов промпта

provider.max_price.prompt

string

Цена за миллион токенов промпта

provider.max_price.request

string

Цена за миллион токенов промпта

provider.only

`AkashML`, `AI21`, `AionLabs`, `Alibaba`, `Ambient`, `Baidu`, `Amazon Bedrock`, `Amazon Nova`, `Anthropic`, `Arcee AI`, `AtlasCloud`, `Avian`, `Azure`, `BaseTen`, `BytePlus`, `Black Forest Labs`, `Cerebras`, `Chutes`, `Cirrascale`, `Clarifai`, `Cloudflare`, `Cohere`, `Crucible`, `Crusoe`, `DeepInfra`, `DeepSeek`, `DekaLLM`, `Featherless`, `Fireworks`, `Friendli`, `GMICloud`, `Google`, `Google AI Studio`, `Groq`, `Hyperbolic`, `Inception`, `Inceptron`, `InferenceNet`, `Ionstream`, `Infermatic`, `Io Net`, `Inflection`, `Liquid`, `Mara`, `Mancer 2`, `Minimax`, `ModelRun`, `Mistral`, `Modular`, `Moonshot AI`, `Morph`, `NCompass`, `Nebius`, `Nex AGI`, `NextBit`, `Novita`, `Nvidia`, `OpenAI`, `OpenInference`, `Parasail`, `Poolside`, `Perceptron`, `Perplexity`, `Phala`, `Recraft`, `Reka`, `Relace`, `SambaNova`, `Seed`, `SiliconFlow`, `Sourceful`, `StepFun`, `Stealth`, `StreamLake`, `Switchpoint`, `Together`, `Upstage`, `Venice`, `WandB`, `Xiaomi`, `xAI`, `Z.AI`, `FakeProvider` | string[]

Список разрешённых slug провайдеров. Если он указан, то объединяется с настройками разрешённых провайдеров вашей учётной записи для этого запроса.

provider.order

`AkashML`, `AI21`, `AionLabs`, `Alibaba`, `Ambient`, `Baidu`, `Amazon Bedrock`, `Amazon Nova`, `Anthropic`, `Arcee AI`, `AtlasCloud`, `Avian`, `Azure`, `BaseTen`, `BytePlus`, `Black Forest Labs`, `Cerebras`, `Chutes`, `Cirrascale`, `Clarifai`, `Cloudflare`, `Cohere`, `Crucible`, `Crusoe`, `DeepInfra`, `DeepSeek`, `DekaLLM`, `Featherless`, `Fireworks`, `Friendli`, `GMICloud`, `Google`, `Google AI Studio`, `Groq`, `Hyperbolic`, `Inception`, `Inceptron`, `InferenceNet`, `Ionstream`, `Infermatic`, `Io Net`, `Inflection`, `Liquid`, `Mara`, `Mancer 2`, `Minimax`, `ModelRun`, `Mistral`, `Modular`, `Moonshot AI`, `Morph`, `NCompass`, `Nebius`, `Nex AGI`, `NextBit`, `Novita`, `Nvidia`, `OpenAI`, `OpenInference`, `Parasail`, `Poolside`, `Perceptron`, `Perplexity`, `Phala`, `Recraft`, `Reka`, `Relace`, `SambaNova`, `Seed`, `SiliconFlow`, `Sourceful`, `StepFun`, `Stealth`, `StreamLake`, `Switchpoint`, `Together`, `Upstage`, `Venice`, `WandB`, `Xiaomi`, `xAI`, `Z.AI`, `FakeProvider` | string[]

Упорядоченный список slug провайдеров. Маршрутизатор попытается использовать первого провайдера из этого списка, который поддерживает запрошенную модель, а если он недоступен, переключится на следующего. Если доступных провайдеров нет, запрос завершится сообщением об ошибке.

provider.preferred_max_latency

number | object

Предпочтительная максимальная задержка (в секундах). Может быть числом (применяется к p50) или объектом с порогами по перцентилям. Эндпоинты выше порога по-прежнему могут использоваться, но получают более низкий приоритет при маршрутизации. При использовании резервных моделей это может привести к выбору резервной модели вместо основной, если она соответствует порогу.

provider.preferred_min_throughput

number | object

Предпочтительная минимальная пропускная способность (в токенах в секунду). Может быть числом (применяется к p50) или объектом с порогами по перцентилям. Эндпоинты ниже порога по-прежнему могут использоваться, но получают более низкий приоритет при маршрутизации. При использовании резервных моделей это может привести к выбору резервной модели вместо основной, если она соответствует порогу.

provider.quantizations

`int4`, `int8`, `fp4`, `fp6`, `fp8`, `fp16`, `bf16`, `fp32`, `unknown`[]

Список уровней квантизации для фильтрации провайдеров.

provider.require_parameters

boolean

Фильтровать ли провайдеров, оставляя только тех, которые поддерживают указанные вами параметры. Если этот параметр не указан или равен false, провайдеры получат только те параметры, которые поддерживают, а остальные будут проигнорированы.

provider.sort

`price`, `throughput`, `latency`, `exacto` | object

Стратегия сортировки для этого запроса, если не указан «order». Если она задана, балансировка нагрузки не выполняется.

provider.zdr

boolean

Ограничивать ли маршрутизацию только эндпоинтами ZDR (Zero Data Retention). Если true, используются только эндпоинты, которые не сохраняют промпты.

reasoning

object

Параметры конфигурации для моделей рассуждений

reasoning.effort

`xhigh`, `high`, `medium`, `low`, `minimal`, `none`

Ограничивает усилия на рассуждения для моделей рассуждений

reasoning.summary

string

Возможные значения: `auto`, `concise`, `detailed`

response_format

object

Конфигурация формата ответа

route

object

Любой тип

seed

integer

Случайное зерно для детерминированных результатов

service_tier

`auto`, `default`, `flex`, `priority`, `scale`

Уровень обслуживания, используемый для обработки этого запроса.

session_id

string

Уникальный идентификатор для группировки связанных запросов (например, разговора или рабочего процесса агента) в целях наблюдаемости. Если он указан и в теле запроса, и в заголовке x-session-id, приоритет имеет значение из тела. Максимум 256 символов.

stop

string | string[] | object

Стоп-последовательности (до 4)

stop_server_tools_when

object[]

Условия остановки для цикла агента серверных инструментов. Срабатывание любого условия останавливает цикл (логика ИЛИ). Если задано, переопределяет `max_tool_calls`.

stream

boolean

по умолчанию:"false"

Учитывается в Comfy Router, когда для этой модели включён stream-direct; тогда ответ приходит как собственный `text/event-stream` OpenRouter с чанками chat-completion, а `usage` (включая `cost`) приходит в последнем чанке. Иначе сбрасывается в false. Отклоняется с 400 на POST /proxy/openrouter/api/v1/chat/completions.

stream_options

object

Параметры потоковой передачи

stream_options.include_usage

boolean

Устаревшее: это поле не имеет эффекта. Полные сведения об использовании включаются всегда.

temperature

number

Температура выборки (0-2)Формат: `double`

tool_choice

`none` | `auto` | `required` | object

Настройка выбора инструмента

tools

object[]

Доступные инструменты для вызова функций

top_logprobs

integer

Количество возвращаемых верхних логарифмических вероятностей (0-20)

top_p

number

Параметр нуклеусной выборки (0-1)Формат: `double`

trace

object

Метаданные для наблюдаемости и трассировки. Известные ключи (trace_id, trace_name, span_name, generation_name, parent_span_id) обрабатываются особым образом. Дополнительные ключи передаются как пользовательские метаданные в настроенные получатели широковещательной рассылки.

trace.generation_name

string

trace.parent_span_id

string

trace.span_name

string

trace.trace_id

string

trace.trace_name

string

user

string

Уникальный идентификатор пользователя

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/openrouter/chat-completions/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос достигнет провайдера.

### Выходы

choices

object[]

обязательно

Список вариантов завершения

choices[].finish_reason

string

обязательно

Возможные значения: `tool_calls`, `stop`, `length`, `content_filter`, `error`

choices[].index

integer

обязательно

Индекс варианта

choices[].logprobs

object

Логарифмические вероятности для завершения

choices[].logprobs.content

object[]

обязательно

Логарифмические вероятности для токенов содержимого

choices[].logprobs.content[].bytes

integer[]

обязательно

Байты токена в кодировке UTF-8

choices[].logprobs.content[].logprob

number

обязательно

Логарифмическая вероятность токенаФормат: `double`

choices[].logprobs.content[].token

string

обязательно

Токен

choices[].logprobs.content[].top_logprobs

object[]

обязательно

Основные альтернативные токены с вероятностями

choices[].logprobs.content[].top_logprobs[].bytes

integer[]

обязательно

choices[].logprobs.content[].top_logprobs[].logprob

number

обязательно

Формат: `double`

choices[].logprobs.content[].top_logprobs[].token

string

обязательно

choices[].logprobs.refusal

object[]

Логарифмические вероятности для токенов отказа

choices[].logprobs.refusal[].bytes

integer[]

обязательно

Байты токена в кодировке UTF-8

choices[].logprobs.refusal[].logprob

number

обязательно

Логарифмическая вероятность токенаФормат: `double`

choices[].logprobs.refusal[].token

string

обязательно

Токен

choices[].logprobs.refusal[].top_logprobs

object[]

обязательно

Основные альтернативные токены с вероятностями

choices[].logprobs.refusal[].top_logprobs[].bytes

integer[]

обязательно

choices[].logprobs.refusal[].top_logprobs[].logprob

number

обязательно

Формат: `double`

choices[].logprobs.refusal[].top_logprobs[].token

string

обязательно

choices[].message

object

обязательно

Сообщение ассистента для запросов и ответов

choices[].message.audio

object

Данные или ссылка на аудиовыход

choices[].message.audio.data

string

Аудиоданные в кодировке Base64

choices[].message.audio.expires_at

integer

Временная метка истечения срока действия аудио

choices[].message.audio.id

string

Идентификатор аудиовыхода

choices[].message.audio.transcript

string

Транскрипт аудио

choices[].message.content

string | object[] | object

Содержимое сообщения ассистента

choices[].message.images

object[]

Сгенерированные изображения от моделей генерации изображений

choices[].message.images[].image_url

object

обязательно

choices[].message.images[].image_url.url

string

обязательно

URL или данные сгенерированного изображения в кодировке base64

choices[].message.name

string

Необязательное имя для ассистента

choices[].message.reasoning

string

Результат рассуждения

choices[].message.reasoning_details

object[]

Детали рассуждения для моделей с расширенным мышлением

choices[].message.refusal

string

Сообщение об отказе, если в содержимом было отказано

choices[].message.tool_calls

object[]

Вызовы инструментов, выполненные ассистентом

choices[].message.tool_calls[].function

object

обязательно

choices[].message.tool_calls[].function.arguments

string

обязательно

Аргументы функции в виде строки JSON

choices[].message.tool_calls[].function.name

string

обязательно

Имя вызываемой функции

choices[].message.tool_calls[].id

string

обязательно

Идентификатор вызова инструмента

choices[].message.tool_calls[].type

string

обязательно

Возможные значения: `function`

created

integer

обязательно

Временная метка создания в формате Unix

id

string

обязательно

Уникальный идентификатор завершения

model

string

обязательно

Модель, использованная для завершения

object

string

обязательно

Возможные значения: `chat.completion`

openrouter_metadata

object

openrouter_metadata.attempt

integer

обязательно

openrouter_metadata.attempts

object[]

openrouter_metadata.attempts[].model

string

обязательно

openrouter_metadata.attempts[].provider

string

обязательно

openrouter_metadata.attempts[].status

integer

обязательно

openrouter_metadata.endpoints

object

обязательно

openrouter_metadata.endpoints.available

object[]

обязательно

openrouter_metadata.endpoints.available[].model

string

обязательно

openrouter_metadata.endpoints.available[].provider

string

обязательно

openrouter_metadata.endpoints.available[].selected

boolean

обязательно

openrouter_metadata.endpoints.total

integer

обязательно

openrouter_metadata.is_byok

boolean

обязательно

openrouter_metadata.params

object

openrouter_metadata.params.quality_floor

number

Формат: `double`

openrouter_metadata.params.throughput_floor

number

Формат: `double`

openrouter_metadata.params.version_group

string

openrouter_metadata.pipeline

object[]

openrouter_metadata.pipeline[].cost_usd

number

Формат: `double`

openrouter_metadata.pipeline[].data

object

openrouter_metadata.pipeline[].guardrail_id

string

openrouter_metadata.pipeline[].guardrail_scope

string

openrouter_metadata.pipeline[].name

string

обязательно

openrouter_metadata.pipeline[].summary

string

openrouter_metadata.pipeline[].type

string

обязательно

Категориальный тип этапа pipeline. Несколько плагинов могут совместно использовать один тип (например, все плагины уровня guardrail выдают `guardrail`); поле `name` позволяет определить, какой плагин его выдал.Возможные значения: `guardrail`, `plugin`, `server_tools`, `response_healing`, `context_compression`

openrouter_metadata.region

string

обязательно

openrouter_metadata.requested

string

обязательно

openrouter_metadata.strategy

string

обязательно

Возможные значения: `direct`, `auto`, `free`, `latest`, `alias`, `fallback`, `pareto`, `bodybuilder`, `fusion`

openrouter_metadata.summary

string

обязательно

service_tier

string

Уровень обслуживания, используемый вышестоящим провайдером для этого запроса

system_fingerprint

string

обязательно

Системный отпечаток

usage

object

Статистика использования токенов

usage.completion_tokens

integer

обязательно

Количество токенов в сгенерированном ответе

usage.completion_tokens_details

object

Детальная статистика использования токенов в ответе

usage.cost

number

Стоимость генерации ответаФормат: `double`

usage.cost_details

object

Разбивка затрат на вывод вышестоящего провайдера

usage.cost_details.upstream_inference_completions_cost

number

обязательно

Формат: `double`

usage.cost_details.upstream_inference_cost

number

Формат: `double`

usage.cost_details.upstream_inference_prompt_cost

number

обязательно

Формат: `double`

usage.is_byok

boolean

Был ли запрос выполнен с использованием конфигурации Bring Your Own Key

usage.prompt_tokens

integer

обязательно

Количество токенов в промпте

usage.prompt_tokens_details

object

Детальная статистика использования токенов промпта

usage.total_tokens

integer

обязательно

Общее количество токенов

## Примеры

### Выходы
    
    
    {
      "choices": [
        {
          "finish_reason": "stop",
          "index": 0,
          "message": {
            "content": "ok"
          }
        }
      ],
      "created": 1750000000,
      "id": "gen-0000000000-examplecompletion",
      "model": "anthropic/claude-sonnet-4.5",
      "object": "chat.completion",
      "system_fingerprint": null,
      "usage": {
        "completion_tokens": 128,
        "cost": 0.00123,
        "prompt_tokens": 42,
        "total_tokens": 170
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/openrouter/chat-completions/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/openrouter/chat-completions/code)

[o3](https://docs.comfy.org/ru/development/comfy-router/models/openai/o3/code)[Изображения](https://docs.comfy.org/ru/development/comfy-router/models/openrouter/images/code)
