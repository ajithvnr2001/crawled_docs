---
url: https://docs.comfy.org/ru/development/comfy-router/models/stability/edit-replace-background-and-relight/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Edit Replace Background And Relight \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:56.675464+00:00
---

# Использовать Edit Replace Background And Relight с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/stability/edit-replace-background-and-relight/code/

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

# Использовать Edit Replace Background And Relight с Comfy Router

Копировать страницуКопировать страницу

Вызовите stability/edit-replace-background-and-relight через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `stability/edit-replace-background-and-relight`, который предоставляется через Comfy Router от Stability. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по «сырому» HTTP. **ID модели:** `stability/edit-replace-background-and-relight` **Эндпоинт:** `POST https://api.comfy.org/v2/models/stability/edit-replace-background-and-relight`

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
            "stability/edit-replace-background-and-relight",
            {
                "background_prompt": "a sunlit beach at golden hour",
                "light_source_direction": "above",
                "light_source_strength": 0.5,
                "seed": 12345,
                "subject_image": "https://storage.googleapis.com/example-bucket/subject.png",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("stability/edit-replace-background-and-relight", {
      background_prompt: "a sunlit beach at golden hour",
      light_source_direction: "above",
      light_source_strength: 0.5,
      seed: 12345,
      subject_image: "https://storage.googleapis.com/example-bucket/subject.png",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/stability/edit-replace-background-and-relight \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"background_prompt\": \"a sunlit beach at golden hour\", \"light_source_direction\": \"above\", \"light_source_strength\": 0.5, \"seed\": 12345, \"subject_image\": \"https://storage.googleapis.com/example-bucket/subject.png\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/stability/edit-replace-background-and-relight/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. Раздел [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "stability/edit-replace-background-and-relight",
                {
                    "background_prompt": "a sunlit beach at golden hour",
                    "light_source_direction": "above",
                    "light_source_strength": 0.5,
                    "seed": 12345,
                    "subject_image": "https://storage.googleapis.com/example-bucket/subject.png",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивает до завершения запроса, выжидая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("stability/edit-replace-background-and-relight", {
      background_prompt: "a sunlit beach at golden hour",
      light_source_direction: "above",
      light_source_strength: 0.5,
      seed: 12345,
      subject_image: "https://storage.googleapis.com/example-bucket/subject.png",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивает до завершения запроса, выжидая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/stability/edit-replace-background-and-relight/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"background_prompt\": \"a sunlit beach at golden hour\", \"light_source_direction\": \"above\", \"light_source_strength\": 0.5, \"seed\": 12345, \"subject_image\": \"https://storage.googleapis.com/example-bucket/subject.png\"}"
    
    # 2. Опрос до статуса COMPLETED с ожиданием Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/stability/edit-replace-background-and-relight/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение результата. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/stability/edit-replace-background-and-relight/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

background_prompt

string

Новый фон. Обязательно, если `background_reference` не указан.

background_reference

string (uri)

URL ресурса, подписанный Comfy, на изображение, за которым следует новый фон.Формат: `uri`

foreground_prompt

string

Что представляет собой субъект.

keep_original_background

string

`true` сохраняет элементы исходного фона. По умолчанию `false`. Строка, как в полях формы Stability.Возможные значения: `true`, `false`

light_reference

string (uri)

URL ресурса, подписанный Comfy, на изображение, за которым следует освещение.Формат: `uri`

light_source_direction

string

Откуда идёт свет. `left` не предлагается.Возможные значения: `right`, `below`, `above`

light_source_strength

number

Насколько силён свет. Требуется `light_reference` или `light_source_direction`.Диапазон: от `0` до `1`

negative_prompt

string

Что нужно исключить из изображения.

original_background_depth

number

Насколько точно новый фон соответствует глубине субъекта. По умолчанию 0.5.Диапазон: от `0` до `1`

output_format

string

Если не указан, используется `png`. `jpeg` и `webp` отдаются, только пока в развёртывании включён переключатель форматов вывода stability; иначе они отклоняются с кодом 400 до запуска любой задачи. Формат никогда не влияет на цену.Возможные значения: `png`, `jpeg`, `webp`

preserve_original_subject

number

Насколько точно сохранять исходного субъекта. По умолчанию 0.6.Диапазон: от `0` до `1`

seed

integer

0 или отсутствие значения выбирает случайный seed.Диапазон: от `0` до `4294967294`

subject_image

string (uri)

обязательно

URL ресурса, подписанный Comfy, на изображение, субъект которого сохраняется.Формат: `uri`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/stability/edit-replace-background-and-relight/openapi.json`, это тот же документ, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

finish_reason

string

обязательно

Всегда SUCCESS при ответе 200.

image

string (uri)

обязательно

Подписанный Comfy URL (первого) PNG-изображения, действителен до 24 часов.Формат: `uri`

images

string (uri)[]

Только для SDXL, когда было возвращено больше одного изображения. Все подписанные Comfy URL изображений в порядке вывода, каждый действителен до 24 часов.

seed

integer

обязательно

Seed, с которым было сгенерировано изображение.

## Примеры

### Входы
    
    
    {
      "background_prompt": "a sunlit beach at golden hour",
      "light_source_direction": "above",
      "light_source_strength": 0.5,
      "seed": 12345,
      "subject_image": "https://storage.googleapis.com/example-bucket/subject.png"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/stability/edit-replace-background-and-relight/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/stability/edit-replace-background-and-relight/code)

[Edit Remove Background](https://docs.comfy.org/ru/development/comfy-router/models/stability/edit-remove-background/code)[Edit Search And Recolor](https://docs.comfy.org/ru/development/comfy-router/models/stability/edit-search-and-recolor/code)
