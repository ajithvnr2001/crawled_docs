---
url: https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-3d-smart-topology/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Hunyuan 3D Smart Topology \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:58.853025+00:00
---

# Использовать Hunyuan 3D Smart Topology с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-3d-smart-topology/code/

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



Tencent

# Использовать Hunyuan 3D Smart Topology с Comfy Router

Копировать страницуКопировать страницу

Вызов tencent/hunyuan-3d-smart-topology через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `tencent/hunyuan-3d-smart-topology`, предоставляемого через Comfy Router от Tencent. **Вход:** 3D · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `tencent/hunyuan-3d-smart-topology` **Эндпоинт:** `POST https://api.comfy.org/v2/models/tencent/hunyuan-3d-smart-topology`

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
            "tencent/hunyuan-3d-smart-topology",
            {
                "File3D": {
                    "Type": "GLB",
                    "Url": "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("tencent/hunyuan-3d-smart-topology", {
      File3D: {
        Type: "GLB",
        Url: "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tencent/hunyuan-3d-smart-topology \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"File3D\": {\"Type\":\"GLB\",\"Url\":\"https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb\"}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/tencent/hunyuan-3d-smart-topology/requests`. Router отвечает `201` с `request_id` сразу после приёма запуска, а результат забирается, когда он готов, из этого или из другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "tencent/hunyuan-3d-smart-topology",
                {
                    "File3D": {
                        "Type": "GLB",
                        "Url": "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb",
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте до завершения запроса, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("tencent/hunyuan-3d-smart-topology", {
      File3D: {
        Type: "GLB",
        Url: "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb",
      },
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
    curl https://api.comfy.org/v2/models/tencent/hunyuan-3d-smart-topology/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"File3D\": {\"Type\":\"GLB\",\"Url\":\"https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hunyuan-3d-smart-topology/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение результата. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/tencent/hunyuan-3d-smart-topology/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

FaceLevel

string

Уровень сокращения полигонов.Возможные значения: `high`, `medium`, `low`

File3D

object

обязательно

Входной 3D-файл для smart topology

File3D.Type

string

обязательно

Тип формата 3D-файлаВозможные значения: `OBJ`, `GLB`

File3D.Url

string (uri)

обязательно

URL 3D-файла для ретопологииФормат: `uri`

PolygonType

string

Тип полигонов выходной сетки. По умолчанию: triangle.Возможные значения: `triangle`, `quadrilateral`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/tencent/hunyuan-3d-smart-topology/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

Response

object

обязательно

Response.ErrorCode

string

Код ошибки Tencent; по документации пустая строка, когда ошибки нет. Router не читает его, как только присутствует `Status`.

Response.ErrorMessage

string

Сообщение об ошибке Tencent; по документации пустая строка, когда ошибки нет. Router не читает его, как только присутствует `Status`.

Response.RequestId

string

Собственный идентификатор запроса Tencent для разбора проблем вместе с Tencent. Это не ID задачи и не ассет.

Response.ResultFile3Ds

object[]

обязательно

Сгенерированные 3D-файлы завершённой задачи. Присутствуют и непусты в документе, который возвращает Router; хотя бы один элемент содержит загружаемый `Url`. Ссылки принадлежат Tencent и по документации действительны 24 часа.

Response.ResultFile3Ds[].PreviewImageUrl

string (uri)

URL изображения предварительного просмотраФормат: `uri`

Response.ResultFile3Ds[].Type

string

Формат файла. Завершённая задача может вернуть несколько элементов в произвольном порядке, и не каждый элемент является сеткой: замечено, что операции UV и smart topology возвращают сетки OBJ, GLB и FBX рядом с IMAGE (текстурой PNG). Выбирайте элемент по `Type`, а не по положению. Намеренно не enum: перечисленные значения это только наблюдённые, компонент используется совместно с операциями, чей вывод никогда не наблюдался (part, texture-edit), а схема вывода описательная, поэтому не перечисленное значение, которое вернёт Tencent, не должно превращать корректный результат в нарушение схемы.

Response.ResultFile3Ds[].Url

string (uri)

URL файла (действителен 24 часа)Формат: `uri`

Response.Status

string

обязательно

Возможные значения: `DONE`

## Примеры

### Входы
    
    
    {
      "File3D": {
        "Type": "GLB",
        "Url": "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb"
      }
    }
    

### Выходы
    
    
    {
      "Response": {
        "ErrorCode": "",
        "ErrorMessage": "",
        "RequestId": "9a1c0d4e-77b2-4e0c-8f2e-2f9a1c0d4e77",
        "ResultFile3Ds": [
          {
            "PreviewImageUrl": "https://example.invalid/tencent/hunyuan-3d-smart-topology/preview.png",
            "Type": "GLB",
            "Url": "https://example.invalid/tencent/hunyuan-3d-smart-topology/retopologised.glb"
          }
        ],
        "Status": "DONE"
      }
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/tencent/hunyuan-3d-smart-topology/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/tencent/hunyuan-3d-smart-topology/code)

[Hunyuan 3D Part](https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-3d-part/code)[Hunyuan 3D Texture Edit](https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-3d-texture-edit/code)
