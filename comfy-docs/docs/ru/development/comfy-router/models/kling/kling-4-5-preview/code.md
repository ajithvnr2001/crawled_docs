---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-5-preview/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kling 4.5 Preview \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:37.424592+00:00
---

# Использовать Kling 4.5 Preview с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-5-preview/code/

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

# Использовать Kling 4.5 Preview с Comfy Router

Копировать страницуКопировать страницу

Вызов kling/kling-4.5-preview через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/kling-4.5-preview`, предоставляемый Comfy Router от Kling. **Вход:** Текст, Изображение · **Выход:** Видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты Python и TypeScript используют SDK Comfy (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL - это тот же вызов по сырому HTTP. **ID модели:** `kling/kling-4.5-preview` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/kling-4.5-preview`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "kling/kling-4.5-preview",
            {
                "prompt": "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
                "settings": {
                    "duration": 5,
                    "resolution": "480p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторах.
    const { data } = await comfy.models.run("kling/kling-4.5-preview", {
      prompt: "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
      settings: {
        duration: 5,
        resolution: "480p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-4.5-preview \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A lighthouse keeper climbs the stairs at dusk and lights the lamp.\", \"settings\": {\"duration\":5,\"resolution\":\"480p\"}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создает собственный Idempotency-Key и повторно использует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "kling/kling-4.5-preview",
                {
                    "prompt": "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
                    "settings": {
                        "duration": 5,
                        "resolution": "480p",
                    },
                },
            )
            print("request_id:", handle.request_id)  # с ID модели это все, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, ожидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственная полезная нагрузка провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился с ошибкой или был отменен, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создает собственный Idempotency-Key и повторно использует его при автоматических повторах.
    const handle = await comfy.models.submit("kling/kling-4.5-preview", {
      prompt: "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
      settings: {
        duration: 5,
        resolution: "480p",
      },
    });
    console.log("requestId:", handle.requestId); // с ID модели это все, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, ожидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, который завершился с ошибкой или был отменен, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A lighthouse keeper climbs the stairs at dusk and lights the lamp.\", \"settings\": {\"duration\":5,\"resolution\":\"480p\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, ожидая Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос еще выполняется.
    curl https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

contents

object[]

Промпт и изображения кадров для режима изображение в видео. Тип каждого элемента: “prompt”, “first_frame” или “last_frame”. Непустой `contents` выбирает режим изображение в видео.

contents[].text

string

Текстовый промпт, когда тип равен “prompt”. До 52,000 английских символов или 22,000 неанглийских символов.

contents[].type

string

обязательно

Тип входа. Одно из: “prompt”, “first_frame” или “last_frame”. Отправьте первый кадр, последний кадр или оба.Возможные значения: `prompt`, `first_frame`, `last_frame`

contents[].url

string

URL изображения или данные Base64, когда тип равен “first_frame” или “last_frame”.

draft_id

string

Идентификатор видео завершённого черновика 480p, `data[].outputs[].id` его задачи. Выбирает режим черновик в видео. Принимается только черновик, сгенерированный этим аккаунтом за последние 14 дней.

options

object

Общие настройки, такие как параметры водяного знака. `options.callback_url` и `options.external_task_id` не поддерживаются в Kling 4.0; Comfy Router отклоняет запрос, в котором любой из них задан внутри `options`. Верхнеуровневые `callback_url` или `external_task_id` не входят в эту схему и удаляются до того, как запрос достигнет Kling.

options.watermark_info

object

Создавать ли результаты с водяным знаком одновременно. Пользовательские водяные знаки не поддерживаются. Явный null рассматривается как отсутствующий, как это делают проверка Kling 4.0 в /proxy и Kling.

options.watermark_info.enabled

boolean

true означает сгенерировать результат с водяным знаком, false означает не генерировать. По умолчанию false.

prompt

string

Промпт для режима текст в видео. До 52,000 английских символов или 22,000 неанглийских символов.

settings

object

Настройки выхода, такие как разрешение, соотношение сторон и длительность. Не используется с `draft_id`.

settings.aspect_ratio

string

Соотношение сторон (ширина:высота) для генерации текст в видео. По умолчанию “16:9”. В режиме изображение в видео оно соответствует изображениям. Явный null рассматривается как отсутствующий.Возможные значения: `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`

settings.duration

integer

Длительность видео в секундах, от 3 до 45.Диапазон: `3` до `45`

settings.prompt_mode

string

Режим промпта. “director” (по умолчанию) разворачивает промпт в раскадровку; “precision” строго следует промпту и доступен только для учётных записей из списка разрешённых Kling.Возможные значения: `director`, `precision`

settings.resolution

string

Разрешение сгенерированного видео. Одно из: “480p” (черновик) или “1080p”.Возможные значения: `480p`, `1080p`

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/kling/kling-4.5-preview/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

code

integer

Код ошибки. 0 означает успех.

data

object[]

Задачи, соответствующие запросу.

data[].create_time

integer

Время создания задачи. Временная метка Unix в миллисекундах.Format: `int64`

data[].external_id

string

Пользовательский ID задачи, если он задан.

data[].id

string

ID задачи.

data[].message

string

Информация о статусе задачи; при ошибке задачи отображает причину ошибки.

data[].outputs

object[]

Сгенерированные выходы задачи.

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

URL MP3 сгенерированного аудио (защита от прямых ссылок).

data[].outputs[].name

string

Название сгенерированного материала.

data[].outputs[].owned_by

string

Источник материала. «kling» обозначает официальную библиотеку; числа это ID авторов.

data[].outputs[].status

string

Статус материала. Одно из значений: «succeeded» или «deleted».

data[].outputs[].type

string

Тип содержимого выхода. Одно из значений: «video», «image», «audio», «voice» или «element».

data[].outputs[].url

string

URL сгенерированного результата (защита от прямых ссылок). Очищается через 30 дней.

data[].outputs[].watermark_url

string

URL результата с водяным знаком (защита от прямых ссылок).

data[].outputs[].wav_duration

string

Длительность сгенерированного аудио WAV в секундах.

data[].outputs[].wav_url

string

URL WAV сгенерированного аудио (защита от прямых ссылок).

data[].status

string

Статус задачи. Одно из значений: «submitted», «processing», «succeeded» или «failed».

data[].update_time

integer

Время обновления задачи. Временная метка Unix в миллисекундах.Format: `int64`

message

string

Сообщение об ошибке.

request_id

string

ID запроса, сгенерированный системой.

## Примеры

### Входы
    
    
    {
      "prompt": "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
      "settings": {
        "duration": 5,
        "resolution": "480p"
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

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/kling-4-5-preview/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/kling-4-5-preview/code)

[Kling 4.0](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-0/code)[Kling Image 4.0](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-image-4-0/code)
