---
url: https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-2/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c P Video 2 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:52.569587+00:00
---

# Использовать P Video 2 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-2/code/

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



Pruna

# Использовать P Video 2 с Comfy Router

Копировать страницуКопировать страницу

Вызов pruna/p-video-2 через Comfy Router: эндпоинт, форма запроса и возвращаемый ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `pruna/p-video-2`, предоставляемый Comfy Router от Pruna. **Вход:** текст, изображение, аудио · **Выход:** видео + аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по чистому HTTP. **ID модели:** `pruna/p-video-2` **Эндпоинт:** `POST https://api.comfy.org/v2/models/pruna/p-video-2`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    with Comfy() as client:
        result = client.models.run(
            "pruna/p-video-2",
            {
                "input": {
                    "aspect_ratio": "16:9",
                    "draft": False,
                    "duration": 2,
                    "fps": 24,
                    "prompt": "A single red maple leaf resting on a plain white background.",
                    "resolution": "720p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("pruna/p-video-2", {
      input: {
        aspect_ratio: "16:9",
        draft: false,
        duration: 2,
        fps: 24,
        prompt: "A single red maple leaf resting on a plain white background.",
        resolution: "720p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pruna/p-video-2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"aspect_ratio\":\"16:9\",\"draft\":false,\"duration\":2,\"fps\":24,\"prompt\":\"A single red maple leaf resting on a plain white background.\",\"resolution\":\"720p\"}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/pruna/p-video-2/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. Раздел [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторных попытках.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "pruna/p-video-2",
                {
                    "input": {
                        "aspect_ratio": "16:9",
                        "draft": False,
                        "duration": 2,
                        "fps": 24,
                        "prompt": "A single red maple leaf resting on a plain white background.",
                        "resolution": "720p",
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторных попытках.
    const handle = await comfy.models.submit("pruna/p-video-2", {
      input: {
        aspect_ratio: "16:9",
        draft: false,
        duration: 2,
        fps: 24,
        prompt: "A single red maple leaf resting on a plain white background.",
        resolution: "720p",
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/pruna/p-video-2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"aspect_ratio\":\"16:9\",\"draft\":false,\"duration\":2,\"fps\":24,\"prompt\":\"A single red maple leaf resting on a plain white background.\",\"resolution\":\"720p\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pruna/p-video-2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/pruna/p-video-2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Параметры генерации P-Video-2. Генерация оплачивается по секундам готового видео, измеряемым по возвращённому файлу, по тарифу, который задаётся `resolution` и `draft`. Фильтр безопасности всегда включён; значение `disable_safety_filter` в запросе игнорируется.

input.aspect_ratio

string

по умолчанию:"\"16:9\""

Соотношение сторон: 16:9, 9:16, 4:3, 3:4, 3:2, 2:3 или 1:1. Игнорируется, если задан `image`.

input.audio

string

URI входного аудио для управления генерацией (flac, mp3 или wav). Длительность результата соответствует аудио.

input.draft

boolean

по умолчанию:"false"

Более быстрый предпросмотр с пониженным качеством, оплачивается по тарифу draft.

input.duration

integer

Длительность сгенерированного видео в секундах (1-20). Если не указана, модель выбирает длительность по промпту, до 20 секунд. Игнорируется, если задан `audio`.Диапазон: от `1` до `20`

input.fps

integer

по умолчанию:"24"

Частота кадров: 24 или 48.

input.image

string

URI входного изображения для режима изображение в видео (jpg, jpeg, png или webp).

input.last_frame_image

string

URI референсного изображения для последнего кадра.

input.prompt

string

обязательно

Текстовый промпт для генерации видео.

input.prompt_upsampling

boolean

по умолчанию:"true"

Переписывать промпт перед генерацией. Отключите, если `seed` должен воспроизводить результат.

input.resolution

string

по умолчанию:"\"720p\""

Разрешение результата: 720p или 1080p.

input.save_audio

boolean

по умолчанию:"true"

Сохранять видео со звуком.

input.seed

integer

Случайное зерно для воспроизводимой генерации. Если не указано, выбирается случайно.

Документ сгенерирован из схемы, которую Router отдаёт по адресу `GET /v2/models/pruna/p-video-2/openapi.json`, то есть из того же документа, по которому он проверяет вызов перед отправкой запроса провайдеру.

### Выходы

error

string

Сообщение об ошибке. Присутствует, когда статус failed.

generation_url

string

URL готового видео. Присутствует, когда статус succeeded.

message

string

Сообщение о ходе выполнения, понятное человеку.

moderation

object

Вердикт системы безопасности Pruna. Присутствует при статусе failed, когда модерация содержимого заблокировала предсказание.

moderation.blocked

boolean

Заблокировала ли система безопасности предсказание.

moderation.can_disable

boolean

Связана ли блокировка с фильтром безопасности, который запрос мог бы отключить.

moderation.categories

string[]

Категории политики содержимого, из-за которых сработала блокировка, например sexual.

moderation.message

string

Понятное человеку описание блокировки.

moderation.phase

string

Что проверялось: input (отправленный запрос) или output (сгенерированное видео).

moderation.reason

string

Понятная человеку причина блокировки.

status

string

Статус предсказания: starting, processing, succeeded, failed или canceled.

## Примеры

### Входы
    
    
    {
      "input": {
        "aspect_ratio": "16:9",
        "draft": false,
        "duration": 2,
        "fps": 24,
        "prompt": "A single red maple leaf resting on a plain white background.",
        "resolution": "720p"
      }
    }
    

### Выходы
    
    
    {
      "generation_url": "https://example.invalid/pruna/p-video-2/output.mp4",
      "status": "succeeded"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/pruna/p-video-2/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/pruna/p-video-2/code)

[P Video 2 Pro Reference](https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-2-pro-reference/code)[P Video Upscale](https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-upscale/code)
