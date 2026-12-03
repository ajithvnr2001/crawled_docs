---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-0-flash/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kling 4.0 Flash \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:43.373624+00:00
---

# Использовать Kling 4.0 Flash с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-0-flash/code/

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

# Использовать Kling 4.0 Flash с Comfy Router

Копировать страницуКопировать страницу

Вызов kling/kling-4.0-flash через Comfy Router: эндпоинт, форма запроса и ответ, возвращаемый Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/kling-4.0-flash`, предоставляемого Comfy Router от Kling. **Вход:** Текст · **Выход:** Видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`), а фрагмент cURL делает тот же вызов напрямую по HTTP. **ID модели:** `kling/kling-4.0-flash` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/kling-4.0-flash`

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
            "kling/kling-4.0-flash",
            {
                "prompt": "A neon-lit alley in the rain, slow dolly forward.",
                "settings": {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "resolution": "720p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("kling/kling-4.0-flash", {
      prompt: "A neon-lit alley in the rain, slow dolly forward.",
      settings: {
        aspect_ratio: "16:9",
        duration: 5,
        resolution: "720p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-4.0-flash \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A neon-lit alley in the rain, slow dolly forward.\", \"settings\": {\"aspect_ratio\":\"16:9\",\"duration\":5,\"resolution\":\"720p\"}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/kling-4.0-flash/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает работу со статусом, отменой и получением результата.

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
                "kling/kling-4.0-flash",
                {
                    "prompt": "A neon-lit alley in the rain, slow dolly forward.",
                    "settings": {
                        "aspect_ratio": "16:9",
                        "duration": 5,
                        "resolution": "720p",
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивает до завершения запроса, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("kling/kling-4.0-flash", {
      prompt: "A neon-lit alley in the rain, slow dolly forward.",
      settings: {
        aspect_ratio: "16:9",
        duration: 5,
        resolution: "720p",
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивает до завершения запроса, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-4.0-flash/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A neon-lit alley in the rain, slow dolly forward.\", \"settings\": {\"aspect_ratio\":\"16:9\",\"duration\":5,\"resolution\":\"720p\"}}"
    
    # 2. Опрос до статуса COMPLETED с ожиданием Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-4.0-flash/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/kling-4.0-flash/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

options

object

Общие настройки, например параметры водяного знака. `options.callback_url` и `options.external_task_id` не поддерживаются в Kling 4.0; Comfy Router отклоняет запрос, в котором любой из них задан внутри `options`. Верхнеуровневые `callback_url` или `external_task_id` не входят в эту схему и удаляются до того, как запрос достигнет Kling.

options.watermark_info

object

Генерировать ли одновременно результаты с водяным знаком. Пользовательские водяные знаки не поддерживаются. Явный null трактуется как отсутствие значения, так же как это делают проверка Kling 4.0 в /proxy и сам Kling.

options.watermark_info.enabled

boolean

true означает сгенерировать результат с водяным знаком, false означает не генерировать. По умолчанию false.

prompt

string

обязательно

Промпт, который может содержать позитивные и негативные описания. До 26,000 английских символов или 11,000 неанглийских символов; comfy-api допускает от 1 до 26,000 символов, а сам Kling отклоняет более длинный неанглийский текст.

settings

object

обязательно

Настройки вывода, такие как разрешение, соотношение сторон и длительность.

settings.aspect_ratio

string

Соотношение сторон (ширина:высота) сгенерированных кадров. Одно из значений: «21:9», «16:9», «9:16», «1:1», «4:3» или «3:4». По умолчанию «16:9».Возможные значения: `21:9`, `16:9`, `9:16`, `1:1`, `4:3`, `3:4`

settings.duration

integer

обязательно

Длительность видео в секундах, от 3 до 20. Обязательно.Диапазон: от `3` до `20`

settings.resolution

string

обязательно

Разрешение сгенерированного видео. Kling 4.0 Flash выдаёт только «720p». Обязательно.Возможные значения: `720p`

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/kling/kling-4.0-flash/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

code

integer

Код ошибки. 0 означает успех.

data

object[]

Задачи, соответствующие запросу.

data[].create_time

integer

Время создания задачи. Метка времени Unix в миллисекундах.Формат: `int64`

data[].external_id

string

Пользовательский ID этой задачи, если он задан.

data[].id

string

ID задачи.

data[].message

string

Информация о статусе задачи; при ошибке задачи отображает причину сбоя.

data[].outputs

object[]

Сгенерированные выходы для задачи.

data[].outputs[].duration

string

Длительность сгенерированного видео в секундах.

data[].outputs[].group_id

string

Маркер группировки; присутствует только для сгруппированных изображений.

data[].outputs[].id

string

ID выходных данных, созданный системой.

data[].outputs[].mp3_duration

string

Длительность сгенерированного аудио MP3 в секундах.

data[].outputs[].mp3_url

string

URL-адрес MP3 сгенерированного аудио (защищён от хотлинкинга).

data[].outputs[].name

string

Название сгенерированного материала.

data[].outputs[].owned_by

string

Источник материала. «kling» обозначает официальную библиотеку; числа являются ID авторов.

data[].outputs[].status

string

Статус материала. Одно из значений: «succeeded» или «deleted».

data[].outputs[].type

string

Тип содержимого на выходе. Одно из значений: «video», «image», «audio», «voice» или «element».

data[].outputs[].url

string

URL-адрес сгенерированного результата (защищён от хотлинкинга). Очищается через 30 дней.

data[].outputs[].watermark_url

string

URL-адрес результата с водяным знаком (защищён от хотлинкинга).

data[].outputs[].wav_duration

string

Длительность сгенерированного аудио WAV в секундах.

data[].outputs[].wav_url

string

URL-адрес WAV сгенерированного аудио (защищён от хотлинкинга).

data[].status

string

Статус задачи. Одно из значений: «submitted», «processing», «succeeded» или «failed».

data[].update_time

integer

Время обновления задачи. Метка времени Unix в миллисекундах.Формат: `int64`

message

string

Сообщение об ошибке.

request_id

string

ID запроса, созданный системой.

## Примеры

### Входы
    
    
    {
      "prompt": "A neon-lit alley in the rain, slow dolly forward.",
      "settings": {
        "aspect_ratio": "16:9",
        "duration": 5,
        "resolution": "720p"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/kling-4-0-flash/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/kling-4-0-flash/code)

[Kling 3.0 Turbo](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-3-0-turbo/code)[Kling 4.0](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-0/code)
