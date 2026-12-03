---
url: https://docs.comfy.org/ru/development/comfy-router/models/ideogram/p-image-ideogram/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c P Image Ideogram \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:43.222723+00:00
---

# Использовать P Image Ideogram с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/ideogram/p-image-ideogram/code/

## На этой странице

Наверх

  * Быстрый старт
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Вход
    * Выход
  * Перед публикацией



Ideogram

# Использовать P Image Ideogram с Comfy Router

Копировать страницуКопировать страницу

Вызов ideogram/p-image-ideogram через Comfy Router: эндпоинт, структура запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `ideogram/p-image-ideogram`, предоставляемой через Comfy Router от Ideogram. **Вход:** Текст · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов по обычному HTTP. **ID модели:** `ideogram/p-image-ideogram` **Эндпоинт:** `POST https://api.comfy.org/v2/models/ideogram/p-image-ideogram`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и повторно использует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "ideogram/p-image-ideogram",
            {
                "prompt": "A beautiful mountain landscape",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и повторно использует его для автоматических повторов.
    const { data } = await comfy.models.run("ideogram/p-image-ideogram", {
      prompt: "A beautiful mountain landscape",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/ideogram/p-image-ideogram \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A beautiful mountain landscape\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/ideogram/p-image-ideogram/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и повторно использует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "ideogram/p-image-ideogram",
                {
                    "prompt": "A beautiful mountain landscape",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и повторно использует его для автоматических повторов.
    const handle = await comfy.models.submit("ideogram/p-image-ideogram", {
      prompt: "A beautiful mountain landscape",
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
    curl https://api.comfy.org/v2/models/ideogram/p-image-ideogram/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A beautiful mountain landscape\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ideogram/p-image-ideogram/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/ideogram/p-image-ideogram/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

Соотношение сторон в формате WxH. Поддерживаемые значения: 1x3, 3x1, 1x2, 2x1, 9x16, 16x9, 10x16, 16x10, 2x3, 3x2, 3x4, 4x3, 4x5, 5x4, 1x1. По умолчанию: 1x1.

enable_copyright_detection

boolean

Включить детекцию авторских прав после генерации (проверки сходства и логотипов Hive).

prompt

string

обязательно

Промпт для генерации изображения: либо естественный язык, либо структурированный JSON-промпт Ideogram 4.0.

prompt_upsampling

string

Режим апсемплинга промпта. Поддерживаемые значения: AUTO, ON и OFF. По умолчанию: AUTO.

quality

string

Уровень качества генерации. Поддерживаемые значения: VERY_LOW, LOW, MEDIUM и HIGH. По умолчанию: MEDIUM.

resolution

string

Разрешение выходного изображения. Поддерживаемые значения: 1K и 2K. По умолчанию: 1K.

seed

integer

Значение seed для воспроизводимой генерации

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/ideogram/p-image-ideogram/openapi.json`, тому же документу, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

created

string (date-time)

Временная метка создания генерации.Формат: `date-time`

data

object[]

Массив с информацией о сгенерированных изображениях.

data[].is_image_safe

boolean

Указывает, считается ли изображение безопасным.

data[].prompt

string

Промпт, использованный для генерации этого изображения.

data[].resolution

string

Разрешение сгенерированного изображения (например, ‘1024x1024’).

data[].seed

integer

Значение seed, использованное для этой генерации.

data[].style_type

string

Тип стиля, использованный для генерации (например, ‘REALISTIC’, ‘ANIME’).

data[].url

string

URL сгенерированного изображения.

## Примеры

### Вход
    
    
    {
      "prompt": "A beautiful mountain landscape"
    }
    

### Выход
    
    
    {
      "created": "2026-01-01T00:00:00Z",
      "data": [
        {
          "is_image_safe": true,
          "prompt": "A poster for a jazz festival, bold typography, warm colours",
          "resolution": "1024x1024",
          "seed": 918273645,
          "style_type": "REALISTIC",
          "url": "https://example.invalid/ideogram/p-image-ideogram/generated.png"
        }
      ]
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/ideogram/p-image-ideogram/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/ideogram/p-image-ideogram/code)

[Ideogram 4.0](https://docs.comfy.org/ru/development/comfy-router/models/ideogram/ideogram-v4/code)[Kelly Kling 4.0](https://docs.comfy.org/ru/development/comfy-router/models/kelly/kelly-kling-4-0/code)
