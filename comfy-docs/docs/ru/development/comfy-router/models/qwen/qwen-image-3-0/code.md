---
url: https://docs.comfy.org/ru/development/comfy-router/models/qwen/qwen-image-3-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Qwen Image 3.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:53.137119+00:00
---

# Использовать Qwen Image 3.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/qwen/qwen-image-3-0/code/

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



Qwen

# Использовать Qwen Image 3.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов qwen/qwen-image-3.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `qwen/qwen-image-3.0`, предоставляемой Comfy Router от Qwen. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `qwen/qwen-image-3.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/qwen/qwen-image-3.0`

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
            "qwen/qwen-image-3.0",
            {
                "input": {
                    "messages": [
                        {
                            "content": [
                                {
                                    "text": "A single red maple leaf on a plain white background.",
                                },
                            ],
                            "role": "user",
                        },
                    ],
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("qwen/qwen-image-3.0", {
      input: {
        messages: [
          {
            content: [
              {
                text: "A single red maple leaf on a plain white background.",
              },
            ],
            role: "user",
          },
        ],
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"messages\":[{\"content\":[{\"text\":\"A single red maple leaf on a plain white background.\"}],\"role\":\"user\"}]}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/qwen/qwen-image-3.0/requests`. Router отвечает `201` с `request_id` сразу после того, как запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "qwen/qwen-image-3.0",
                {
                    "input": {
                        "messages": [
                            {
                                "content": [
                                    {
                                        "text": "A single red maple leaf on a plain white background.",
                                    },
                                ],
                                "role": "user",
                            },
                        ],
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать, пока запрос не завершится, выдерживая Retry-After, который называет сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("qwen/qwen-image-3.0", {
      input: {
        messages: [
          {
            content: [
              {
                text: "A single red maple leaf on a plain white background.",
              },
            ],
            role: "user",
          },
        ],
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать, пока запрос не завершится, выдерживая Retry-After, который называет сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"messages\":[{\"content\":[{\"text\":\"A single red maple leaf on a plain white background.\"}],\"role\":\"user\"}]}}"
    
    # 2. Опрашивать, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/qwen/qwen-image-3.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение результата. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Объект параметра input, содержащий сообщения запроса

input.messages

object[]

обязательно

Массив содержимого запроса. Поддерживаются только однораундовые диалоги, поэтому массив должен содержать ровно один объект

input.messages[].content

object[]

обязательно

Массив содержимого сообщения. Для текста в изображение он содержит один текстовый объект; для редактирования изображения: от 1 до 3 объектов изображений и один текстовый объект

input.messages[].content[].image

string

URL или данные входного изображения в кодировке Base64. Для редактирования изображения поддерживается от 1 до 3 изображений

input.messages[].content[].text

string

Положительный промпт, описывающий содержимое, стиль и композицию изображения для генерации или редактирования

input.messages[].role

string

обязательно

Роль отправителя сообщения. Должна иметь значение userВозможные значения: `user`

model

string

ID модели для вызова при мультимодальной генерации и редактировании изображений. Доступные значения: qwen-image-3.0-pro и qwen-image-3.0. Его НЕТ в списке `required` этой схемы, потому что Comfy Router заполняет его из сегмента пути `{model}` в /v2/models/qwen/{model}, поэтому вызывающая сторона Router его опускает; прямой вызов v1 маршрута /proxy/ должен его передавать.

parameters

object

Дополнительные параметры для управления генерацией изображений

parameters.n

integer

по умолчанию:"1"

Количество выходных изображений. Диапазон 1-6, по умолчанию 1Диапазон: от `1` до `6`

parameters.negative_prompt

string

Негативный промпт, описывающий содержимое, которое вы не хотите видеть в изображении

parameters.prompt_extend

boolean

по умолчанию:"true"

Включать ли интеллектуальное переписывание промпта. По умолчанию true

parameters.prompt_extend_mode

string

по умолчанию:"\"direct\""

Метод переписывания промпта: direct (по умолчанию, поддерживается для T2I и I2I) или agent (только T2I)Возможные значения: `direct`, `agent`

parameters.seed

integer

Сид случайного числа для управления случайностью. Диапазон [0, 2147483647]Диапазон: от `0` до `2147483647`

parameters.size

string

Разрешение выходного изображения в формате ширина _высота, например 1024_ 1024\. API принимает площадь в пикселях от 262144 (512 _512) до 6553600 (2560_ 2560) с соотношением сторон от 1:8 до 8:1. Если не указано, модель автоматически рекомендует разрешение на основе промпта

parameters.watermark

boolean

по умолчанию:"false"

Добавлять ли водяной знак. По умолчанию false

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/qwen/qwen-image-3.0/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

code

string

Код ошибки для неудачного запроса (не возвращается, если запрос успешен)

message

string

Подробная информация о неудачном запросе (не возвращается, если запрос успешен)

output

object

Содержит результаты генерации модели

output.choices

object[]

Список вариантов результата

output.choices[].finish_reason

string

Причина остановки задачи. Значение равно stop, когда задача завершается нормально

output.choices[].message

object

Сообщение, возвращённое моделью

output.choices[].message.content

object[]

Содержимое сообщения, содержащее информацию о сгенерированном изображении

output.choices[].message.content[].image

string

URL сгенерированного изображения в формате PNG. Ссылка действительна 24 часа

output.choices[].message.content[].text

string

Текстовый элемент, возвращаемый вместо изображения. Элемент, содержащий только это поле, НЕ создал никакого ресурса, поэтому вызывающая сторона определяет завершение по `image`, а не по наличию элемента содержимого

output.choices[].message.role

string

Роль сообщения. Фиксирована как assistant

request_id

string

Уникальный идентификатор запроса

usage

object

Использование ресурсов этого вызова. Возвращается только при успехе

usage.height

integer

Высота выходного изображения в пикселях, для моделей, в usage которых она указывается вместо output_height

usage.image_count

integer

Количество возвращённых выходных изображений, для моделей, в usage которых указывается просто количество изображений вместо output_image_count

usage.input_image_count

integer

Количество входных изображений в запросе. Для текста в изображение возвращается 0

usage.input_image_type

string

Тариф выставления счетов для входного изображения, qima_input_1k или qima_input_2k, определяется площадью в пикселях выходного разрешения

usage.output_height

integer

Высота финального выходного изображения в пикселях

usage.output_image_count

integer

Фактическое количество возвращённых выходных изображений

usage.output_image_type

string

Тариф выставления счетов для выходного изображения, qima_output_1k или qima_output_2k, определяется площадью в пикселях выходного разрешения

usage.output_width

integer

Ширина финального выходного изображения в пикселях

usage.width

integer

Ширина выходного изображения в пикселях, для моделей, в usage которых она указывается вместо output_width

## Примеры

### Входы
    
    
    {
      "input": {
        "messages": [
          {
            "content": [
              {
                "text": "A single red maple leaf on a plain white background."
              }
            ],
            "role": "user"
          }
        ]
      }
    }
    

### Выходы
    
    
    {
      "output": {
        "choices": [
          {
            "finish_reason": "stop",
            "message": {
              "content": [
                {
                  "image": "https://example.invalid/qwen/generated.png"
                }
              ],
              "role": "assistant"
            }
          }
        ]
      },
      "request_id": "9f2c1b3a-5d4e-4a67-8b90-1c2d3e4f5a6b",
      "usage": {
        "input_image_count": 0,
        "output_height": 512,
        "output_image_count": 1,
        "output_image_type": "qima_output_1k",
        "output_width": 512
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/qwen/qwen-image-3-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/qwen/qwen-image-3-0/code)

[Qwen Image 3.0 Pro](https://docs.comfy.org/ru/development/comfy-router/models/qwen/qwen-image-3-0-pro/code)[Images Vectorize](https://docs.comfy.org/ru/development/comfy-router/models/recraft/images-vectorize/code)
