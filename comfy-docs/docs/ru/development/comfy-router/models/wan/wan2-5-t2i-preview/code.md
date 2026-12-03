---
url: https://docs.comfy.org/ru/development/comfy-router/models/wan/wan2-5-t2i-preview/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Wan 2.5 T2I Preview \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:03.278672+00:00
---

# Использовать Wan 2.5 T2I Preview с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/wan/wan2-5-t2i-preview/code/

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

# Использовать Wan 2.5 T2I Preview с Comfy Router

Копировать страницуКопировать страницу

Вызовите wan/wan2.5-t2i-preview через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для модели `wan/wan2.5-t2i-preview`, предоставляемой Comfy Router от Wan. **Вход:** текст · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`), а фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `wan/wan2.5-t2i-preview` **Эндпоинт:** `POST https://api.comfy.org/v2/models/wan/wan2.5-t2i-preview`

  * Дождаться результата

  * Очередь и сбор результата позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "wan/wan2.5-t2i-preview",
            {
                "input": {
                    "prompt": "A single red maple leaf on a plain white background.",
                },
                "parameters": {
                    "n": 1,
                    "size": "1280*1280",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("wan/wan2.5-t2i-preview", {
      input: {
        prompt: "A single red maple leaf on a plain white background.",
      },
      parameters: {
        n: 1,
        size: "1280*1280",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/wan/wan2.5-t2i-preview \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"prompt\":\"A single red maple leaf on a plain white background.\"}, \"parameters\": {\"n\":1,\"size\":\"1280*1280\"}}"
    

То же тело, отправленное на `POST https://api.comfy.org/v2/models/wan/wan2.5-t2i-preview/requests`. Router отвечает `201` с `request_id` сразу после того, как запуск принят, а результат собирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и сбор результата.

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
                "wan/wan2.5-t2i-preview",
                {
                    "input": {
                        "prompt": "A single red maple leaf on a plain white background.",
                    },
                    "parameters": {
                        "n": 1,
                        "size": "1280*1280",
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("wan/wan2.5-t2i-preview", {
      input: {
        prompt: "A single red maple leaf on a plain white background.",
      },
      parameters: {
        n: 1,
        size: "1280*1280",
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/wan/wan2.5-t2i-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"prompt\":\"A single red maple leaf on a plain white background.\"}, \"parameters\": {\"n\":1,\"size\":\"1280*1280\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/wan/wan2.5-t2i-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Сбор результата. 200 с нативным выводом модели, 202 с телом статуса, пока он ещё выполняется.
    curl https://api.comfy.org/v2/models/wan/wan2.5-t2i-preview/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Введите базовую информацию: промпты и т. п.

input.negative_prompt

string

Негативный промпт: описывает содержимое, которое вы не хотите видеть на изображении. После 500 символов модель усекает его, а не отклоняет запрос. Он учитывается в том же бюджете ввода, что и промпт.

input.prompt

string

обязательно

Позитивный промпт: описывает ожидаемые элементы изображения и визуальные особенности. Поддерживает китайский и английский языки. После 2,000 символов модель усекает промпт, а не отклоняет запрос. Провайдер отклоняет запрос, если промпт и negative_prompt вместе длиннее примерно 60,850 байт текста UTF-8 (около 20,000 китайских символов), возвращая InvalidParameter `Range of input length should be [1, 61440]`.

model

string

ID модели, которую нужно вызвать для генерации изображения из текста. НЕ ограничен в этом компоненте: Comfy Router заполняет его из сегмента пути `{model}` запроса `POST /v2/models/wan/{model}`. Прямой вызов v1 `POST /proxy/wan/api/v1/services/aigc/text2image/image-synthesis` ДОЛЖЕН передавать его, а перечисление допустимых написаний находится в собственном компоненте этой операции, `WanImageGenerationRequest`.

parameters

object

Параметры обработки изображения

parameters.n

integer

по умолчанию:"4"

Количество сгенерированных изображений. Диапазон 1-4, по умолчанию 4Диапазон: от `1` до `4`

parameters.prompt_extend

boolean

по умолчанию:"true"

Включить интеллектуальное переписывание промпта. По умолчанию true

parameters.seed

integer

Сид случайных чисел для управления случайностью. Диапазон [0, 2147483647]Диапазон: от `0` до `2147483647`

parameters.size

string

по умолчанию:"\"1280*1280\""

Разрешение выходного изображения в формате ширина _высота. По умолчанию 1280_ 1280\. API принимает площадь в пикселях от 1638400 (1280 _1280) до 2073600 (1440_ 1440) при соотношении сторон от 1:4 до 4:1, поэтому 768*2700 допустимо

parameters.watermark

boolean

по умолчанию:"false"

Добавлять ли логотип-водяной знак в правом нижнем углу

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/wan/wan2.5-t2i-preview/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

output

object

обязательно

output.actual_prompt

string

Фактический промпт после интеллектуальной перезаписи (для задач с видео)

output.check_audio

string

URL аудио для задач I2V с генерацией аудио

output.code

string

Код ошибки для неудачного запроса (не возвращается, если запрос выполнен успешно)

output.end_time

string

Время завершения задачи

output.message

string

Подробная информация о неудачном запросе (не возвращается, если запрос выполнен успешно)

output.orig_prompt

string

Исходный промпт на входе (для задач с видео)

output.results

object[]

Список результатов задач для задач генерации изображений

output.results[].actual_prompt

string

Фактический промпт после интеллектуальной перезаписи (если включено)

output.results[].code

string

Код ошибки изображения (возвращается, если часть задач завершилась с ошибкой)

output.results[].message

string

Информация об ошибке изображения (возвращается, если часть задач завершилась с ошибкой)

output.results[].orig_prompt

string

Исходный промпт на входе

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

Идентификатор задачи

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

Общее количество задач

output.task_status

string

обязательно

Статус задачиВозможные значения: `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELED`, `UNKNOWN`

output.video_url

string

URL видео для завершённых задач генерации видео. Срок действия ссылки: 24 часа

request_id

string

обязательно

Уникальный идентификатор запроса

usage

object

Статистика выходной информации. Учитываются только успешные результаты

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

Длительность входного видео в секундах, 0.0 при отсутствии видео на входе (задачи wan3.0-video)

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

Код ошибки для неудачного запроса, возвращается на КОРНЕВОМ уровне конверта, а не в `output` (не возвращается, если запрос выполнен успешно).

message

string

Подробная информация о неудачном запросе, возвращается на КОРНЕВОМ уровне конверта, а не в `output` (не возвращается, если запрос выполнен успешно). Проверяйте это поле перед тем, как обращаться к `output.message`.

## Примеры

### Входы
    
    
    {
      "input": {
        "prompt": "A single red maple leaf on a plain white background."
      },
      "parameters": {
        "n": 1,
        "size": "1280*1280"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/wan/wan2-5-t2i-preview/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/wan/wan2-5-t2i-preview/code)

[Wan 2.5 I2V Preview](https://docs.comfy.org/ru/development/comfy-router/models/wan/wan2-5-i2v-preview/code)[Wan 2.5 T2V Preview](https://docs.comfy.org/ru/development/comfy-router/models/wan/wan2-5-t2v-preview/code)
