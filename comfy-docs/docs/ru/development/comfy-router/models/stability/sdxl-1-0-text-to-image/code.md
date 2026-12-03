---
url: https://docs.comfy.org/ru/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Sdxl 1.0 Text To Image \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:57.677611+00:00
---

# Использовать Sdxl 1.0 Text To Image с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code/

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



Stability

# Использовать Sdxl 1.0 Text To Image с Comfy Router

Копировать страницуКопировать страницу

Вызов stability/sdxl-1.0-text-to-image через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `stability/sdxl-1.0-text-to-image`, который предоставляет Comfy Router от Stability. **Вход:** Текст · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют SDK Comfy (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов напрямую по HTTP. **ID модели:** `stability/sdxl-1.0-text-to-image` **Эндпоинт:** `POST https://api.comfy.org/v2/models/stability/sdxl-1.0-text-to-image`

  * Дождаться результата

  * Поставить в очередь и забрать результат позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    with Comfy() as client:
        result = client.models.run(
            "stability/sdxl-1.0-text-to-image",
            {
                "samples": 1,
                "seed": 12345,
                "steps": 30,
                "text_prompts": [
                    {
                        "text": "a lighthouse on a cliff at sunset, oil painting",
                    },
                ],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("stability/sdxl-1.0-text-to-image", {
      samples: 1,
      seed: 12345,
      steps: 30,
      text_prompts: [
        {
          text: "a lighthouse on a cliff at sunset, oil painting",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/stability/sdxl-1.0-text-to-image \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"samples\": 1, \"seed\": 12345, \"steps\": 30, \"text_prompts\": [{\"text\":\"a lighthouse on a cliff at sunset, oil painting\"}]}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/stability/sdxl-1.0-text-to-image/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "stability/sdxl-1.0-text-to-image",
                {
                    "samples": 1,
                    "seed": 12345,
                    "steps": 30,
                    "text_prompts": [
                        {
                            "text": "a lighthouse on a cliff at sunset, oil painting",
                        },
                    ],
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, который сообщает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторных попытках.
    const handle = await comfy.models.submit("stability/sdxl-1.0-text-to-image", {
      samples: 1,
      seed: 12345,
      steps: 30,
      text_prompts: [
        {
          text: "a lighthouse on a cliff at sunset, oil painting",
        },
      ],
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, который сообщает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/stability/sdxl-1.0-text-to-image/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"samples\": 1, \"seed\": 12345, \"steps\": 30, \"text_prompts\": [{\"text\":\"a lighthouse on a cliff at sunset, oil painting\"}]}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/stability/sdxl-1.0-text-to-image/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с родным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/stability/sdxl-1.0-text-to-image/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

cfg_scale

number

Насколько строго изображение следует промпту. По умолчанию 7.Диапазон: от `0` до `35`

clip_guidance_preset

string

Пресет CLIP guidance от Stability, например `NONE`.

extras

object

Принимается для совместимости и игнорируется.

height

integer

Только для режима текст в изображение. Высота результата; вместе с `width` должна образовывать один из поддерживаемых размеров SDXL 1.0. По умолчанию 1024.

image_strength

number

Только для режима изображение в изображение. Какая доля исходного изображения сохраняется.Диапазон: от `0` до `1`

init_image

string (uri)

Только для режима изображение в изображение, там обязательно. URL исходного изображения с подписью Comfy.Формат: `uri`

init_image_mode

string

Только для режима изображение в изображение. Что управляет тем, какая доля исходного изображения сохраняется: `image_strength` или расписание шагов. По умолчанию IMAGE_STRENGTH.Возможные значения: `IMAGE_STRENGTH`, `STEP_SCHEDULE`

sampler

string

Название сэмплера Stability, например `K_DPMPP_2M`.

samples

integer

Количество генерируемых изображений. По умолчанию 1. Каждое возвращённое изображение оплачивается.Диапазон: от `1` до `10`

seed

integer

Сид для всего пакета. Значение 0 или отсутствие значения выбирает случайный сид.Диапазон: от `0` до `…`

step_schedule_end

number

Только для режима изображение в изображение, при `init_image_mode` STEP_SCHEDULE.Диапазон: от `0` до `1`

step_schedule_start

number

Только для режима изображение в изображение, при `init_image_mode` STEP_SCHEDULE.Диапазон: от `0` до `1`

steps

integer

Шаги диффузии. По умолчанию 30.Диапазон: от `10` до `30`

style_preset

string

Пресет стиля Stability, например `photographic`.

text_prompts

object[]

обязательно

Промпты, каждый с необязательным весом. Отрицательный вес делает его негативным промптом.

text_prompts[].text

string

обязательно

text_prompts[].weight

number

width

integer

Только для режима текст в изображение. Ширина результата; вместе с `height` должна образовывать один из поддерживаемых размеров SDXL 1.0. По умолчанию 1024.

Документ сгенерирован из схемы, которую Router отдаёт по адресу `GET /v2/models/stability/sdxl-1.0-text-to-image/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос попадёт к провайдеру.

### Выходы

finish_reason

string

обязательно

Всегда SUCCESS при ответе 200.

image

string (uri)

обязательно

URL (первого) PNG-изображения с подписью Comfy, действителен до 24 часов.Формат: `uri`

images

string (uri)[]

Только SDXL, когда возвращено более одного изображения. Все URL изображений с подписью Comfy, в порядке вывода, каждый действителен до 24 часов.

seed

integer

обязательно

Сид, с которым было сгенерировано изображение.

## Примеры

### Входы
    
    
    {
      "samples": 1,
      "seed": 12345,
      "steps": 30,
      "text_prompts": [
        {
          "text": "a lighthouse on a cliff at sunset, oil painting"
        }
      ]
    }
    

### Выходы
    
    
    {
      "finish_reason": "SUCCESS",
      "image": "https://example.invalid/stability/image.png",
      "seed": 12345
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code)

[Sdxl 1.0 Masking](https://docs.comfy.org/ru/development/comfy-router/models/stability/sdxl-1-0-masking/code)[Stable Fast 3D](https://docs.comfy.org/ru/development/comfy-router/models/stability/stable-fast-3d/code)
