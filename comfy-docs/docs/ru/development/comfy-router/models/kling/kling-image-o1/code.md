---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-image-o1/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kling Image O1 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:44.127305+00:00
---

# Использовать Kling Image O1 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-image-o1/code/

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



Kling

# Использовать Kling Image O1 с Comfy Router

Копировать страницуКопировать страницу

Вызов kling/kling-image-o1 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/kling-image-o1`, предоставляемого Comfy Router от Kling. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов по «сырому» HTTP. **ID модели:** `kling/kling-image-o1` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/kling-image-o1`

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
            "kling/kling-image-o1",
            {
                "aspect_ratio": "1:1",
                "n": 1,
                "prompt": "A watercolour koi pond at dawn, soft light.",
                "resolution": "1k",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("kling/kling-image-o1", {
      aspect_ratio: "1:1",
      n: 1,
      prompt: "A watercolour koi pond at dawn, soft light.",
      resolution: "1k",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-image-o1 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"1:1\", \"n\": 1, \"prompt\": \"A watercolour koi pond at dawn, soft light.\", \"resolution\": \"1k\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/kling-image-o1/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. Раздел [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "kling/kling-image-o1",
                {
                    "aspect_ratio": "1:1",
                    "n": 1,
                    "prompt": "A watercolour koi pond at dawn, soft light.",
                    "resolution": "1k",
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
    const handle = await comfy.models.submit("kling/kling-image-o1", {
      aspect_ratio: "1:1",
      n: 1,
      prompt: "A watercolour koi pond at dawn, soft light.",
      resolution: "1k",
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
    curl https://api.comfy.org/v2/models/kling/kling-image-o1/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"1:1\", \"n\": 1, \"prompt\": \"A watercolour koi pond at dawn, soft light.\", \"resolution\": \"1k\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-image-o1/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/kling-image-o1/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"auto\""

Соотношение сторон сгенерированных изображений (ширина:высота). auto означает интеллектуальную генерацию изображений на основе входящего содержимого.Возможные значения: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `3:2`, `2:3`, `21:9`, `auto`

callback_url

string (uri)

Адрес уведомления о результате этой задачи. Если он настроен, сервер будет активно уведомлять об изменении статуса задачи. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает от вашего имени.Формат: `uri`

element_list

object[]

Список референсных элементов, настроенных по ID элемента. Сумма референсных элементов и референсных изображений не должна превышать 10.

element_list[].element_id

integer

обязательно

ID элементаФормат: `int64`

external_task_id

string

Пользовательский ID задачи. Должен быть уникальным в пределах одной учётной записи пользователя. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает от вашего имени.

image_list

object[]

Список референсных изображений. Поддерживается передача изображения в кодировке Base64 или по URL изображения (убедитесь в доступности). Поддерживаемые форматы: .jpg/.jpeg/.png. Размер файла не может превышать 10MB. Ширина и высота должны быть не менее 300px, соотношение сторон в пределах 1:2.5 ~ 2.5:1. Сумма референсных элементов и референсных изображений не должна превышать 10.

image_list[].image

string

обязательно

Изображение в кодировке Base64 или URL изображения (убедитесь в доступности)

model_name

string

Имя модели. Опустите его или отправьте null при использовании Comfy Router: модель выбирается по пути запроса. Если имя указано, оно должно соответствовать этому пути.

n

integer

по умолчанию:"1"

Количество сгенерированных изображений. Диапазон значений [1,9].Диапазон: от `1` до `9`

prompt

string

обязательно

Текстовый промпт, который может включать позитивные и негативные описания. Не должен превышать 2 500 символов. Модель Omni реализует различные возможности через промпт с элементами и изображениями. Указывайте изображение в формате <<<>>>, например <<<image_1>>>.

resolution

string

по умолчанию:"\"1k\""

Разрешение генерации изображения. 1k: стандартное 1K, 2k: высокое 2K, 4k: высокое 4K.Возможные значения: `1k`, `2k`, `4k`

result_type

string

по умолчанию:"\"single\""

Определяет, генерировать одно изображение или серию изображений. series не поддерживается для kling-image-o1 (это также то, что использует прокси v1, когда model_name опущен); такой запрос отклоняется с HTTP 400.Возможные значения: `single`, `series`

series_amount

integer

по умолчанию:"4"

Количество изображений в серии. Диапазон значений [2,9].Диапазон: от `2` до `9`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/kling/kling-image-o1/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

code

integer

Код ошибки

data

object

data.created_at

integer

Время создания задачи, Unix-временная метка в миллисекундах

data.task_id

string

ID задачи

data.task_info

object

data.task_info.external_task_id

string

ID задачи, заданный клиентом

data.task_result

object

data.task_result.images

object[]

data.task_result.images[].index

integer

Номер изображения (0-9)

data.task_result.images[].url

string (uri)

URL сгенерированного изображенияФормат: `uri`

data.task_result.result_type

string

Указывает, является ли результат одним изображением или серией изображенийВозможные значения: `single`, `series`

data.task_result.series_images

object[]

Список изображений серии в результате

data.task_result.series_images[].index

integer

Порядковый номер изображения серии

data.task_result.series_images[].url

string (uri)

URL сгенерированного изображенияФормат: `uri`

data.task_status

string

Статус задачиВозможные значения: `submitted`, `processing`, `succeed`, `failed`

data.task_status_msg

string

Информация о статусе задачи; при ошибке отображается причина (например, срабатывание контроля рисков контента на платформе и т. п.)

data.updated_at

integer

Время обновления задачи, Unix-временная метка в миллисекундах

message

string

Сообщение об ошибке

request_id

string

ID запроса

## Примеры

### Входы
    
    
    {
      "aspect_ratio": "1:1",
      "n": 1,
      "prompt": "A watercolour koi pond at dawn, soft light.",
      "resolution": "1k"
    }
    

### Выходы
    
    
    {
      "code": 0,
      "data": {
        "created_at": 1798761600000,
        "task_id": "kling-image-task-3c4d5e6f7a8b",
        "task_result": {
          "images": [
            {
              "index": 0,
              "url": "https://example.invalid/kling/kling-image-o1/generated.png"
            }
          ],
          "result_type": "single"
        },
        "task_status": "succeed",
        "task_status_msg": "",
        "updated_at": 1798761660000
      },
      "message": "SUCCEED",
      "request_id": "6a4b2c80-1e93-4d57-b8f2-05c7e9a3d146"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/kling-image-o1/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/kling-image-o1/code)

[Kling Image 4.0](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-image-4-0/code)[Kling Long Image 4.0](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-long-image-4-0/code)
