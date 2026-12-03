---
url: https://docs.comfy.org/ru/development/comfy-router/models/cartwheel/swing-choreo/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Swing Choreo \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:36.795152+00:00
---

# Использовать Swing Choreo с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/cartwheel/swing-choreo/code/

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



Cartwheel

# Использовать Swing Choreo с Comfy Router

Копировать страницуКопировать страницу

Вызов cartwheel/swing-choreo через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `cartwheel/swing-choreo`, предоставляемый Comfy Router от Cartwheel. **Вход:** текст · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по обычному HTTP. **ID модели:** `cartwheel/swing-choreo` **Эндпоинт:** `POST https://api.comfy.org/v2/models/cartwheel/swing-choreo`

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
            "cartwheel/swing-choreo",
            {
                "exportSettings": {
                    "characterID": "char-upload-MHR",
                    "exportType": "glb",
                    "forward": "-Z",
                    "frameRate": 30,
                    "frameStepSize": 1,
                    "up": "Y",
                },
                "prompts": ["two dancers spin and bow"],
                "swingChoreoProperties": {
                    "duration": 8,
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("cartwheel/swing-choreo", {
      exportSettings: {
        characterID: "char-upload-MHR",
        exportType: "glb",
        forward: "-Z",
        frameRate: 30,
        frameStepSize: 1,
        up: "Y",
      },
      prompts: ["two dancers spin and bow"],
      swingChoreoProperties: {
        duration: 8,
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/cartwheel/swing-choreo \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"exportSettings\": {\"characterID\":\"char-upload-MHR\",\"exportType\":\"glb\",\"forward\":\"-Z\",\"frameRate\":30,\"frameStepSize\":1,\"up\":\"Y\"}, \"prompts\": [\"two dancers spin and bow\"], \"swingChoreoProperties\": {\"duration\":8}}"
    

Тот же текст запроса, отправленный на `POST https://api.comfy.org/v2/models/cartwheel/swing-choreo/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. В разделе [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описаны статус, отмена и получение результата.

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
                "cartwheel/swing-choreo",
                {
                    "exportSettings": {
                        "characterID": "char-upload-MHR",
                        "exportType": "glb",
                        "forward": "-Z",
                        "frameRate": 30,
                        "frameStepSize": 1,
                        "up": "Y",
                    },
                    "prompts": ["two dancers spin and bow"],
                    "swingChoreoProperties": {
                        "duration": 8,
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственная полезная нагрузка провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("cartwheel/swing-choreo", {
      exportSettings: {
        characterID: "char-upload-MHR",
        exportType: "glb",
        forward: "-Z",
        frameRate: 30,
        frameStepSize: 1,
        up: "Y",
      },
      prompts: ["two dancers spin and bow"],
      swingChoreoProperties: {
        duration: 8,
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/cartwheel/swing-choreo/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"exportSettings\": {\"characterID\":\"char-upload-MHR\",\"exportType\":\"glb\",\"forward\":\"-Z\",\"frameRate\":30,\"frameStepSize\":1,\"up\":\"Y\"}, \"prompts\": [\"two dancers spin and bow\"], \"swingChoreoProperties\": {\"duration\":8}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанный в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/cartwheel/swing-choreo/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока она ещё выполняется.
    curl https://api.comfy.org/v2/models/cartwheel/swing-choreo/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

exportSettings

object

обязательно

Формат экспорта сгенерированного движения.

exportSettings.characterID

string

обязательно

Персонаж, на которого экспортируется движение, например `char-upload-MHR`.

exportSettings.exportType

string

обязательно

Формат экспорта, например `glb` или `fbx-blender`.

exportSettings.forward

string

обязательно

Направление вперед, например `-Z`.

exportSettings.frameRate

number

обязательно

Частота кадров при экспорте, например 24, 30, 60 или 120.

exportSettings.frameStepSize

number

обязательно

Размер шага кадров, обычно 1.

exportSettings.includeMesh

boolean

Включает сетку персонажа в экспорт.

exportSettings.keyframeCleaning

string

`none`, `reduce` или `simplify`.

exportSettings.moveInPlace

boolean

Удерживает персонажа на месте.

exportSettings.restPose

boolean

Добавляет позу покоя как кадр 0. По умолчанию true.

exportSettings.up

string

обязательно

Направление вверх, например `Y`.

prompts

string[]

обязательно

Ровно один промпт, содержащий хотя бы один непробельный символ.

requestedModel

string

Пропустите его или отправьте null при использовании Comfy Router; идентификатор модели выбирает `swing_choreo`.

swingChoreoProperties

object

обязательно

Настройки Swing Choreo.

swingChoreoProperties.duration

integer

обязательно

Длительность сцены в целых секундах, от 5 до 15.Диапазон: от `5` до `15`

Сгенерировано из схемы, которую Router отдает по адресу `GET /v2/models/cartwheel/swing-choreo/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдет до провайдера.

### Выходы

items

object[]

Одно сгенерированное движение с экспортами его актеров.

items[].cameraFbxURL

string

Записанный FBX камеры, действителен 1 час.

items[].durationSeconds

number

Запланированная длительность сцены Swing Choreo в секундах, например 7.416667. Она может отличаться от запрошенной длительности.

items[].errorMessage

string

items[].exportFilenames

string[]

items[].exportURLs

string[]

Один экспорт на актера, в порядке актеров. Действителен 1 час.

items[].jobID

string

items[].outputs

object[]

Актеры Swing Choreo по порядку.

items[].outputs[].actorIndex

integer

items[].outputs[].bvhURL

string

items[].outputs[].exportFilename

string

items[].outputs[].exportURL

string

items[].outputs[].mhrFbxURL

string

items[].sourceVideoMediaID

string

items[].status

string

`QUEUED`, `GENERATING`, `COMPLETED`, `FAILED` или `FLAGGED`.

items[].studioPreviewURL

string

MP4-предпросмотр, действителен 12 часов.

items[].title

string

nextToken

string

Присутствует, когда есть дополнительные страницы.

## Примеры

### Входы
    
    
    {
      "exportSettings": {
        "characterID": "char-upload-MHR",
        "exportType": "glb",
        "forward": "-Z",
        "frameRate": 30,
        "frameStepSize": 1,
        "up": "Y"
      },
      "prompts": [
        "two dancers spin and bow"
      ],
      "swingChoreoProperties": {
        "duration": 8
      }
    }
    

### Выходы
    
    
    {
      "items": [
        {
          "exportFilenames": [
            "actor0.glb"
          ],
          "exportURLs": [
            "https://example.invalid/cartwheel/actor0.glb"
          ],
          "jobID": "job-1",
          "status": "COMPLETED",
          "studioPreviewURL": "https://example.invalid/cartwheel/preview.mp4",
          "title": "a person waves with the right hand"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/cartwheel/swing-choreo/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/cartwheel/swing-choreo/code)

[Omnihuman 2.0](https://docs.comfy.org/ru/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code)[Swing Sketch](https://docs.comfy.org/ru/development/comfy-router/models/cartwheel/swing-sketch/code)
