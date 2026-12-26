---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-5-preview/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kling 4.5 Preview \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-26T14:00:35.201037+00:00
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

Вызов kling/kling-4.5-preview через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/kling-4.5-preview`, предоставляемой Comfy Router от Kling. **Вход:** Текст, Изображение · **Выход:** Видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `kling/kling-4.5-preview` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/kling-4.5-preview`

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
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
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
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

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
                "kling/kling-4.5-preview",
                {
                    "prompt": "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
                    "settings": {
                        "duration": 5,
                        "resolution": "480p",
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
    const handle = await comfy.models.submit("kling/kling-4.5-preview", {
      prompt: "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
      settings: {
        duration: 5,
        resolution: "480p",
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
    curl https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A lighthouse keeper climbs the stairs at dusk and lights the lamp.\", \"settings\": {\"duration\":5,\"resolution\":\"480p\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

contents

object[]

Промпт и изображения для режима «изображение в видео». Значение type каждого элемента: “prompt”, “first_frame”, “last_frame” или “refer_image”. Непустое значение `contents` выбирает режим «изображение в видео».

contents[].id

string

Идентификатор ссылки для этого изображения, выбираемый вызывающей стороной; промпт использует его как @id. Должен быть уникальным в пределах задачи. Обязателен для “refer_image”.

contents[].text

string

Текстовый промпт, когда type имеет значение “prompt”. До 52,000 английских символов или 22,000 символов не на английском языке. Обязателен при использовании референсных изображений. Чтобы сослаться на референсное изображение, напишите @, а затем его `id`.

contents[].type

string

обязательно

Тип входных данных. Одно из значений: “prompt”, “first_frame”, “last_frame” или “refer_image”. Отправьте первый кадр, первый и последний кадры либо от 1 до 9 референсных изображений. Kling отклоняет последний кадр без первого, а также референсные изображения вместе с первым или последним кадром.Возможные значения: `prompt`, `first_frame`, `last_frame`, `refer_image`

contents[].url

string

URL изображения или данные Base64, когда type имеет значение “first_frame”, “last_frame” или “refer_image”.

draft_id

string

Идентификатор видео завершённого черновика 480p, значение `data[].outputs[].id` его задачи. Выбирает draft-to-video. Принимается только черновик, созданный этим аккаунтом за последние 14 дней.

options

object

Общие настройки, например параметры водяного знака. `callback_url` и `external_task_id` не поддерживаются. `/v2/models` отклоняет запрос, в котором любой из них задан внутри `options`; `/v2/native` и `/proxy` удаляют оба до того, как запрос достигнет Kling.

options.watermark_info

object

Указывает, следует ли одновременно генерировать результаты с водяным знаком. Пользовательские водяные знаки не поддерживаются. Явное значение `null` рассматривается как отсутствующее, как это делают проверка `/proxy` Kling 4.0 и Kling.

options.watermark_info.enabled

boolean

`true` означает генерировать результат с водяным знаком, `false` означает не генерировать. По умолчанию `false`.

prompt

string

Промпт для преобразования текста в видео. До 52,000 символов на английском языке или 22,000 символов на других языках.

settings

object

Настройка вывода, например разрешение, соотношение сторон и длительность. Не используется с `draft_id`.

settings.aspect_ratio

string

Соотношение сторон (ширина:высота) видео, созданного по промпту или по референсным изображениям. По умолчанию “adaptive”: используется соотношение сторон, указанное в промпте, или 16:9, если оно не указано. При наличии первого кадра Kling игнорирует это поле, поскольку видео следует этому кадру. Явное значение null обрабатывается как отсутствующее.Возможные значения: `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `adaptive`

settings.duration

integer

Длина видео в секундах, от 3 до 45.Диапазон: `3`–`45`

settings.prompt_mode

string

Режим промпта. “director” (по умолчанию) разворачивает промпт в отдельные кадры; “precision” точно следует промпту и открыт только для аккаунтов, добавленных Kling в белый список.Возможные значения: `director`, `precision`

settings.resolution

string

Разрешение сгенерированного видео. Одно из значений: «480p» (черновик) или «1080p».Возможные значения: `480p`, `1080p`

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/kling/kling-4.5-preview/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

code

integer

Код ошибки. `0` означает успех.

data

object[]

Задачи, соответствующие запросу.

data[].create_time

integer

Время создания задачи. Временная метка Unix в миллисекундах.Формат: `int64`

data[].external_id

string

Пользовательский ID задачи для этой задачи, если он задан.

data[].id

string

Идентификатор задачи.

data[].message

string

Информация о статусе задачи, отображающая причину сбоя при неудачном выполнении задачи.

data[].outputs

object[]

Сгенерированные выходы для задачи.

data[].outputs[].duration

string

Длительность сгенерированного видео в секундах.

data[].outputs[].group_id

string

Маркер группировки, присутствующий только для сгруппированных изображений.

data[].outputs[].id

string

Идентификатор вывода, сгенерированный системой.

data[].outputs[].mp3_duration

string

Длительность сгенерированного аудио MP3 в секундах.

data[].outputs[].mp3_url

string

URL-адрес MP3 сгенерированного аудио (защита от хотлинкинга).

data[].outputs[].name

string

Название сгенерированного материала.

data[].outputs[].owned_by

string

Источник материала. «kling» обозначает официальную библиотеку; числа обозначают ID авторов.

data[].outputs[].status

string

Статус материала. Одно из значений: “succeeded” или “deleted”.

data[].outputs[].type

string

Тип содержимого на выходе. Одно из значений: «video», «image», «audio», «voice» или «element».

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

URL WAV-файла сгенерированного аудио (защищён от хотлинкинга).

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

Идентификатор запроса, сгенерированный системой.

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

Последнее изменение 25 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/kling-4-5-preview/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/kling-4-5-preview/code)

[Kling 4.0](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-4-0/code)[Kling Image 4.0](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-image-4-0/code)
