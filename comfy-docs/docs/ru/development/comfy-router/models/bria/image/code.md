---
url: https://docs.comfy.org/ru/development/comfy-router/models/bria/image/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Image \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:34.762024+00:00
---

# Использовать Image с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/bria/image/code/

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



Bria

# Использовать Image с Comfy Router

Копировать страницуКопировать страницу

Вызов bria/image через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `bria/image`, предоставляемый Comfy Router от Bria. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов напрямую по HTTP. **ID модели:** `bria/image` **Эндпоинт:** `POST https://api.comfy.org/v2/models/bria/image`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "bria/image",
            {
                "prompt": "A red vintage bicycle leaning against a brick wall in soft morning light",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("bria/image", {
      prompt: "A red vintage bicycle leaning against a brick wall in soft morning light",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bria/image \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A red vintage bicycle leaning against a brick wall in soft morning light\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/bria/image/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого же или из другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "bria/image",
                {
                    "prompt": "A red vintage bicycle leaning against a brick wall in soft morning light",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указал сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственная полезная нагрузка провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("bria/image", {
      prompt: "A red vintage bicycle leaning against a brick wall in soft morning light",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указал сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/bria/image/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A red vintage bicycle leaning against a brick wall in soft morning light\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bria/image/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/bria/image/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"1:1\""

Соотношение сторон выходного изображения, одно из “1:1”, “2:3”, “3:2”, “3:4”, “4:3”, “4:5”, “5:4”, “9:16”, “16:9”, “16:10”, “10:16”, “2:1”, “1:2”, “21:9”, “9:21”, “3:1”, “1:3”, “4:1”, “1:4”, “5:1” или “1:5”. Bria отклоняет соотношения начиная с “16:10” при “4MP”, при уточнении, которое отправляет и prompt, и structured_prompt, и при изображениях без промпта.

images

string[]

Изображение-референс, которое вдохновляет новое изображение. Общедоступный URL или строка в кодировке Base64. Принимаемые форматы: JPEG, JPG, PNG, WEBP. Массив должен содержать ровно один элемент.

ip_signal

boolean

по умолчанию:"false"

Если true, возвращает предупреждение о потенциальном IP-содержимом в промпте.

model_version

string

Версия используемой модели. Принимается только “FIBO”; опустите его, чтобы запустить ту же модель.

output_type

string

по умолчанию:"\"png\""

Формат выходного изображения: “png” или “jpeg”.

prompt

string

Текстовая инструкция. Используйте её отдельно, чтобы сгенерировать новое изображение, или вместе с images или structured_prompt, чтобы направить или уточнить результат.

prompt_content_moderation

boolean

по умолчанию:"true"

Если true, возвращает 422 при неудачной модерации промпта.

resolution

string

по умолчанию:"\"1MP\""

Разрешение выходного изображения: “1MP” или “4MP”. “4MP” улучшает детали изображения, но увеличивает задержку примерно на 30 секунд.

seed

integer

Сид для детерминированной генерации. Если опущен, используется случайный сид.

structured_prompt

string

Строка, содержащая структурированный промпт в формате JSON, из результата более ранней генерации. Используйте её с тем же сидом, чтобы воссоздать то изображение, или измените её часть, чтобы уточнить изображение.

sync

boolean

Должно быть false или опущено. Синхронный режим Bria (true) отклоняется, а не передаётся дальше, и в Comfy Router, и на собственном маршруте `/proxy/` этой операции: Comfy Router фиксирует режим возврата до отправки и опрашивает результат внутри вызова, а маршрут `/proxy/` возвращает request_id и status_url для опроса.

visual_input_content_moderation

boolean

по умолчанию:"true"

Если true, возвращает 422 при неудачной модерации изображений.

visual_output_content_moderation

boolean

по умолчанию:"true"

Если true, возвращает 422 при неудачной модерации визуального вывода.

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/bria/image/openapi.json`: того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

error

object

Объект ошибки (присутствует, только когда status равен ERROR)

error.code

integer

Код ошибки.

error.details

string

Дополнительные детали ошибки.

error.message

string

Сообщение об ошибке.

request_id

string

Уникальный идентификатор запроса.

result

object

Объект результата (присутствует, только когда status равен COMPLETED)

result.image_url

string

URL сгенерированного или отредактированного изображения.

result.prompt

string

Оригинальный промпт.

result.refined_prompt

string

Уточнённая версия промпта, или null при генерации COMPLETED, которую Bria не уточняла. Может быть null, потому что ключ присутствует (PRESENT) со значением null, а не опущен; замечено на практике в bria/image-edit-gen-fill.

result.seed

integer

Сид, использованный для генерации.

result.structured_instruction

string

Структурированная инструкция, документ JSON, сериализованный в строку, который возвращает `/v2/structured_instruction/generate`. Эта операция не заполняет ни один из URL.

result.structured_prompt

string

Подробный структурированный промпт в JSON.

result.video_url

string

URL сгенерированного видео.

status

string

Текущий статус запроса.Возможные значения: `IN_PROGRESS`, `COMPLETED`, `ERROR`, `UNKNOWN`

## Примеры

### Вход
    
    
    {
      "prompt": "A red vintage bicycle leaning against a brick wall in soft morning light"
    }
    

### Выход
    
    
    {
      "request_id": "0b3f9d7e-2c41-4a8b-9f10-6d5c8e2a4b71",
      "result": {
        "image_url": "https://example.invalid/bria/image/generated.png",
        "seed": 42
      },
      "status": "COMPLETED"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/bria/image/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/bria/image/code)

[Image Upscale Exact](https://docs.comfy.org/ru/development/comfy-router/models/bria/image-upscale-exact/code)[Video Edit Erase](https://docs.comfy.org/ru/development/comfy-router/models/bria/video-edit-erase/code)
