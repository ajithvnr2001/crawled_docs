---
url: https://docs.comfy.org/ru/development/comfy-router/models/wan/wan2-5-i2i-preview/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Wan 2.5 I2I Preview \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:03.375252+00:00
---

# Использовать Wan 2.5 I2I Preview с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/wan/wan2-5-i2i-preview/code/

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



Wan

# Использовать Wan 2.5 I2I Preview с Comfy Router

Копировать страницуКопировать страницу

Вызов wan/wan2.5-i2i-preview через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для модели `wan/wan2.5-i2i-preview` от Wan, предоставляемой Comfy Router. **Вход:** изображение, текст · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL это тот же вызов по «сырому» HTTP. **ID модели:** `wan/wan2.5-i2i-preview` **Эндпоинт:** `POST https://api.comfy.org/v2/models/wan/wan2.5-i2i-preview`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "wan/wan2.5-i2i-preview",
            {
                "input": {
                    "images": ["https://example.invalid/red-maple-leaf.png"],
                    "prompt": "Make the leaf golden.",
                },
                "parameters": {
                    "n": 1,
                    "size": "768*768",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("wan/wan2.5-i2i-preview", {
      input: {
        images: ["https://example.invalid/red-maple-leaf.png"],
        prompt: "Make the leaf golden.",
      },
      parameters: {
        n: 1,
        size: "768*768",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/wan/wan2.5-i2i-preview \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"images\":[\"https://example.invalid/red-maple-leaf.png\"],\"prompt\":\"Make the leaf golden.\"}, \"parameters\": {\"n\":1,\"size\":\"768*768\"}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/wan/wan2.5-i2i-preview/requests`. Router отвечает `201` с `request_id` сразу после того, как запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "wan/wan2.5-i2i-preview",
                {
                    "input": {
                        "images": ["https://example.invalid/red-maple-leaf.png"],
                        "prompt": "Make the leaf golden.",
                    },
                    "parameters": {
                        "n": 1,
                        "size": "768*768",
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("wan/wan2.5-i2i-preview", {
      input: {
        images: ["https://example.invalid/red-maple-leaf.png"],
        prompt: "Make the leaf golden.",
      },
      parameters: {
        n: 1,
        size: "768*768",
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/wan/wan2.5-i2i-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"images\":[\"https://example.invalid/red-maple-leaf.png\"],\"prompt\":\"Make the leaf golden.\"}, \"parameters\": {\"n\":1,\"size\":\"768*768\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/wan/wan2.5-i2i-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/wan/wan2.5-i2i-preview/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Введите базовую информацию: промпты, изображения и т. д.

input.images

string[]

обязательно

Массив от 1 до 3 URL изображений для генерации изображение в изображение

input.negative_prompt

string

Негативный промпт, описывающий содержимое, которое вы не хотите видеть на изображении. Он расходует тот же бюджет ввода, что и prompt.

input.prompt

string

обязательно

Позитивный промпт, описывающий ожидаемые элементы изображения и визуальные особенности. Поддерживает китайский и английский языки. Промпт длиннее, чем считывает модель, обрезается, а не отклоняется. Провайдер отклоняет запрос, если prompt и negative_prompt вместе длиннее примерно 60 850 байт текста в UTF-8 (около 20 000 китайских символов), возвращая InvalidParameter `Range of input length should be [1, 61440]`.

model

string

ID модели, вызываемой для генерации изображение в изображение. На этом компоненте НЕ ограничен: Comfy Router заполняет его из сегмента пути `{model}` запроса `POST /v2/models/wan/{model}`. Прямой вызов v1 `POST /proxy/wan/api/v1/services/aigc/image2image/image-synthesis` ОБЯЗАН его передавать, а перечень допустимых написаний находится на компоненте самой этой операции, `WanImage2ImageGenerationRequest`.

parameters

object

Параметры обработки изображения

parameters.n

integer

по умолчанию:"1"

Количество сгенерированных изображений. Диапазон 1-4. Если тело запроса его не содержит, Comfy отправляет провайдеру 1 и выставляет счёт за 1 изображениеДиапазон: от `1` до `4`

parameters.seed

integer

Начальное значение генератора случайных чисел для управления случайностью. Диапазон [0, 2147483647]Диапазон: от `0` до `2147483647`

parameters.size

string

по умолчанию:"\"1280*1280\""

Разрешение выходного изображения в формате ширина _высота. По умолчанию 1280_ 1280\. API принимает площадь в пикселях от 589824 (768 _768) до 1638400 (1280_ 1280) при соотношении сторон от 1:4 до 4:1.

parameters.watermark

boolean

по умолчанию:"false"

Добавлять ли логотип-водяной знак в правом нижнем углу

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/wan/wan2.5-i2i-preview/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос доходит до провайдера.

### Выходы

output

object

обязательно

output.actual_prompt

string

Фактический промпт после интеллектуального переписывания (для задач с видео)

output.check_audio

string

URL аудио для задач I2V с генерацией аудио

output.code

string

Код ошибки для неудачного запроса (не возвращается, если запрос успешен)

output.end_time

string

Время завершения задачи

output.message

string

Подробная информация о неудачном запросе (не возвращается, если запрос успешен)

output.orig_prompt

string

Оригинальный входной промпт (для задач с видео)

output.results

object[]

Список результатов задач для задач генерации изображений

output.results[].actual_prompt

string

Фактический промпт после интеллектуального переписывания (если включено)

output.results[].code

string

Код ошибки изображения (возвращается, когда часть задач завершилась с ошибкой)

output.results[].message

string

Информация об ошибке изображения (возвращается, когда часть задач завершилась с ошибкой)

output.results[].orig_prompt

string

Оригинальный входной промпт

output.results[].url

string

URL-адрес сгенерированного изображения

output.scheduled_time

string

Время выполнения задачи

output.submit_time

string

Время отправки задачи

output.task_id

string

обязательно

ID задачи

output.task_metrics

object

Статистика результатов задач для задач генерации изображений

output.task_metrics.FAILED

integer

Количество задач с ошибкой

output.task_metrics.SUCCEEDED

integer

Количество успешных задач

output.task_metrics.TOTAL

integer

Всего задач

output.task_status

string

обязательно

Статус задачиВозможные значения: `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELED`, `UNKNOWN`

output.video_url

string

URL видео для завершённых задач генерации видео. Срок действия ссылки 24 часа

request_id

string

обязательно

Уникальный идентификатор запроса

usage

object

Статистика выходных данных. Учитываются только успешные результаты

usage.SR

integer

Уровень разрешения видео (задачи I2V и wan3.0-video)

usage.duration

number

Длительность сгенерированного видео в секундах (задачи I2V и wan3.0-video)

usage.fps

integer

Частота кадров сгенерированного видео (задачи wan3.0-video)

usage.image_count

integer

Количество сгенерированных изображений (задачи T2I и I2I)

usage.input_video_duration

number

Длительность входного видео в секундах, 0.0 при отсутствии входного видео (задачи wan3.0-video)

usage.output_video_duration

number

Длительность выходного видео в секундах (задачи wan3.0-video)

usage.ratio

string

Соотношение сторон сгенерированного видео, например 16:9 (задачи wan3.0-video)

usage.size

string

Разрешение изображения (задачи T2I и I2I)

usage.video_count

integer

Количество сгенерированных видео (задачи T2V)

usage.video_duration

number

Длительность сгенерированного видео в секундах (задачи T2V)

usage.video_ratio

string

Соотношение разрешений видео (задачи T2V)

code

string

Код ошибки для неудачного запроса, передаётся в КОРНЕ обёртки, а не внутри `output` (не возвращается, если запрос успешен).

message

string

Подробная информация о неудачном запросе, передаётся в КОРНЕ обёртки, а не внутри `output` (не возвращается, если запрос успешен). Прочитайте это прежде чем обращаться к `output.message`.

## Примеры

### Входы
    
    
    {
      "input": {
        "images": [
          "https://example.invalid/red-maple-leaf.png"
        ],
        "prompt": "Make the leaf golden."
      },
      "parameters": {
        "n": 1,
        "size": "768*768"
      }
    }
    

### Выходы
    
    
    {
      "output": {
        "end_time": "2027-01-01T00:00:12.000Z",
        "results": [
          {
            "actual_prompt": "a single red maple leaf resting on still water, shallow depth of field, soft morning light",
            "orig_prompt": "a single red maple leaf resting on still water",
            "url": "https://example.invalid/wan/generated-1.png"
          },
          {
            "code": "DataInspectionFailed",
            "message": "This candidate was rejected; the task as a whole succeeded.",
            "orig_prompt": "a single red maple leaf resting on still water"
          }
        ],
        "scheduled_time": "2027-01-01T00:00:01.000Z",
        "submit_time": "2027-01-01T00:00:00.000Z",
        "task_id": "0385dc79-5ff8-4d82-bcb6-7c1a9f2e4d60",
        "task_metrics": {
          "FAILED": 1,
          "SUCCEEDED": 1,
          "TOTAL": 2
        },
        "task_status": "SUCCEEDED"
      },
      "request_id": "7574ee8f-38a3-4b1e-9280-11c33ab46e51",
      "usage": {
        "image_count": 1,
        "size": "1280*1280"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/wan/wan2-5-i2i-preview/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/wan/wan2-5-i2i-preview/code)

[HappyHorse 1.1 T2V](https://docs.comfy.org/ru/development/comfy-router/models/wan/happyhorse-1-1-t2v/code)[Wan 2.5 I2V Preview](https://docs.comfy.org/ru/development/comfy-router/models/wan/wan2-5-i2v-preview/code)
