---
url: https://docs.comfy.org/ru/development/comfy-router/models/moss/moss-image-base-1-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Moss Image Base 1.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-19T13:00:21.575257+00:00
---

# Использовать Moss Image Base 1.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/moss/moss-image-base-1-0/code/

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



Moss

# Использовать Moss Image Base 1.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов moss/moss-image-base-1.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `moss/moss-image-base-1.0`, предоставляемой Comfy Router от Moss. **Вход:** Текст · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `moss/moss-image-base-1.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/moss/moss-image-base-1.0`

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
            "moss/moss-image-base-1.0",
            {
                "prompt": "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
                "size": "1024x1024",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("moss/moss-image-base-1.0", {
      prompt: "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
      size: "1024x1024",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/moss/moss-image-base-1.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"An orange cat sitting by the window, a garden after the rain outside, soft natural light\", \"size\": \"1024x1024\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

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
                "moss/moss-image-base-1.0",
                {
                    "prompt": "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
                    "size": "1024x1024",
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
    const handle = await comfy.models.submit("moss/moss-image-base-1.0", {
      prompt: "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
      size: "1024x1024",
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
    curl https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"An orange cat sitting by the window, a garden after the rain outside, soft natural light\", \"size\": \"1024x1024\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

guidance_scale

number

Коэффициент guidance, от 0 до 10.

model

string

ID модели, moss-image-base-1.0 или moss-image-sft-1.0, либо ID снимка (moss-image-base-1.0-2026-10-09, moss-image-sft-1.0-2026-10-09). На маршруте Comfy Router значение берётся из пути и его можно опустить; Comfy Router обслуживает только два стабильных ID.

n

integer

Число изображений для генерации. Поддерживается только 1.

negative_prompt

string

Содержимое, которого не должно быть на изображении, не более 4,000 символов.

num_inference_steps

integer

Число шагов инференса, от 1 до 100.

output_watermark

object

Настройки видимого водяного знака. Если поле опущено, водяной знак включён.

output_watermark.enabled

boolean

Установите false, чтобы отключить видимый водяной знак.

prompt

string

обязательно

Текстовое описание изображения, не более 4,000 символов. Для layout-to-image это JSON раскладки (summary, items с bbox, bbox_format yxyx и bbox_coord_space abs_centralized), сериализованный в строку.

prompt_enhance

boolean

Улучшает промпт перед генерацией изображения. По умолчанию false. При значении true запрос также тарифицируется по цене улучшения промпта.

response_format

string

Формат возвращаемого изображения. Поддерживается только url.

seed

integer

Случайный сид, от 0 до 2^53-1. При отсутствии генерируется случайно.Формат: `int64`

size

string

Размер изображения в виде widthxheight. По умолчанию 1024x1024. Каждая сторона от 256 до 2048 и кратна 16, а общее число пикселей не больше 2097152. Изображение до 1048576 пикселей тарифицируется по цене 1K; более крупное — по цене 2K.

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/moss/moss-image-base-1.0/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

created

integer

обязательно

Временная метка Unix (в секундах) момента создания изображения.

data

object[]

обязательно

Массив сгенерированных изображений, по одному элементу на изображение

data[].url

string

Временный URL сгенерированного изображения.

usage

object

обязательно

Использование генерации изображений, которое задаёт цену.

usage.generated_images

integer

обязательно

Число сгенерированных изображений.

usage.output_height

integer

обязательно

Высота изображения в пикселях.

usage.output_width

integer

обязательно

Ширина изображения в пикселях.

## Примеры

### Входы
    
    
    {
      "prompt": "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
      "size": "1024x1024"
    }
    

### Выходы
    
    
    {
      "created": 1792380763,
      "data": [
        {
          "url": "https://example.com/generated-image.png"
        }
      ],
      "usage": {
        "generated_images": 1,
        "output_height": 1024,
        "output_width": 1024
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

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/moss/moss-image-base-1-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/moss/moss-image-base-1-0/code)

[MiniMax H3](https://docs.comfy.org/ru/development/comfy-router/models/minimax/minimax-h3/code)[Moss Image Sft 1.0](https://docs.comfy.org/ru/development/comfy-router/models/moss/moss-image-sft-1-0/code)
