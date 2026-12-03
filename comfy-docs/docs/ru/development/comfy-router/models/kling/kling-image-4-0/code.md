---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-image-4-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kling Image 4.0 \u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:43.804760+00:00
---

# Использовать Kling Image 4.0 в Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-image-4-0/code/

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

# Использовать Kling Image 4.0 в Comfy Router

Копировать страницуКопировать страницу

Вызов kling/kling-image-4.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/kling-image-4.0`, предоставляемый Comfy Router от Kling. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют SDK Comfy (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов напрямую по HTTP. **ID модели:** `kling/kling-image-4.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/kling-image-4.0`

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
            "kling/kling-image-4.0",
            {
                "contents": [
                    {
                        "text": "A knitted fox asleep on a pile of old books, soft window light.",
                        "type": "prompt",
                    },
                ],
                "settings": {
                    "aspect_ratio": "1:1",
                    "n": 1,
                    "resolution": "2k",
                    "result_type": "single",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("kling/kling-image-4.0", {
      contents: [
        {
          text: "A knitted fox asleep on a pile of old books, soft window light.",
          type: "prompt",
        },
      ],
      settings: {
        aspect_ratio: "1:1",
        n: 1,
        resolution: "2k",
        result_type: "single",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-image-4.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"text\":\"A knitted fox asleep on a pile of old books, soft window light.\",\"type\":\"prompt\"}], \"settings\": {\"aspect_ratio\":\"1:1\",\"n\":1,\"resolution\":\"2k\",\"result_type\":\"single\"}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/kling-image-4.0/requests`. Router отвечает `201` с `request_id` сразу после того, как запуск принят, а результат забирается, когда он готов, из этого или любого другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "kling/kling-image-4.0",
                {
                    "contents": [
                        {
                            "text": "A knitted fox asleep on a pile of old books, soft window light.",
                            "type": "prompt",
                        },
                    ],
                    "settings": {
                        "aspect_ratio": "1:1",
                        "n": 1,
                        "resolution": "2k",
                        "result_type": "single",
                    },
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
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("kling/kling-image-4.0", {
      contents: [
        {
          text: "A knitted fox asleep on a pile of old books, soft window light.",
          type: "prompt",
        },
      ],
      settings: {
        aspect_ratio: "1:1",
        n: 1,
        resolution: "2k",
        result_type: "single",
      },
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
    curl https://api.comfy.org/v2/models/kling/kling-image-4.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"text\":\"A knitted fox asleep on a pile of old books, soft window light.\",\"type\":\"prompt\"}], \"settings\": {\"aspect_ratio\":\"1:1\",\"n\":1,\"resolution\":\"2k\",\"result_type\":\"single\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-image-4.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/kling-image-4.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

contents

object[]

обязательно

Промпт и до 10 референсных изображений и элементов.

contents[].element_id

string

ID элемента, когда `type` имеет значение «element». Поддерживаются только элементы с несколькими изображениями.

contents[].id

string

ID референса для этого входа, используется как @id в промпте. Должен быть уникальным в пределах задачи.

contents[].text

string

Текстовый промпт, когда `type` имеет значение «prompt». До 50 000 символов на английском или 21 000 символов на других языках. Ссылайтесь на другие входы через @id.

contents[].type

string

обязательно

Тип входа. Одно из значений: «prompt», «refer_image» или «element». Элемент prompt обязателен. Всего до 10 референсных изображений и элементов.Возможные значения: `prompt`, `refer_image`, `element`

contents[].url

string

URL изображения или данные Base64, когда `type` имеет значение «refer_image». Изображения в форматах .jpg, .jpeg или .png размером до 30 МБ, не менее 300 px по каждой стороне, с соотношением сторон от 2:5 до 5:2.

options

object

Общие настройки, например параметры водяного знака. `options.callback_url` и `options.external_task_id` не поддерживаются в Kling 4.0; Comfy Router отклоняет запрос, в котором любой из них задан внутри `options`. Поля `callback_url` или `external_task_id` верхнего уровня не входят в эту схему и удаляются до того, как запрос дойдёт до Kling.

options.watermark_info

object

Нужно ли одновременно генерировать результаты с водяным знаком. Пользовательские водяные знаки не поддерживаются. Явный `null` рассматривается как отсутствие значения, как это делают проверка Kling 4.0 в /proxy и сам Kling.

options.watermark_info.enabled

boolean

`true` означает сгенерировать результат с водяным знаком, `false` означает не генерировать. По умолчанию `false`.

settings

object

Настройки вывода: тип результата, количество изображений, разрешение и соотношение сторон.

settings.aspect_ratio

string

Соотношение сторон (ширина:высота) сгенерированных изображений. По умолчанию «auto», что соответствует входным данным.Возможные значения: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `3:2`, `2:3`, `21:9`, `auto`

settings.n

integer

Количество независимых изображений в режиме single, от 1 до 9. По умолчанию 1. Игнорируется в режиме series.Диапазон: от `1` до `9`

settings.resolution

string

Разрешение вывода. Одно из значений: «2k», «4k» или «8k». По умолчанию «2k».Возможные значения: `2k`, `4k`, `8k`

settings.result_type

string

Одно из значений: «single» (независимые изображения, количество задаётся через `n`) или «series» (связанный набор, количество задаётся через `series_amount`). По умолчанию «single».Возможные значения: `single`, `series`

settings.series_amount

integer | `auto`

Количество изображений в серии, от 2 до 10, или «auto», чтобы Kling выбрал от 2 до 10 на основе входных данных. По умолчанию 4. Используется только в режиме series.Диапазон: от `2` до `10`

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/kling/kling-image-4.0/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

code

integer

Код ошибки. 0 означает успех.

data

object[]

Задачи, соответствующие запросу.

data[].create_time

integer

Время создания задачи. Unix-временная метка в миллисекундах.Формат: `int64`

data[].external_id

string

Пользовательский ID задачи для этой задачи, если он задан.

data[].id

string

ID задачи.

data[].message

string

Информация о статусе задачи, отображающая причину сбоя при ошибке задачи.

data[].outputs

object[]

Сгенерированные выходы по задаче.

data[].outputs[].duration

string

Длительность сгенерированного видео в секундах.

data[].outputs[].group_id

string

Маркер группировки, присутствует только для сгруппированных изображений.

data[].outputs[].id

string

ID выхода, сгенерированный системой.

data[].outputs[].mp3_duration

string

Длительность сгенерированного аудио MP3 в секундах.

data[].outputs[].mp3_url

string

URL MP3 для сгенерированного аудио (с защитой от прямых ссылок).

data[].outputs[].name

string

Название сгенерированного материала.

data[].outputs[].owned_by

string

Источник материала. “kling” обозначает официальную библиотеку; числа являются ID создателей.

data[].outputs[].status

string

Статус материала. Одно из значений “succeeded” или “deleted”.

data[].outputs[].type

string

Тип содержимого выхода. Одно из значений “video”, “image”, “audio”, “voice” или “element”.

data[].outputs[].url

string

URL сгенерированного результата (с защитой от прямых ссылок). Очищается через 30 дней.

data[].outputs[].watermark_url

string

URL результата с водяным знаком (с защитой от прямых ссылок).

data[].outputs[].wav_duration

string

Длительность сгенерированного аудио WAV в секундах.

data[].outputs[].wav_url

string

URL WAV для сгенерированного аудио (с защитой от прямых ссылок).

data[].status

string

Статус задачи. Одно из значений “submitted”, “processing”, “succeeded” или “failed”.

data[].update_time

integer

Время обновления задачи. Unix-временная метка в миллисекундах.Формат: `int64`

message

string

Сообщение об ошибке.

request_id

string

ID запроса, сгенерированный системой.

## Примеры

### Входы
    
    
    {
      "contents": [
        {
          "text": "A knitted fox asleep on a pile of old books, soft window light.",
          "type": "prompt"
        }
      ],
      "settings": {
        "aspect_ratio": "1:1",
        "n": 1,
        "resolution": "2k",
        "result_type": "single"
      }
    }
    

### Выходы
    
    
    {
      "code": 0,
      "data": [
        {
          "create_time": 1798761600000,
          "id": "kling-v2-task-7c8d9e0f1a2b",
          "message": "",
          "outputs": [
            {
              "duration": "5",
              "id": "kling-v2-output-2b1a0f9e8d7c",
              "type": "video",
              "url": "https://example.invalid/kling/v2/generated.mp4"
            }
          ],
          "status": "succeeded",
          "update_time": 1798761820000
        }
      ],
      "message": "SUCCEED",
      "request_id": "3d7e5c91-0b42-4f68-9a13-8e2c6d4b0a75"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/kling-image-4-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/kling-image-4-0/code)

[Kling 4.0](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-0/code)[Kling Image O1](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-image-o1/code)
