---
url: https://docs.comfy.org/ru/development/comfy-router/models/bria/image-edit-remove-background-guided/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Image Edit Remove Background Guided \u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:33.504020+00:00
---

# Использовать Image Edit Remove Background Guided в Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/bria/image-edit-remove-background-guided/code/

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



Bria

# Использовать Image Edit Remove Background Guided в Comfy Router

Копировать страницуКопировать страницу

Вызов bria/image-edit-remove-background-guided через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `bria/image-edit-remove-background-guided`, предоставляемый Comfy Router от Bria. **Вход:** изображение, текст · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют SDK Comfy (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL это тот же вызов напрямую по HTTP. **ID модели:** `bria/image-edit-remove-background-guided` **Эндпоинт:** `POST https://api.comfy.org/v2/models/bria/image-edit-remove-background-guided`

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
            "bria/image-edit-remove-background-guided",
            {
                "image": "https://labs-assets.bria.ai/api-examples/guided-remove-background/yoga_studio_input.jpg",
                "prompt": "the person with the mat and the plant",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("bria/image-edit-remove-background-guided", {
      image: "https://labs-assets.bria.ai/api-examples/guided-remove-background/yoga_studio_input.jpg",
      prompt: "the person with the mat and the plant",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bria/image-edit-remove-background-guided \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://labs-assets.bria.ai/api-examples/guided-remove-background/yoga_studio_input.jpg\", \"prompt\": \"the person with the mat and the plant\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/bria/image-edit-remove-background-guided/requests`. Router отвечает `201` с `request_id` сразу после того, как запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bria/image-edit-remove-background-guided",
                {
                    "image": "https://labs-assets.bria.ai/api-examples/guided-remove-background/yoga_studio_input.jpg",
                    "prompt": "the person with the mat and the plant",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("bria/image-edit-remove-background-guided", {
      image: "https://labs-assets.bria.ai/api-examples/guided-remove-background/yoga_studio_input.jpg",
      prompt: "the person with the mat and the plant",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/bria/image-edit-remove-background-guided/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://labs-assets.bria.ai/api-examples/guided-remove-background/yoga_studio_input.jpg\", \"prompt\": \"the person with the mat and the plant\"}"
    
    # 2. Опрашивать, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bria/image-edit-remove-background-guided/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/bria/image-edit-remove-background-guided/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

image

string

обязательно

Изображение, из которого нужно удалить фон. Поддерживаемые типы входных данных: строка в кодировке Base64 или URL, указывающий на общедоступный файл изображения. Допустимые форматы: JPEG, JPG, PNG, WEBP.

preserve_alpha

boolean

Управляет тем, сохраняются ли частично прозрачные области входного изображения в выходном после удаления фона.

prompt

string

Необязательные слова на простом языке, которые меняют то, что сохраняет обрезка по умолчанию, например «the person with the mat and the plant», «the woman at her desk without the lamp» или «only the chair». Если промпт отсутствует или пуст, возвращается стандартный вырез Remove Background.

sync

boolean

Должно быть false или не указано. Синхронный режим Bria (true) отклоняется, а не перенаправляется, как в Comfy Router, так и в собственном маршруте `/proxy/` этой операции: Comfy Router фиксирует режим возврата до отправки и опрашивает результат внутри вызова, а маршрут `/proxy/` возвращает request_id и status_url для опроса.

visual_input_content_moderation

boolean

Если включено, применяет модерацию содержимого к входному визуальному материалу. Возвращает 422, если изображение не проходит модерацию.

visual_output_content_moderation

boolean

Если включено, применяет модерацию содержимого к визуальному результату. Возвращает 422, если выходные данные не проходят модерацию.

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/bria/image-edit-remove-background-guided/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

error

object

Объект ошибки (присутствует только при статусе ERROR)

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

Объект результата (присутствует только при статусе COMPLETED)

result.image_url

string

URL сгенерированного или отредактированного изображения.

result.prompt

string

Исходный промпт.

result.refined_prompt

string

Уточнённая версия промпта или null при завершённой генерации, которую Bria не уточняла. Значение nullable, потому что ключ ПРИСУТСТВУЕТ и содержит null, а не опущен; наблюдалось в реальной работе на bria/image-edit-gen-fill.

result.seed

integer

Сид, использованный для генерации.

result.structured_instruction

string

Структурированная инструкция, документ JSON, сериализованный в виде строки, который возвращает `/v2/structured_instruction/generate`. Эта операция не заполняет ни один из URL.

result.structured_prompt

string

Подробный структурированный промпт в формате JSON.

result.video_url

string

URL сгенерированного видео.

status

string

Текущий статус запроса.Возможные значения: `IN_PROGRESS`, `COMPLETED`, `ERROR`, `UNKNOWN`

## Примеры

### Входы
    
    
    {
      "image": "https://labs-assets.bria.ai/api-examples/guided-remove-background/yoga_studio_input.jpg",
      "prompt": "the person with the mat and the plant"
    }
    

### Выходы
    
    
    {
      "request_id": "0b3f9d7e-2c41-4a8b-9f10-6d5c8e2a4b71",
      "result": {
        "image_url": "https://example.invalid/bria/image-edit-remove-background-guided/generated.png"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/bria/image-edit-remove-background-guided/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/bria/image-edit-remove-background-guided/code)

[Image Edit Relight](https://docs.comfy.org/ru/development/comfy-router/models/bria/image-edit-relight/code)[Image Edit Remove Background](https://docs.comfy.org/ru/development/comfy-router/models/bria/image-edit-remove-background/code)
