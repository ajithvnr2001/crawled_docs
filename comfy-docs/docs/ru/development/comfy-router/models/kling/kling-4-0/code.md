---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kling 4.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:43.480543+00:00
---

# Использовать Kling 4.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-0/code/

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

# Использовать Kling 4.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов kling/kling-4.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник API для `kling/kling-4.0`, предоставляемого Comfy Router от Kling. **Вход:** текст, изображение, видео · **Выход:** видео

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов напрямую по HTTP. **ID модели:** `kling/kling-4.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/kling-4.0`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "kling/kling-4.0",
            {
                "contents": [
                    {
                        "text": "The fox turns toward the camera.",
                        "type": "prompt",
                    },
                    {
                        "type": "first_frame",
                        "url": "https://example.com/fox.png",
                    },
                ],
                "settings": {
                    "duration": 3,
                    "resolution": "720p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("kling/kling-4.0", {
      contents: [
        {
          text: "The fox turns toward the camera.",
          type: "prompt",
        },
        {
          type: "first_frame",
          url: "https://example.com/fox.png",
        },
      ],
      settings: {
        duration: 3,
        resolution: "720p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-4.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"text\":\"The fox turns toward the camera.\",\"type\":\"prompt\"},{\"type\":\"first_frame\",\"url\":\"https://example.com/fox.png\"}], \"settings\": {\"duration\":3,\"resolution\":\"720p\"}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/kling-4.0/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "kling/kling-4.0",
                {
                    "contents": [
                        {
                            "text": "The fox turns toward the camera.",
                            "type": "prompt",
                        },
                        {
                            "type": "first_frame",
                            "url": "https://example.com/fox.png",
                        },
                    ],
                    "settings": {
                        "duration": 3,
                        "resolution": "720p",
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("kling/kling-4.0", {
      contents: [
        {
          text: "The fox turns toward the camera.",
          type: "prompt",
        },
        {
          type: "first_frame",
          url: "https://example.com/fox.png",
        },
      ],
      settings: {
        duration: 3,
        resolution: "720p",
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-4.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"text\":\"The fox turns toward the camera.\",\"type\":\"prompt\"},{\"type\":\"first_frame\",\"url\":\"https://example.com/fox.png\"}], \"settings\": {\"duration\":3,\"resolution\":\"720p\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-4.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/kling-4.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

contents

object[]

Промпт и входные медиа. Типы элементов определяют операцию Kling: если присутствуют только элементы “prompt”, “first_frame”, “middle_frame” и “last_frame”, выбирается режим «изображение в видео» (промпт и до 10 кадров); если присутствует любой элемент “refer_image”, “feature_video”, “base_video”, “element” или “voice”, выбирается omni video; если `contents` отсутствует или пуст, остаётся режим «текст в видео». Omni video принимает до 15 входов плюс элемент промпта (всего 16 элементов), при этом не более 10 изображений (кадры и “refer_image”), 5 видео (“feature_video” и “base_video”, не более одного “base_video”), 7 элементов и 3 голосов; запрос, превышающий любой из этих лимитов, отклоняется с ошибкой 422, в которой указан `contents`. Чтобы использовать субъект, добавьте элемент `{"type": "element", "element_id": "<Kling element ID>", "id": "hero"}`; чтобы использовать голос, добавьте элемент `{"type": "voice", "voice_id": "<Kling voice ID>", "id": "narrator"}`. Обоим нужен `id`, и элемент промпта ссылается на них как @hero и @narrator. ID элементов и ID пользовательских голосов принадлежат тому аккаунту Kling, который их создал. Запрос с “feature_video”, “base_video” или элементом-персонажем с видео тарифицируется по ставке видео-входа.

contents[].element_id

string

ID элемента Kling, когда type равен “element”. Элемент это субъект (персонаж или объект), который уже существует в Kling; этот пункт лишь называет его и не загружает. Kling привязывает ID элементов к аккаунту Kling, который их создал, поэтому ID, созданный в другом аккаунте Kling, не распознаётся. До 7 элементов на запрос omni video. Элемент-персонаж с видео тарифицируется по ставке видео-входа; comfy-api не может отличить его по `element_id`, поэтому оценка может посчитать его по более низкой ставке.

contents[].id

string

Ссылочный ID для этого входа, выбираемый вызывающей стороной, который промпт использует как @id. Должен быть уникальным в пределах задачи. Обязателен для “element” и “voice”.

contents[].text

string

Текстовый промпт, когда type равен “prompt”. До 26,000 символов на английском или 11,000 символов не на английском; comfy-api проверяет от 1 до 26,000 символов, а сам Kling отклоняет более длинный текст не на английском. Ссылайтесь на другой элемент, написав @ и следом `id` этого элемента: если у элемента с типом element `id` равен “hero”, а у элемента с типом voice `id` равен “narrator”, напишите, например, «@hero walks into the room and @narrator says hello».

contents[].type

string

обязательно

Тип входа. Режим «изображение в видео» принимает только “prompt”, “first_frame”, “middle_frame” и “last_frame” и отклоняет любой другой тип. Omni video также принимает “refer_image”, “feature_video” (референсное видео), “base_video” (видео для редактирования, не более одного), “element” (субъект, задаваемый через `element_id`) и “voice” (голос, задаваемый через `voice_id`). Идентификатор Comfy Router kling/kling-4.0-flash вообще не принимает `contents`. Маршруты /proxy Kling 4.0 Flash для режимов «изображение в видео» и omni video принимают более узкий набор, чем Kling 4.0: “prompt” и “first_frame” для режима «изображение в видео», а также “prompt”, “first_frame”, “refer_image”, “feature_video”, “base_video” и “element” для omni video, без “voice”.Возможные значения: `prompt`, `first_frame`, `middle_frame`, `last_frame`, `refer_image`, `feature_video`, `base_video`, `element`, `voice`

contents[].url

string

URL изображения или видео, когда type обозначает кадр, “refer_image”, “feature_video” или “base_video”. Изображения также могут быть в Base64. Изображения имеют формат .jpg, .jpeg или .png размером до 30MB, не менее 300px по каждой стороне, с соотношением сторон от 2:5 до 5:2. Видео имеют формат .mp4 или .mov размером до 300MB и длительностью от 3 до 30 секунд.

contents[].voice_id

string

ID голоса Kling, когда type равен “voice”: предустановленный голос Kling или пользовательский голос. Kling привязывает ID пользовательских голосов к аккаунту Kling, который их создал. До 3 голосов на запрос omni video. Маршруты /proxy Kling 4.0 Flash не принимают элементы с типом voice, а идентификатор Router kling/kling-4.0-flash не принимает `contents`.

options

object

Общие настройки, например параметры водяного знака. `options.callback_url` и `options.external_task_id` не поддерживаются в Kling 4.0; Comfy Router отклоняет запрос, в котором любой из них задан внутри `options`. `callback_url` или `external_task_id` верхнего уровня не входят в эту схему и удаляются до того, как запрос дойдёт до Kling.

options.watermark_info

object

Генерировать ли одновременно результаты с водяным знаком. Пользовательские водяные знаки не поддерживаются. Явный null считается отсутствующим, как и в проверке /proxy Kling 4.0 и в самом Kling.

options.watermark_info.enabled

boolean

true означает, что результат с водяным знаком генерируется; false означает, что не генерируется. По умолчанию false.

prompt

string

Промпт для режима «текст в видео». Обязателен, когда `contents` отсутствует или пуст, и отклоняется вместе с непустым `contents`. До 26,000 символов на английском или 11,000 символов не на английском; comfy-api проверяет от 1 до 26,000 символов, а сам Kling отклоняет более длинный текст не на английском.

settings

object

обязательно

Настройки вывода, такие как разрешение, соотношение сторон и длительность.

settings.aspect_ratio

string

Соотношение сторон (ширина:высота) сгенерированных кадров. Одно из значений: “21:9”, “16:9”, “9:16”, “1:1”, “4:3” или “3:4” для режима «текст в видео» (по умолчанию “16:9”), эти же значения или “adaptive” для omni video (по умолчанию “adaptive”). Режим «изображение в видео» следует за изображениями. Явный null считается отсутствующим, как и в проверке /proxy Kling 4.0 и в самом Kling.Возможные значения: `21:9`, `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `adaptive`

settings.duration

integer

Длина видео в секундах, от 3 до 30. Обязательно, кроме случая, когда `contents` содержит “base_video”: тогда при редактировании его можно не указывать, чтобы сохранить длину базового видео. Такой вызов удерживается и оценивается по максимуму в 30 секунд при запрошенном разрешении: это верхняя граница, а не цена, и оплата рассчитывается по цене, которую Kling сообщает для завершённой задачи.Диапазон: от `3` до `30`

settings.dynamic_range

string

Динамический диапазон сгенерированного видео. Одно из значений: «sdr» или «hdr». По умолчанию «sdr». Значение «hdr» требует разрешения «1080p» или «4k» и отклоняется при «720p». Видео HDR стоит дороже за каждую секунду вывода. Явный null считается отсутствующим значением, как и в проверке /proxy Kling 4.0 и в самом Kling.Возможные значения: `sdr`, `hdr`

settings.resolution

string

обязательно

Разрешение сгенерированного видео. Одно из значений: «720p», «1080p» или «4k». Обязательно.Возможные значения: `720p`, `1080p`, `4k`

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/kling/kling-4.0/openapi.json`: тот же документ, по которому он проверяет вызов до того, как запрос достигает провайдера.

### Выходы

code

integer

Код ошибки. 0 означает успех.

data

object[]

Задачи, соответствующие запросу.

data[].create_time

integer

Время создания задачи. Unix-время в миллисекундах.Формат: `int64`

data[].external_id

string

Пользовательский ID этой задачи, если он задан.

data[].id

string

ID задачи.

data[].message

string

Информация о статусе задачи. При сбое задачи содержит причину сбоя.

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

URL MP3 сгенерированного аудио (защищён от прямых ссылок).

data[].outputs[].name

string

Имя сгенерированного материала.

data[].outputs[].owned_by

string

Источник материала. “kling” обозначает официальную библиотеку; числа являются ID авторов.

data[].outputs[].status

string

Статус материала. Одно из значений: “succeeded” или “deleted”.

data[].outputs[].type

string

Тип содержимого выхода. Одно из значений: “video”, “image”, “audio”, “voice” или “element”.

data[].outputs[].url

string

URL сгенерированного результата (защищён от прямых ссылок). Очищается через 30 дней.

data[].outputs[].watermark_url

string

URL результата с водяным знаком (защищён от прямых ссылок).

data[].outputs[].wav_duration

string

Длительность сгенерированного аудио WAV в секундах.

data[].outputs[].wav_url

string

URL WAV сгенерированного аудио (защищён от прямых ссылок).

data[].status

string

Статус задачи. Одно из значений: “submitted”, “processing”, “succeeded” или “failed”.

data[].update_time

integer

Время обновления задачи. Unix-время в миллисекундах.Формат: `int64`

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
          "text": "The fox turns toward the camera.",
          "type": "prompt"
        },
        {
          "type": "first_frame",
          "url": "https://example.com/fox.png"
        }
      ],
      "settings": {
        "duration": 3,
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/kling-4-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/kling-4-0/code)

[Kling 4.0 Flash](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-0-flash/code)[Kling Image 4.0](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-image-4-0/code)
