---
url: https://docs.comfy.org/ru/development/comfy-router/models/ltx/ltx-2-5-fast/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c LTX 2.5 Fast \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:45.268786+00:00
---

# Использовать LTX 2.5 Fast с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/ltx/ltx-2-5-fast/code/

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



LTX

# Использовать LTX 2.5 Fast с Comfy Router

Копировать страницуКопировать страницу

Вызов ltx/ltx-2-5-fast через Comfy Router: эндпоинт, форма запроса и ответ, возвращаемый Router.

Копировать страницуКопировать страницу

Справочник по API для `ltx/ltx-2-5-fast`, предоставляемого Comfy Router от LTX. **Вход:** Текст · **Выход:** Видео + Аудио

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL это тот же вызов напрямую по HTTP. **ID модели:** `ltx/ltx-2-5-fast` **Эндпоинт:** `POST https://api.comfy.org/v2/models/ltx/ltx-2-5-fast`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "ltx/ltx-2-5-fast",
            {
                "duration": 2,
                "fps": 24,
                "generate_audio": False,
                "prompt": "A single red maple leaf resting on a plain white background.",
                "resolution": "1280x720",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("ltx/ltx-2-5-fast", {
      duration: 2,
      fps: 24,
      generate_audio: false,
      prompt: "A single red maple leaf resting on a plain white background.",
      resolution: "1280x720",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/ltx/ltx-2-5-fast \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 2, \"fps\": 24, \"generate_audio\": false, \"prompt\": \"A single red maple leaf resting on a plain white background.\", \"resolution\": \"1280x720\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/ltx/ltx-2-5-fast/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "ltx/ltx-2-5-fast",
                {
                    "duration": 2,
                    "fps": 24,
                    "generate_audio": False,
                    "prompt": "A single red maple leaf resting on a plain white background.",
                    "resolution": "1280x720",
                },
            )
            print("request_id:", handle.request_id)  # вместе с model ID это всё, что нужно другому процессу
    
            # Опрашивать до завершения запроса, выжидая Retry-After, который называет сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("ltx/ltx-2-5-fast", {
      duration: 2,
      fps: 24,
      generate_audio: false,
      prompt: "A single red maple leaf resting on a plain white background.",
      resolution: "1280x720",
    });
    console.log("requestId:", handle.requestId); // вместе с model ID это всё, что нужно другому процессу
    
    // Опрашивать до завершения запроса, выжидая Retry-After, который называет сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/ltx/ltx-2-5-fast/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 2, \"fps\": 24, \"generate_audio\": false, \"prompt\": \"A single red maple leaf resting on a plain white background.\", \"resolution\": \"1280x720\"}"
    
    # 2. Опрашивать до статуса COMPLETED, выжидая Retry-After секунд, которые называет каждый ответ.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ltx/ltx-2-5-fast/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/ltx/ltx-2-5-fast/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

duration

integer

обязательно

Длительность видео в секундах (максимум зависит от разрешения и частоты кадров)Возможные значения: `2`, `3`, `4`, `5`, `6`, `8`, `10`, `12`, `14`, `16`, `18`, `20`

fps

integer

по умолчанию:"25"

Частота кадров в кадрах в секундуВозможные значения: `24`, `25`, `48`, `50`

generate_audio

boolean

по умолчанию:"true"

Генерировать аудио для видео

model

string

Модель для генерации. В маршруте Comfy Router `POST /v2/models/ltx/{model}` это поле передаётся из пути и может быть опущено. Написания, которые LTX обслуживает в этой операции (набор, который Comfy Router адресует как `ltx/<model>`), это ltx-2-5-fast и ltx-2-5-pro; они выписаны здесь, а не ограничены перечислением, по причине, указанной в комментарии выше. Какие разрешения допускает каждое из них, определяется матрицей `x-comfy-model-resolutions` у свойства `resolution` ниже.

prompt

string

обязательно

Текстовый промпт, описывающий желаемое содержимое видео

resolution

string

обязательно

Разрешение выходного видео. Перечисление представляет собой объединение по всем моделям; поддерживаемый набор зависит от модели. Поддерживаемые пары: ltx-2-5-fast: 1280x720, 720x1280, 1920x1080, 1080x1920, 2560x1440, 1440x2560, 3840x2160, 2160x3840; ltx-2-5-pro: 1280x720, 720x1280, 1920x1080, 1080x1920. Другие пары (модель, разрешение) не поддерживаются; маршруты v2 отклоняют их с кодом 400. Та же матрица публикуется в машиночитаемом виде в расширении x-comfy-model-resolutions этого свойства.Возможные значения: `1280x720`, `720x1280`, `1920x1080`, `1080x1920`, `2560x1440`, `1440x2560`, `3840x2160`, `2160x3840`

Создано на основе схемы, которую Router предоставляет по адресу `GET /v2/models/ltx/ltx-2-5-fast/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос достигнет провайдера.

### Выходы

completed_at

string

Метка времени завершения задачи (ISO 8601)

created_at

string

Метка времени создания задачи (ISO 8601)

error

object

Присутствует, когда статус равен failed

error.message

string

error.type

string

id

string

Уникальный идентификатор задачи

result

object

Присутствует, когда статус равен completed; URL результатов истекают через 24 часа после завершения

result.video_url

string

URL сгенерированного видео

status

string

Статус задачи (pending, processing, completed, failed)

## Примеры

### Входы
    
    
    {
      "duration": 2,
      "fps": 24,
      "generate_audio": false,
      "prompt": "A single red maple leaf resting on a plain white background.",
      "resolution": "1280x720"
    }
    

### Выходы
    
    
    {
      "completed_at": "2026-01-01T00:02:10Z",
      "created_at": "2026-01-01T00:00:00Z",
      "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
      "result": {
        "video_url": "https://example.invalid/ltx/generated.mp4"
      },
      "status": "completed"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/ltx/ltx-2-5-fast/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/ltx/ltx-2-5-fast/code)

[Krea 3](https://docs.comfy.org/ru/development/comfy-router/models/krea/krea-3/code)[LTX 2.5 Pro](https://docs.comfy.org/ru/development/comfy-router/models/ltx/ltx-2-5-pro/code)
