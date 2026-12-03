---
url: https://docs.comfy.org/ru/development/comfy-router/models/minimax/minimax-h3/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c MiniMax H3 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:48.922161+00:00
---

# Использовать MiniMax H3 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/minimax/minimax-h3/code/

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



MiniMax

# Использовать MiniMax H3 с Comfy Router

Копировать страницуКопировать страницу

Вызовите minimax/minimax-h3 через Comfy Router: эндпоинт, форма запроса и MP4 с нативным стереоаудио, который возвращает Router

Копировать страницуКопировать страницу

Справочник по API для MiniMax H3. MiniMax H3 (Hailuo 03) — омнимодальная видеомодель. Она генерирует изображение и звуковую дорожку за один проход, поэтому готовый клип уже содержит диалоги, звуковые эффекты и музыку. **Вход:** текст, изображение · **Выход:** видео + аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL это тот же вызов по чистому HTTP. **ID модели:** `minimax/minimax-h3` **Эндпоинт:** `POST https://api.comfy.org/v2/models/minimax/minimax-h3`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "minimax/minimax-h3",
                {
                    "content": [
                        {
                            "text": "A single red maple leaf resting on a plain white background.",
                            "type": "text",
                        },
                    ],
                    "duration": 5,
                    "ratio": "16:9",
                    "resolution": "768P",
                },
            )
    
        print("video:", result["task"]["content"]["url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    type Result = { task: { content: { url: string } } };
    const result = await comfy.models.run<Result>("minimax/minimax-h3", {
      content: [
        {
          text: "A single red maple leaf resting on a plain white background.",
          type: "text",
        },
      ],
      duration: 5,
      ratio: "16:9",
      resolution: "768P",
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.task.content.url);
    
    
    
    curl https://api.comfy.org/v2/models/minimax/minimax-h3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A single red maple leaf resting on a plain white background.\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"768P\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/minimax/minimax-h3/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "minimax/minimax-h3",
                {
                    "content": [
                        {
                            "text": "A single red maple leaf resting on a plain white background.",
                            "type": "text",
                        },
                    ],
                    "duration": 5,
                    "ratio": "16:9",
                    "resolution": "768P",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, возбуждает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print("video:", result["task"]["content"]["url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    type Result = { task: { content: { url: string } } };
    const handle = await comfy.models.submit<Result>("minimax/minimax-h3", {
      content: [
        {
          text: "A single red maple leaf resting on a plain white background.",
          type: "text",
        },
      ],
      duration: 5,
      ratio: "16:9",
      resolution: "768P",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.task.content.url);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/minimax/minimax-h3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A single red maple leaf resting on a plain white background.\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"768P\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/minimax/minimax-h3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/minimax/minimax-h3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aigc_watermark

boolean

Добавлять ли водяной знак AIGC к результату. По умолчанию: false.

callback_url

string

Необязательно. URL для получения изменений состояния задачи после проверки challenge.

content

object[]

обязательно

Элементы содержимого, управляющие генерацией. Должен содержать один непустой текстовый элемент; дополнительно можно добавить изображения first_frame/last_frame или медиа reference_*.

content[].audio_url

object

Источник аудио. Обязателен для элементов audio_url.

content[].audio_url.url

string

Публично доступный URL, ссылка mm_file://{file_id} или data URI.

content[].image_url

object

Источник изображения. Обязателен для элементов image_url.

content[].image_url.url

string

Публично доступный URL, ссылка mm_file://{file_id} или data URI.

content[].role

string

Роль медиаэлемента. Варианты: first_frame, last_frame, reference_image, reference_video, reference_audio, base_video. Роли ключевых кадров и роли reference_* взаимоисключающие в пределах одного запроса; base_video обозначает исходное видео запроса на перегенерацию видео.

content[].text

string

Текст промпта. В каждом запросе требуется ровно один непустой текстовый элемент.

content[].type

string

обязательно

Тип элемента содержимого. Варианты: text, image_url, video_url, audio_url.

content[].video_url

object

Источник видео. Обязателен для элементов video_url.

content[].video_url.url

string

Публично доступный URL, ссылка mm_file://{file_id} или data URI.

duration

integer

обязательно

Длительность видео в секундах. Comfy Router принимает от 4 до 15 и отклоняет любое значение вне этого диапазона до вызова провайдера. В документации MiniMax для этой модели указано от 5 до 15; узлы ComfyUI MiniMax H3 предлагают от 4 до 15, а генерация длительностью 4 секунды успешно выполнялась, поэтому здесь принимается 4.Диапазон: от `4` до `15`

model

string

ID модели. Варианты: MiniMax-H3. Вызывающая сторона может опустить это поле или отправить null; Router подставляет модель, выбранную по пути запроса, перед передачей провайдеру.

ratio

string

Соотношение сторон. Варианты: adaptive (по умолчанию), 21:9, 16:9, 4:3, 1:1, 3:4, 9:16. Обязательно и не должно быть adaptive при генерации текста в видео; игнорируется (трактуется как adaptive) при генерации по первому или последнему кадру.

resolution

string

обязательно

Разрешение видео. Варианты: 2K, 768P. Значение сравнивается без учёта регистра и приводится к каноническому виду перед отправкой, поэтому `2k` и `768p` принимаются и отправляются как `2K` и `768P`.Возможные значения: `2K`, `2k`, `768P`, `768p`

seed

integer

Случайное зерно в диапазоне [-1, 2^32 - 1]; если не указано или равно -1, значение выбирается случайно.Формат: `int64`

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/minimax/minimax-h3/openapi.json`; по этому же документу он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

task

object

Задача генерации видео Minimax V2.

task.content

object

Сгенерированный результат; присутствует, когда статус — succeeded.

task.content.prompt

string

Улучшенный промпт видео, созданный успешно завершённой задачей h3_context_ir.

task.content.url

string

URL сгенерированного MP4 с ограниченным сроком действия. Запросите ещё раз, чтобы получить обновлённый URL.

task.duration

number

Длительность сгенерированного видео в секундах.

task.error

object

Детали ошибки, когда статус — failed; содержит code и message.

task.id

string

ID задачи.

task.model

string

Модель, использованная для задачи.

task.ratio

string

Фактическое соотношение сторон сгенерированного видео.

task.resolution

string

Разрешение сгенерированного видео.

task.status

string

Статус задачи. Варианты: queued, running, succeeded, failed, cancelled, expired.

task.task_type

string

Тип задачи.

task.usage

object

Использование, зафиксированное для задачи.

task.usage.completion_tokens

integer

task.usage.input_image_count

integer

task.usage.input_seconds

number

task.usage.output_seconds

number

task.usage.prompt_tokens

integer

task.usage.total_seconds

number

task.usage.total_tokens

integer

## Примеры

### Входы
    
    
    {
      "content": [
        {
          "text": "A single red maple leaf resting on a plain white background.",
          "type": "text"
        }
      ],
      "duration": 5,
      "ratio": "16:9",
      "resolution": "768P"
    }
    

### Выходы
    
    
    {
      "task": {
        "content": {
          "url": "https://example.invalid/minimax/minimax-h3/generated.mp4"
        },
        "duration": 6,
        "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
        "model": "MiniMax-H3",
        "ratio": "16:9",
        "resolution": "768P",
        "status": "succeeded",
        "usage": {
          "output_seconds": 6,
          "total_seconds": 6
        }
      }
    }
    

**MP4 содержит сгенерированную звуковую дорожку.** H3 является омнимодальной моделью: голос, звуковые эффекты и музыка синтезируются вместе с картинкой за один прямой проход, а не накладываются после, и результат представляет собой один MP4 с нативным стереозвуком. Ничто в теле запроса выше не отключает это: документированные поля это содержимое промпта, `duration`, `ratio`, `resolution`, `seed`, `aigc_watermark` и `callback_url`, и ни одно из них не выбирает рендер без звука. Поэтому конвейер, который собирается наложить собственную озвучку на клип, должен сначала выключить звук или удалить возвращённую дорожку, иначе он смикширует поверх клипа, который уже говорит. Именно промпт управляет аудио: описывайте диалоги, звуковые эффекты и музыку в том же блоке промпта, что и кадр. О том, как его составить, см. в [руководстве по промптам MiniMax H3](https://docs.comfy.org/ru/tutorials/video/minimax/minimax-h3-prompt-guide), а о том, что модель делает в ComfyUI, см. в [обзоре MiniMax H3](https://docs.comfy.org/ru/tutorials/video/minimax/minimax-h3). URL видео истекает. Router переразмещает MP4 и возвращает подписанный Comfy URL, действительный 12 часов, а если переразмещение не удаётся, отдаёт собственную ссылку MiniMax с более коротким сроком действия. Описание `task.content.url` в схеме ответа выше говорит запросить повторно, чтобы получить обновлённый URL: это формулировка самого MiniMax для их API, перенесённая без изменений, и Router не предоставляет маршрут MiniMax для запроса задачи. Повторное чтение маршрута результата запроса, находящегося в очереди, возвращает сохранённый документ результата, пока запрос [хранится в течение 24 часов после завершения](https://docs.comfy.org/ru/development/comfy-router/queue#%D0%B8%D0%B4%D0%B5%D0%BC%D0%BF%D0%BE%D1%82%D0%B5%D0%BD%D1%82%D0%BD%D0%BE%D1%81%D1%82%D1%8C-%D0%B8-%D0%B2%D1%8B%D1%81%D1%82%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81%D1%87%D0%B5%D1%82%D0%BE%D0%B2), но ничто не указывает, что такое чтение создаёт заново подписанный URL. Скачивайте MP4 сразу, а не сохраняйте ссылку.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/minimax/minimax-h3/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/minimax/minimax-h3/code)

[Изображение MiniMax H3](https://docs.comfy.org/ru/development/comfy-router/models/minimax/minimax-h3-image/code)[GPT 4.1 Mini](https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-4-1-mini/code)
