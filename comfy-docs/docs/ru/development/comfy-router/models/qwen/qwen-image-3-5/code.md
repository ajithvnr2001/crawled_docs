---
url: https://docs.comfy.org/ru/development/comfy-router/models/qwen/qwen-image-3-5/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Qwen Image 3.5 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-31T15:08:48.804803+00:00
---

# Использовать Qwen Image 3.5 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/qwen/qwen-image-3-5/code/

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

# Использовать Qwen Image 3.5 с Comfy Router

Копировать страницуКопировать страницу

Вызов qwen/qwen-image-3.5 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `qwen/qwen-image-3.5`, предоставляемой Comfy Router от Qwen. **Вход:** Текст, Изображение · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `qwen/qwen-image-3.5` **Эндпоинт:** `POST https://api.comfy.org/v2/models/qwen/qwen-image-3.5`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    with Comfy() as client:
        result = client.models.run(
            "qwen/qwen-image-3.5",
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
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("qwen/qwen-image-3.5", {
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
    
    
    
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"messages\":[{\"content\":[{\"text\":\"A single red maple leaf on a plain white background.\"}],\"role\":\"user\"}]}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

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
                "qwen/qwen-image-3.5",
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
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("qwen/qwen-image-3.5", {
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
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"messages\":[{\"content\":[{\"text\":\"A single red maple leaf on a plain white background.\"}],\"role\":\"user\"}]}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Входной объект, содержащий сообщение запроса

input.messages

object[]

обязательно

Сообщения запроса. Массив должен содержать ровно одно сообщение user. Для итеративного редактирования включите в это сообщение предыдущее выходное изображение и новые инструкции

input.messages[].content

object[]

обязательно

Содержимое сообщения. Текст в изображение содержит один текстовый объект. Редактирование изображения содержит от 1 до 10 объектов-изображений и один текстовый объект

input.messages[].content[].image

string

URL-адрес или URI данных Base64 входного изображения. Порядок изображений в массиве соответствует номеру изображения, который нужно использовать в промпте

input.messages[].content[].text

string

Промпт, описывающий изображение для генерации или правку, которую нужно внести

input.messages[].role

string

обязательно

Роль отправителя сообщения. Должна быть установлена в значение user.Возможные значения: `user`

model

string

Идентификатор модели, qwen-image-3.5. Comfy Router берёт его из пути, поэтому при вызове через Router этот параметр опускается

parameters

object

Дополнительные параметры для управления генерацией изображений

parameters.consistent_edit

boolean

по умолчанию:"false"

Включать ли итеративное редактирование, при котором области вне запрошенной правки сохраняются. Требуется референсное изображение; в качестве основы используется первое изображение. Нельзя сочетать с force_rgba, если в запросе есть входное изображение. По умолчанию: false

parameters.enable_thinking

boolean

по умолчанию:"true"

Включать ли рассуждения при переписывании промпта. Рассуждения могут улучшить качество изображения, но увеличивают время генерации. Применяется, только если prompt_extend имеет значение true. По умолчанию: true

parameters.force_rgba

boolean

по умолчанию:"false"

Возвращать ли изображение RGBA с альфа-каналом. Нельзя сочетать с consistent_edit, если в запросе есть входное изображение. По умолчанию: false

parameters.n

integer

по умолчанию:"1"

Количество выходных изображений. Диапазон: 1-6, по умолчанию 1.Диапазон: `1`–`6`

parameters.prompt_extend

boolean

по умолчанию:"true"

Включать ли переписывание промпта. По умолчанию: true

parameters.prompt_extend_mode

string

по умолчанию:"\"agent\""

Метод переписывания промпта: agent (по умолчанию) или direct. Оба поддерживают генерацию и редактирование. Применяется, только если prompt_extend имеет значение trueВозможные значения: `direct`, `agent`

parameters.seed

integer

Зерно генератора случайных чисел для управления случайностью. Диапазон [0, 2147483647]Диапазон: `0`–`2147483647`

parameters.size

string

Разрешение выходного изображения в формате width _height, например 1024_ 1024\. Площадь в пикселях составляет не менее 262144 (512 _512). Максимум: 6553600 (2560_ 2560) для генерации изображения по тексту и 4194304 (2048*2048) для редактирования. Соотношение сторон: от 1:8 до 8:1. Если не указано, модель выбирает разрешение на основе промпта. Выходное изображение размером до 2250000 пикселей включительно оплачивается по цене 1K, а более крупное — по цене 2K

parameters.watermark

boolean

по умолчанию:"false"

Добавлять ли видимый водяной знак. По умолчанию: false

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/qwen/qwen-image-3.5/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

code

string

Код ошибки для неудачного запроса (не возвращается, если запрос выполнен успешно)

message

string

Подробная информация о запросе, завершившемся ошибкой (не возвращается, если запрос выполнен успешно)

output

object

Содержит результаты генерации модели

output.choices

object[]

Список вариантов результата

output.choices[].finish_reason

string

Причина остановки задачи. Значение равно stop, когда задача завершается нормально.

output.choices[].message

object

Сообщение, которое возвращает модель

output.choices[].message.content

object[]

Содержимое сообщения, содержащее информацию о сгенерированном изображении

output.choices[].message.content[].image

string

URL сгенерированного изображения в формате PNG. Ссылка действительна в течение 24 часов.

output.choices[].message.content[].text

string

Текстовый элемент, возвращаемый вместо изображения. Элемент, содержащий только это поле, не создал никакого ресурса, поэтому вызывающая сторона определяет завершение по `image`, а не по наличию элемента содержимого

output.choices[].message.role

string

Роль сообщения. Фиксированное значение: assistant

request_id

string

Уникальный идентификатор запроса

usage

object

Использование ресурсов этого вызова. Возвращается только при успехе.

usage.height

integer

Высота выходного изображения в пикселях для моделей, у которых в использовании вместо output_height указывается это значение

usage.image_count

integer

Количество возвращаемых выходных изображений для моделей, у которых `usage` указывает фиксированное количество изображений вместо `output_image_count`

usage.input_image_count

integer

Количество входных изображений в запросе. Возвращает 0 для режима текст в изображение.

usage.input_image_type

string

Уровень выставления счетов для входного изображения, qima_input_1k или qima_input_2k, определяемый площадью пикселей выходного разрешения

usage.output_height

integer

Высота итогового выходного изображения в пикселях

usage.output_image_count

integer

Фактическое количество возвращаемых выходных изображений

usage.output_image_type

string

Уровень выставления счетов для выходного изображения, qima_output_1k или qima_output_2k, определяемый площадью пикселей выходного разрешения

usage.output_width

integer

Ширина итогового изображения на выходе в пикселях

usage.width

integer

Ширина выходного изображения в пикселях для моделей, в отчётах об использовании которых она указывается вместо output_width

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

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Последнее изменение 30 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/qwen/qwen-image-3-5/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/qwen/qwen-image-3-5/code)

[Qwen Image 3.0](https://docs.comfy.org/ru/development/comfy-router/models/qwen/qwen-image-3-0/code)[Images Vectorize](https://docs.comfy.org/ru/development/comfy-router/models/recraft/images-vectorize/code)
