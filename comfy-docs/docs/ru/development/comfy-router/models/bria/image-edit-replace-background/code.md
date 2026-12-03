---
url: https://docs.comfy.org/ru/development/comfy-router/models/bria/image-edit-replace-background/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Image Edit Replace Background \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:33.682296+00:00
---

# Использовать Image Edit Replace Background с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/bria/image-edit-replace-background/code/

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

# Использовать Image Edit Replace Background с Comfy Router

Копировать страницуКопировать страницу

Вызовите bria/image-edit-replace-background через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `bria/image-edit-replace-background`, предоставляемого Comfy Router от Bria. **Вход:** изображение, текст · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент для cURL выполняет тот же вызов напрямую через HTTP. **ID модели:** `bria/image-edit-replace-background` **Эндпоинт:** `POST https://api.comfy.org/v2/models/bria/image-edit-replace-background`

  * Дождаться результата

  * Поставить в очередь и забрать результат позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "bria/image-edit-replace-background",
            {
                "image": "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
                "prompt": "A sunny beach with palm trees and a clear blue sky",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("bria/image-edit-replace-background", {
      image: "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
      prompt: "A sunny beach with palm trees and a clear blue sky",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bria/image-edit-replace-background \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80\", \"prompt\": \"A sunny beach with palm trees and a clear blue sky\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/bria/image-edit-replace-background/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bria/image-edit-replace-background",
                {
                    "image": "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
                    "prompt": "A sunny beach with palm trees and a clear blue sky",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, здесь выбрасывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("bria/image-edit-replace-background", {
      image: "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
      prompt: "A sunny beach with palm trees and a clear blue sky",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, здесь отклоняется с ошибкой.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/bria/image-edit-replace-background/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80\", \"prompt\": \"A sunny beach with palm trees and a clear blue sky\"}"
    
    # 2. Опрос, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bria/image-edit-replace-background/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/bria/image-edit-replace-background/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

enhance_ref_images

boolean

Если true (по умолчанию), дополнительная обработка референсных изображений улучшает результат.

force_background_detection

boolean

Если true, принудительно включает детекцию и удаление фона, даже если входное изображение содержит альфа-канал.

image

string

обязательно

Изображение для редактирования. Поддерживаемые типы входа: строка в кодировке Base64 или URL, указывающий на общедоступный файл изображения. Допустимые форматы: JPEG, JPG, PNG, WEBP.

mode

string

Режим генерации фона: один из “base”, “high_control” (по умолчанию) или “fast”. Применяется только при указании промпта.

negative_prompt

string

Текстовый промпт, задающий концепции, стили или объекты, которые нужно исключить из сгенерированного фона.

original_quality

boolean

Если true, выходное изображение сохраняет исходный размер. Если false (по умолчанию), выходное изображение масштабируется до 1MP.

prompt

string

Текстовое описание нового фона. Требуется хотя бы один из параметров prompt или ref_images; Bria просит не отправлять оба, и тело запроса, содержащее оба, передаётся дальше на усмотрение Bria, а не отклоняется здесь. HEX-код цвета в промпте (например, “#FF5733”) создаёт фон сплошного цвета.

prompt_content_moderation

boolean

Если включено, к промпту применяется модерация содержимого. Возвращает 422, если промпт не проходит модерацию.

ref_images

string | string[]

Одно референсное изображение или список референсных изображений, направляющих генерацию фона; каждое из них это строка в кодировке Base64 или URL, указывающий на общедоступный файл изображения. Требуется хотя бы один из параметров prompt или ref_images; Bria просит не отправлять оба, и тело запроса, содержащее оба, передаётся дальше на усмотрение Bria, а не отклоняется здесь.

refine_prompt

boolean

Если true (по умолчанию), промпт автоматически корректируется для оптимальных результатов генерации.

seed

integer

Seed для детерминированной генерации. Если не указан, используется случайный seed.

sync

boolean

Должен быть false или отсутствовать. Синхронный режим Bria (true) отклоняется, а не передаётся дальше, причём как в Comfy Router, так и на собственном маршруте `/proxy/` этой операции: Comfy Router фиксирует режим возврата до отправки и опрашивает результат внутри вызова, а маршрут `/proxy/` возвращает request_id и status_url для опроса.

visual_output_content_moderation

boolean

Если включено, к визуальному результату применяется модерация содержимого. Возвращает 422, если выходные данные не проходят модерацию.

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/bria/image-edit-replace-background/openapi.json`, того же документа, по которому он проверяет вызов перед тем, как запрос доходит до провайдера.

### Выходы

error

object

Объект ошибки (присутствует только когда status равен ERROR)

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

Объект результата (присутствует только когда status равен COMPLETED)

result.image_url

string

URL сгенерированного или отредактированного изображения.

result.prompt

string

Исходный промпт.

result.refined_prompt

string

Уточнённая версия промпта или null для завершённой генерации, которую Bria не уточняла. Значение nullable, потому что ключ ПРИСУТСТВУЕТ и содержит null, а не опущен; наблюдалось в реальном ответе bria/image-edit-gen-fill.

result.seed

integer

Seed, использованный для генерации.

result.structured_instruction

string

Структурированная инструкция, то есть JSON-документ, сериализованный в строку, который возвращает `/v2/structured_instruction/generate`. Эта операция не заполняет ни один из URL.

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
      "image": "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
      "prompt": "A sunny beach with palm trees and a clear blue sky"
    }
    

### Выходы
    
    
    {
      "request_id": "0b3f9d7e-2c41-4a8b-9f10-6d5c8e2a4b71",
      "result": {
        "image_url": "https://example.invalid/bria/image-edit-replace-background/generated.png",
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/bria/image-edit-replace-background/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/bria/image-edit-replace-background/code)

[Image Edit Remove Background](https://docs.comfy.org/ru/development/comfy-router/models/bria/image-edit-remove-background/code)[Image Edit Replace Object By Text](https://docs.comfy.org/ru/development/comfy-router/models/bria/image-edit-replace-object-by-text/code)
