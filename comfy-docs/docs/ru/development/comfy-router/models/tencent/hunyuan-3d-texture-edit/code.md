---
url: https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-3d-texture-edit/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Hunyuan 3D Texture Edit \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:58.931199+00:00
---

# Использовать Hunyuan 3D Texture Edit с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-3d-texture-edit/code/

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

# Использовать Hunyuan 3D Texture Edit с Comfy Router

Копировать страницуКопировать страницу

Вызов tencent/hunyuan-3d-texture-edit через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `tencent/hunyuan-3d-texture-edit`, предоставляемого Comfy Router от Tencent. **Вход:** 3D, текст · **Выход:** 3D

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. В сниппетах Python и TypeScript используются Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL делает тот же вызов по обычному HTTP. **ID модели:** `tencent/hunyuan-3d-texture-edit` **Эндпоинт:** `POST https://api.comfy.org/v2/models/tencent/hunyuan-3d-texture-edit`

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
            "tencent/hunyuan-3d-texture-edit",
            {
                "File3D": {
                    "Type": "FBX",
                    "Url": "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx",
                },
                "Prompt": "a kitten",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("tencent/hunyuan-3d-texture-edit", {
      File3D: {
        Type: "FBX",
        Url: "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx",
      },
      Prompt: "a kitten",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tencent/hunyuan-3d-texture-edit \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"File3D\": {\"Type\":\"FBX\",\"Url\":\"https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx\"}, \"Prompt\": \"a kitten\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/tencent/hunyuan-3d-texture-edit/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "tencent/hunyuan-3d-texture-edit",
                {
                    "File3D": {
                        "Type": "FBX",
                        "Url": "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx",
                    },
                    "Prompt": "a kitten",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("tencent/hunyuan-3d-texture-edit", {
      File3D: {
        Type: "FBX",
        Url: "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx",
      },
      Prompt: "a kitten",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/tencent/hunyuan-3d-texture-edit/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"File3D\": {\"Type\":\"FBX\",\"Url\":\"https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx\"}, \"Prompt\": \"a kitten\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hunyuan-3d-texture-edit/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/tencent/hunyuan-3d-texture-edit/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

EnablePBR

boolean

Включать ли параметр PBR-текстуры. Поддерживается только при использовании Prompt.

File3D

object

обязательно

Входной 3D-файл для редактирования текстуры

File3D.Type

string

обязательно

Тип формата 3D-файлаВозможные значения: `FBX`

File3D.Url

string (uri)

обязательно

URL 3D-файла, текстура которого редактируетсяФормат: `uri`

Image

object

Референсное изображение: данные Base64 или URL изображения

Image.Base64

string

Изображение в кодировке Base64. Разрешение от 128 до 4096 по каждой стороне, размер Base64 после преобразования менее 10 МБ. Форматы: jpg, jpeg, png.

Image.Url

string (uri)

URL изображения. Если указаны и Base64, и Url, приоритет имеет Url.Формат: `uri`

Prompt

string

Описывает редактирование текстуры. Требуется либо Image, либо Prompt; они не могут использоваться вместе.

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/tencent/hunyuan-3d-texture-edit/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

Response

object

обязательно

Response.ErrorCode

string

Код ошибки Tencent, по документации равный пустой строке при отсутствии ошибки. Router не читает его, если присутствует `Status`.

Response.ErrorMessage

string

Сообщение об ошибке Tencent, по документации равное пустой строке при отсутствии ошибки. Router не читает его, если присутствует `Status`.

Response.RequestId

string

Собственный идентификатор запроса Tencent для обращения в Tencent при устранении неполадок. Это не ID задачи и не ресурс.

Response.ResultFile3Ds

object[]

обязательно

Сгенерированные 3D-файлы завершённой задачи. Присутствуют и не пусты в документе, который возвращает Router; хотя бы одна запись содержит `Url`, по которому можно скачать файл. Ссылки принадлежат Tencent и по документации действительны 24 часа.

Response.ResultFile3Ds[].PreviewImageUrl

string (uri)

URL изображения предварительного просмотраФормат: `uri`

Response.ResultFile3Ds[].Type

string

Формат файла. Завершённая задача может вернуть несколько записей в произвольном порядке, и не каждая запись является сеткой: замечено, что операции UV и smart-topology возвращают сетки OBJ, GLB и FBX вместе с IMAGE (текстурой PNG). Выбирайте запись по `Type`, а не по положению. Это намеренно не enum: приведённые значения лишь те, что наблюдались, этот компонент используется совместно с операциями, вывод которых никогда не наблюдался (part, texture-edit), а схема вывода носит описательный характер, поэтому значение, которого нет в списке и которое возвращает Tencent, не должно превращать корректный результат в нарушение схемы.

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
        "Type": "FBX",
        "Url": "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx"
      },
      "Prompt": "a kitten"
    }
    

### Выходы
    
    
    {
      "Response": {
        "ErrorCode": "",
        "ErrorMessage": "",
        "RequestId": "9a1c0d4e-77b2-4e0c-8f2e-2f9a1c0d4e77",
        "ResultFile3Ds": [
          {
            "PreviewImageUrl": "https://example.invalid/tencent/hunyuan-3d-texture-edit/preview.png",
            "Type": "GLB",
            "Url": "https://example.invalid/tencent/hunyuan-3d-texture-edit/retextured.glb"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/tencent/hunyuan-3d-texture-edit/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/tencent/hunyuan-3d-texture-edit/code)

[Hunyuan 3D Smart Topology](https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-3d-smart-topology/code)[Hunyuan 3D Uv](https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-3d-uv/code)
