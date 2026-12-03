---
url: https://docs.comfy.org/ru/development/comfy-router/models/openrouter/images/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:51.169933+00:00
---

# Использовать изображения с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/openrouter/images/code/

## На этой странице

Наверх

  * Настройка запроса
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Выход
  * Перед публикацией



Openrouter

# Использовать изображения с Comfy Router

Копировать страницуКопировать страницу

Вызов openrouter/images через Comfy Router: эндпоинт, форма запроса и ответ, возвращаемый Router.

Копировать страницуКопировать страницу

Справочник по API для `openrouter/images`, предоставляемая Comfy Router от Openrouter. **Вход:** текст, изображение · **Выход:** изображение

## Настройка запроса

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Для Python выполните `pip install comfy-sdk`. Для TypeScript выполните `npm install @comfyorg/sdk`. cURL использует обычный HTTP. **ID модели:** `openrouter/images` **Эндпоинт:** `POST https://api.comfy.org/v2/models/openrouter/images`

У этой модели нет примера запроса, который можно запустить. Соберите тело запроса по документации по входам ниже, затем используйте его вместе с [кратким руководством Router](https://docs.comfy.org/ru/development/comfy-router/quickstart).

## Схема

### Входы

aspect_ratio

string

Соотношение сторон выходного изображения

background

string

Режим фона

input_references

object[]

Референсные изображения для генерации изображение в изображение, в виде data URL или HTTP(S) URL

input_references[].image_url

object

обязательно

input_references[].image_url.detail

string

Уровень детализации изображения для vision-моделейВозможные значения: `auto`, `low`, `high`

input_references[].image_url.url

string

обязательно

URL изображения (поддерживаются data: URL)

input_references[].type

string

обязательно

Тип части содержимого, всегда image_url

model

string

Модель генерации изображений, задаваемая идентификатором модели OpenRouter, например `microsoft/mai-image-2.6` или `microsoft/mai-image-2.6-flash`.

n

integer

Количество изображений для генерации

output_compression

integer

Уровень сжатия для вывода в webp/jpeg

output_format

string

Формат выходного изображения

prompt

string

обязательно

Текстовое описание желаемого изображения

provider

object

Если доступно несколько провайдеров моделей, можно указать предпочтения маршрутизации.

provider.allow_fallbacks

boolean

Разрешать ли резервным провайдерам обслуживать запросы

  * true: (по умолчанию) когда основной провайдер (или ваши пользовательские провайдеры в «order») недоступен, используется следующий лучший провайдер.
  * false: использовать только основной или пользовательский провайдер и возвращать ошибку вышестоящего сервиса, если он недоступен.



provider.data_collection

`deny`, `allow`

Настройка сбора данных. Если ни один доступный провайдер моделей не соответствует требованию, ваш запрос вернёт ошибку.

  * allow: (по умолчанию) разрешить провайдеров, которые хранят данные пользователя не временно и могут обучаться на них
  * deny: использовать только провайдеров, которые не собирают данные пользователя.



provider.enforce_distillable_text

boolean

Ограничивать ли маршрутизацию только моделями, которые разрешают дистилляцию текста. При значении true используются только модели, в которых автор разрешил дистилляцию.

provider.ignore

`AkashML`, `AI21`, `AionLabs`, `Alibaba`, `Ambient`, `Baidu`, `Amazon Bedrock`, `Amazon Nova`, `Anthropic`, `Arcee AI`, `AtlasCloud`, `Avian`, `Azure`, `BaseTen`, `BytePlus`, `Black Forest Labs`, `Cerebras`, `Chutes`, `Cirrascale`, `Clarifai`, `Cloudflare`, `Cohere`, `Crucible`, `Crusoe`, `DeepInfra`, `DeepSeek`, `DekaLLM`, `Featherless`, `Fireworks`, `Friendli`, `GMICloud`, `Google`, `Google AI Studio`, `Groq`, `Hyperbolic`, `Inception`, `Inceptron`, `InferenceNet`, `Ionstream`, `Infermatic`, `Io Net`, `Inflection`, `Liquid`, `Mara`, `Mancer 2`, `Minimax`, `ModelRun`, `Mistral`, `Modular`, `Moonshot AI`, `Morph`, `NCompass`, `Nebius`, `Nex AGI`, `NextBit`, `Novita`, `Nvidia`, `OpenAI`, `OpenInference`, `Parasail`, `Poolside`, `Perceptron`, `Perplexity`, `Phala`, `Recraft`, `Reka`, `Relace`, `SambaNova`, `Seed`, `SiliconFlow`, `Sourceful`, `StepFun`, `Stealth`, `StreamLake`, `Switchpoint`, `Together`, `Upstage`, `Venice`, `WandB`, `Xiaomi`, `xAI`, `Z.AI`, `FakeProvider` | string[]

Список слагов провайдеров, которые нужно игнорировать. Если он указан, список объединяется с настройками игнорируемых провайдеров на уровне аккаунта для этого запроса.

provider.max_price

object

Объект, задающий максимальную цену, которую вы готовы заплатить за этот запрос. Цена в USD за миллион токенов, для промпта и завершения.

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

Список слагов провайдеров, которые нужно разрешить. Если он указан, список объединяется с настройками разрешённых провайдеров на уровне аккаунта для этого запроса.

provider.order

`AkashML`, `AI21`, `AionLabs`, `Alibaba`, `Ambient`, `Baidu`, `Amazon Bedrock`, `Amazon Nova`, `Anthropic`, `Arcee AI`, `AtlasCloud`, `Avian`, `Azure`, `BaseTen`, `BytePlus`, `Black Forest Labs`, `Cerebras`, `Chutes`, `Cirrascale`, `Clarifai`, `Cloudflare`, `Cohere`, `Crucible`, `Crusoe`, `DeepInfra`, `DeepSeek`, `DekaLLM`, `Featherless`, `Fireworks`, `Friendli`, `GMICloud`, `Google`, `Google AI Studio`, `Groq`, `Hyperbolic`, `Inception`, `Inceptron`, `InferenceNet`, `Ionstream`, `Infermatic`, `Io Net`, `Inflection`, `Liquid`, `Mara`, `Mancer 2`, `Minimax`, `ModelRun`, `Mistral`, `Modular`, `Moonshot AI`, `Morph`, `NCompass`, `Nebius`, `Nex AGI`, `NextBit`, `Novita`, `Nvidia`, `OpenAI`, `OpenInference`, `Parasail`, `Poolside`, `Perceptron`, `Perplexity`, `Phala`, `Recraft`, `Reka`, `Relace`, `SambaNova`, `Seed`, `SiliconFlow`, `Sourceful`, `StepFun`, `Stealth`, `StreamLake`, `Switchpoint`, `Together`, `Upstage`, `Venice`, `WandB`, `Xiaomi`, `xAI`, `Z.AI`, `FakeProvider` | string[]

Упорядоченный список слагов провайдеров. Роутер попытается использовать первого провайдера из подмножества этого списка, который поддерживает запрошенную модель, и переключится на следующего, если он недоступен. Если доступных провайдеров нет, запрос завершится с сообщением об ошибке.

provider.preferred_max_latency

number | object

Предпочитаемая максимальная задержка (в секундах). Может быть числом (применяется к p50) или объектом с порогами по перцентилям. Эндпоинты выше порога (порогов) всё ещё могут использоваться, но получают пониженный приоритет при маршрутизации. При использовании резервных моделей это может привести к тому, что вместо основной модели будет выбрана резервная, если она соответствует порогу.

provider.preferred_min_throughput

number | object

Предпочитаемая минимальная пропускная способность (в токенах в секунду). Может быть числом (применяется к p50) или объектом с порогами по перцентилям. Эндпоинты ниже порога (порогов) всё ещё могут использоваться, но получают пониженный приоритет при маршрутизации. При использовании резервных моделей это может привести к тому, что вместо основной модели будет выбрана резервная, если она соответствует порогу.

provider.quantizations

`int4`, `int8`, `fp4`, `fp6`, `fp8`, `fp16`, `bf16`, `fp32`, `unknown`[]

Список уровней квантования для фильтрации провайдеров.

provider.require_parameters

boolean

Фильтровать ли провайдеров, оставляя только тех, которые поддерживают указанные вами параметры. Если этот параметр опущен или установлен в false, провайдеры получат только те параметры, которые они поддерживают, а остальные проигнорируют.

provider.sort

`price`, `throughput`, `latency`, `exacto` | object

Стратегия сортировки для этого запроса, если «order» не указан. Если она задана, балансировка нагрузки не выполняется.

provider.zdr

boolean

Ограничивать ли маршрутизацию только эндпоинтами ZDR (Zero Data Retention). Если указано true, используются только эндпоинты, которые не сохраняют промпты.

quality

string

Пресет качества вывода

resolution

string

Пресет разрешения вывода

seed

integer

Сид для детерминированной генерации

size

string

Размер выходного изображения

stream

boolean

Включить SSE-стриминг для частичных изображений. Маршрут `/proxy/` отклоняет `stream: true` с ошибкой 400. Comfy Router устанавливает его в false и обслуживает запрос.

user

string

Стабильный идентификатор конечного пользователя

Сгенерировано из схемы, которую роутер предоставляет по адресу `GET /v2/models/openrouter/images/openapi.json`, того же документа, по которому он проверяет вызов перед тем, как запрос дойдёт до провайдера.

### Выходы

created

integer

Временная метка Unix создания

data

object[]

Сгенерированные изображения

data[].b64_json

string

Данные изображения в кодировке Base64. Когда ответ больше 1,048,576 байт, Comfy Router возвращает вместо него `url`. Изображение остаётся здесь, если ответ не больше этого размера или если его загрузка в хранилище Comfy не удалась.

data[].media_type

string

MIME-тип изображения

data[].url

string

Подписанный URL изображения, размещённого в Comfy, возвращается вместо `b64_json`, когда ответ больше 1,048,576 байт. Comfy Router запрашивает его всегда; маршрут `/proxy/` запрашивает его только когда запрос отправляет `Comfy-Asset-Format: url`. Рабочее пространство с нулевым хранением данных никогда его не получает: его изображения остаются в `b64_json`. URL истекает через 24 часа после вызова.

usage

object

Использование при генерации изображений

usage.completion_tokens

integer

Сгенерированные токены

usage.cost

number

Полная стоимость запроса в USDФормат: `double`

usage.prompt_tokens

integer

Токены, использованные для входа

usage.total_tokens

integer

Всего токенов для запроса

## Примеры

### Выход
    
    
    {
      "created": 1767225600,
      "data": [
        {
          "media_type": "image/png",
          "url": "https://storage.googleapis.com/example-bucket/openrouter-images/example.png"
        }
      ],
      "usage": {
        "completion_tokens": 1024,
        "cost": 0.03,
        "prompt_tokens": 12,
        "total_tokens": 1036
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/openrouter/images/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/openrouter/images/code)

[Chat Completions](https://docs.comfy.org/ru/development/comfy-router/models/openrouter/chat-completions/code)[Pika 2.5 Image To Video](https://docs.comfy.org/ru/development/comfy-router/models/pika/pika-2-5-image-to-video/code)
