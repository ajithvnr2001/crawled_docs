---
url: https://docs.comfy.org/ru/development/comfy-router/models/meta/muse-image-2-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Muse Image 2.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:52.356198+00:00
---

# Использовать Muse Image 2.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meta/muse-image-2-0/code/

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



Meta

# Использовать Muse Image 2.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов meta/muse-image-2.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `meta/muse-image-2.0`, предоставляемой Comfy Router от Meta. **Вход:** Текст, Изображение · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `meta/muse-image-2.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meta/muse-image-2.0`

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
            "meta/muse-image-2.0",
            {
                "n": 1,
                "prompt": "A red fox sitting in fresh snow, soft morning light",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("meta/muse-image-2.0", {
      n: 1,
      prompt: "A red fox sitting in fresh snow, soft morning light",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meta/muse-image-2.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A red fox sitting in fresh snow, soft morning light\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/meta/muse-image-2.0/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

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
                "meta/muse-image-2.0",
                {
                    "n": 1,
                    "prompt": "A red fox sitting in fresh snow, soft morning light",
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
    const handle = await comfy.models.submit("meta/muse-image-2.0", {
      n: 1,
      prompt: "A red fox sitting in fresh snow, soft morning light",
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
    curl https://api.comfy.org/v2/models/meta/muse-image-2.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A red fox sitting in fresh snow, soft morning light\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meta/muse-image-2.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meta/muse-image-2.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

model

string

ID модели: muse-image-1.0 или muse-image-2.0. В маршруте Comfy Router он берется из пути и может быть опущен; Comfy Router обслуживает только muse-image-2.0

moderation

string

Уровень модерации конвейера безопасности: auto, low или none. Для none требуется доступ на уровне приложения

n

integer

по умолчанию:"1"

Количество генерируемых изображений. Диапазон 1-10, по умолчанию 1Диапазон: `1`–`10`

output_format

string

Запрашиваемый тип файла для сгенерированных изображений: png, jpeg или webp. По умолчанию webp

prompt

string

обязательно

Текстовое описание генерируемых изображений

reasoning_strength

string

Объем рассуждений, который генератор изображений выполняет перед созданием изображения: low или high. По умолчанию high

response_format

string

Формат возвращаемых изображений: url или b64_json. По умолчанию b64_json. muse-image-2.0 принимает только b64_json

size

string

Запрашиваемая форма изображения в виде width x height (например, 1024x1024). Значение задает только соотношение сторон; изображение создается в собственном фиксированном выходном разрешении генератора

tool_enablement

object

Настройки отдельных инструментов для планировщика генератора изображений. Опустите, чтобы сохранить значение по умолчанию (доступны все инструменты)

tool_enablement.enable_image_search

boolean

Может ли генератор изображений искать визуальные референсы в интернете. false отключает это

tool_enablement.enable_shell

boolean

Может ли генератор изображений выполнять код для построения макетов и диаграмм. false отключает это

tool_enablement.enable_web_search

boolean

Может ли генератор изображений искать факты в интернете. false отключает это

user

string

Стабильный идентификатор конечного пользователя, помогающий выявлять злоупотребления и противодействовать им

images

object[]

Изображения для редактирования. Каждый элемент содержит image_url: URL или base64 data URL входного изображения. Опустите для генерации

images[].image_url

string

URL или base64 data URL входного изображения

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/meta/muse-image-2.0/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

background

string

Настройка фона сгенерированных изображений. Всегда opaque

created

integer

обязательно

Unix-метка времени (в секундах) создания изображений

data

object[]

обязательно

Массив сгенерированных изображений, по одному элементу на изображение

data[].b64_json

string

Данные изображения в кодировке Base64. Возвращаются, когда response_format равен b64_json

data[].revised_prompt

string

Измененный промпт, использованный для изображения

data[].url

string

Временный подписанный URL сгенерированного изображения. Возвращается, когда response_format равен url

output_format

string

Тип файла сгенерированных изображений

usage

object

Использование токенов запросом, приводится только для справки

usage.input_tokens

integer

Количество входных токенов

usage.input_tokens_details

object

Разбивка входных токенов по модальностям

usage.input_tokens_details.image_tokens

integer

Количество токенов изображений во входных данных

usage.input_tokens_details.text_tokens

integer

Количество текстовых токенов во входных данных

usage.output_tokens

integer

Количество выходных токенов

usage.total_tokens

integer

Всего токенов

## Примеры

### Входы
    
    
    {
      "n": 1,
      "prompt": "A red fox sitting in fresh snow, soft morning light"
    }
    

### Выходы
    
    
    {
      "created": 1797465600,
      "data": [
        {
          "b64_json": "UklGRiQAAABXRUJQVlA4IBgAAAAwAQCdASoBAAEAAwA0JaQAA3AA/vuUAAA="
        }
      ],
      "output_format": "webp"
    }
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meta/muse-image-2-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meta/muse-image-2-0/code)

[Video To Motion](https://docs.comfy.org/ru/development/comfy-router/models/meshy/video-to-motion/code)[Muse Video 2.0](https://docs.comfy.org/ru/development/comfy-router/models/meta/muse-video-2-0/code)
