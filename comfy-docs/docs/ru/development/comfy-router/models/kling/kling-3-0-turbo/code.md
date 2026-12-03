---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-3-0-turbo/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kling 3.0 Turbo \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:43.583501+00:00
---

# Использовать Kling 3.0 Turbo с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-3-0-turbo/code/

## На этой странице

Наверх

  * Быстрый старт
  * Провайдеры, обслуживающие модель
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Вход
    * Выход
  * Перед публикацией



Kling

# Использовать Kling 3.0 Turbo с Comfy Router

Копировать страницуКопировать страницу

Вызов kling/kling-3.0-turbo через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/kling-3.0-turbo`, предоставляемого Comfy Router от Kling. **Вход:** текст · **Выход:** видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL это тот же вызов по «сырому» HTTP. **ID модели:** `kling/kling-3.0-turbo` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/kling-3.0-turbo`

  * Дождаться результата

  * Отправить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "kling/kling-3.0-turbo",
            {
                "prompt": "A neon-lit alley in the rain, slow dolly forward.",
                "settings": {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "resolution": "1080p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("kling/kling-3.0-turbo", {
      prompt: "A neon-lit alley in the rain, slow dolly forward.",
      settings: {
        aspect_ratio: "16:9",
        duration: 5,
        resolution: "1080p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-3.0-turbo \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A neon-lit alley in the rain, slow dolly forward.\", \"settings\": {\"aspect_ratio\":\"16:9\",\"duration\":5,\"resolution\":\"1080p\"}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/kling-3.0-turbo/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "kling/kling-3.0-turbo",
                {
                    "prompt": "A neon-lit alley in the rain, slow dolly forward.",
                    "settings": {
                        "aspect_ratio": "16:9",
                        "duration": 5,
                        "resolution": "1080p",
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("kling/kling-3.0-turbo", {
      prompt: "A neon-lit alley in the rain, slow dolly forward.",
      settings: {
        aspect_ratio: "16:9",
        duration: 5,
        resolution: "1080p",
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-3.0-turbo/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A neon-lit alley in the rain, slow dolly forward.\", \"settings\": {\"aspect_ratio\":\"16:9\",\"duration\":5,\"resolution\":\"1080p\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-3.0-turbo/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока она ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/kling-3.0-turbo/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Провайдеры, обслуживающие модель

Эта модель обслуживается Comfy Router напрямую, если в запросе не указан другой провайдер. Модель также доступна у провайдеров, перечисленных ниже: тот же эндпоинт, тот же ID модели, выбор через параметр запроса `model_provider`.

  * **Comfy** (по умолчанию): `POST https://api.comfy.org/v2/models/kling/kling-3.0-turbo`
  * **Higgsfield** , как `higgsfield/higgsfield-kling-3-turbo`: `POST https://api.comfy.org/v2/models/kling/kling-3.0-turbo?model_provider=higgsfield`

`strict_mode` по умолчанию имеет значение false, поэтому Router переводит нативное тело запроса, описанное на этой странице, в собственную схему провайдера и переводит ответ обратно. См. [`model_provider`, `strict_mode` и `fallback_provider`](https://docs.comfy.org/ru/development/comfy-router/reference#post-v2modelsprovidermodel) в справочнике API, а также [Провайдеры, обслуживающие модель](https://docs.comfy.org/ru/development/comfy-router/providers) для всех моделей, маршрутизируемых таким образом.

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"16:9\""

Соотношение сторон видеоВозможные значения: `16:9`, `9:16`, `1:1`

duration

string

по умолчанию:"\"5\""

Длительность видео в секундахВозможные значения: `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`

options

object

Общие настройки, такие как адрес для callback-уведомлений и параметры водяного знака.

options.callback_url

string

URL для callback-уведомлений о результатах задачи. Сервер отправляет уведомление при изменении статуса задачи. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает статус за вас.

options.external_task_id

string

Пользовательский ID задачи. Не перезаписывает системный ID задачи, но может использоваться для запросов. Должен быть уникальным в пределах одной учётной записи пользователя. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает статус за вас.

options.watermark_info

object

Нужно ли одновременно генерировать результаты с водяным знаком. Пользовательские водяные знаки не поддерживаются.

options.watermark_info.enabled

boolean

true означает, что результат генерируется с водяным знаком, false означает, что не генерируется. По умолчанию false.

prompt

string

обязательно

Промпт, который может содержать как позитивные, так и негативные описания. Рекомендуемая длина до 2500 символов. В многосюжетных видео используется формат «shot n, m, words; shot n, m, words;».

settings

object

Настройки вывода, такие как разрешение, соотношение сторон и длительность.

settings.aspect_ratio

string

Соотношение сторон (ширина:высота) сгенерированных кадров. Одно из значений «16:9», «9:16» или «1:1». По умолчанию «16:9».Возможные значения: `16:9`, `9:16`, `1:1`

settings.duration

integer

Длительность видео в секундах. Поддерживаются значения от 3 до 15. По умолчанию 5.Диапазон: от `3` до `15`

settings.resolution

string

Чёткость сгенерированного видео. Одно из значений «720p» или «1080p». По умолчанию «720p».Возможные значения: `720p`, `1080p`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/kling/kling-3.0-turbo/openapi.json`, тот же документ, по которому проверяется вызов перед отправкой запроса провайдеру.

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

Пользовательский ID задачи для этой задачи, если он указан.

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

Маркер группировки, присутствует только для сгруппированных изображений.

data[].outputs[].id

string

ID выхода, сгенерированный системой.

data[].outputs[].mp3_duration

string

Длительность сгенерированного аудио MP3 в секундах.

data[].outputs[].mp3_url

string

URL MP3 сгенерированного аудио (защищён от хотлинкинга).

data[].outputs[].name

string

Название сгенерированного материала.

data[].outputs[].owned_by

string

Источник материала. “kling” обозначает официальную библиотеку; числа это ID авторов.

data[].outputs[].status

string

Статус материала. Одно из значений: “succeeded” или “deleted”.

data[].outputs[].type

string

Тип содержимого выхода. Одно из значений: “video”, “image”, “audio”, “voice” или “element”.

data[].outputs[].url

string

URL сгенерированного результата (защищён от хотлинкинга). Очищается через 30 дней.

data[].outputs[].watermark_url

string

URL результата с водяным знаком (защищён от хотлинкинга).

data[].outputs[].wav_duration

string

Длительность сгенерированного аудио WAV в секундах.

data[].outputs[].wav_url

string

URL WAV сгенерированного аудио (защищён от хотлинкинга).

data[].status

string

Статус задачи. Одно из значений: “submitted”, “processing”, “succeeded” или “failed”.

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

### Вход
    
    
    {
      "prompt": "A neon-lit alley in the rain, slow dolly forward.",
      "settings": {
        "aspect_ratio": "16:9",
        "duration": 5,
        "resolution": "1080p"
      }
    }
    

### Выход
    
    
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/kling-3-0-turbo/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/kling-3-0-turbo/code)

[Kelly Seedance 2.5](https://docs.comfy.org/ru/development/comfy-router/models/kelly/kelly-seedance-2-5/code)[Kling 4.0 Flash](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-0-flash/code)
