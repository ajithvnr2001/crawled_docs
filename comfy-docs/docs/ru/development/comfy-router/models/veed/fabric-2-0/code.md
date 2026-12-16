---
url: https://docs.comfy.org/ru/development/comfy-router/models/veed/fabric-2-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Fabric 2.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:37.747975+00:00
---

# Использовать Fabric 2.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/veed/fabric-2-0/code/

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



Veed

# Использовать Fabric 2.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов veed/fabric-2.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник API для `veed/fabric-2.0`, обслуживаемой Comfy Router от Veed. **Вход:** Изображение, Аудио · **Выход:** Видео + Аудио

Эта модель доступна только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/veed/fabric-2.0/requests` и опрашивайте результат, как это сделано в приведённых ниже фрагментах. Синхронный маршрут (`POST /v2/models/veed/fabric-2.0`) возвращает `403` / `not_enabled`. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и сбор результатов.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `veed/fabric-2.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/veed/fabric-2.0/requests` Router отвечает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он готов, из этого процесса или другого.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "veed/fabric-2.0",
                {
                    "audio_url": "https://static-assets.veed.io/api-examples/fabric-input.mp3",
                    "image_url": "https://static-assets.veed.io/api-examples/fabric-input.png",
                    "resolution": "720p",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели этого достаточно для другого процесса
    
            # Опрашивайте до завершения запроса, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос со статусом ошибки или отменённый вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("veed/fabric-2.0", {
      audio_url: "https://static-assets.veed.io/api-examples/fabric-input.mp3",
      image_url: "https://static-assets.veed.io/api-examples/fabric-input.png",
      resolution: "720p",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели этого достаточно для другого процесса
    
    // Опрашивайте до завершения запроса, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос со статусом ошибки или отменённый отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/veed/fabric-2.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_url\": \"https://static-assets.veed.io/api-examples/fabric-input.mp3\", \"image_url\": \"https://static-assets.veed.io/api-examples/fabric-input.png\", \"resolution\": \"720p\"}"
    
    # 2. Опрашивайте до статуса COMPLETED, выжидая указанное в каждом ответе число секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veed/fabric-2.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/veed/fabric-2.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

audio_url

string

обязательно

Публичный http(s) URL аудиодорожки, под которую нужно синхронизировать губы. Длительность видео равна длительности аудио и составляет не более 5 минут; более длинную дорожку VEED отклоняет с ошибкой `audio_too_long` и не списывает кредиты. Видеофайл не принимается, даже если в нём есть аудиодорожка.

image_url

string

обязательно

Публичный http(s) URL изображения для анимации. На изображении должно быть чётко видно лицо.

resolution

string

Необязательное разрешение выходного видео. Если параметр не указан, VEED рендерит 1080p. Цена за секунду растёт с разрешением.Возможные значения: `720p`, `1080p`, `2k`

Документ сформирован из схемы, которую Router отдаёт по `GET /v2/models/veed/fabric-2.0/openapi.json`; это тот же документ, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

data

object

data.credits_charged

integer

Кредиты, которые VEED списал за задачу. Присутствует после перехода задачи в статус COMPLETED.

data.credits_estimated

integer

Кредиты, которые VEED оценил до запуска задачи. Присутствует только в ответе на отправку.

data.error

object

Информация об ошибке. Присутствует после перехода задачи в статус FAILED.

data.error.code

string

Машиночитаемый код ошибки.

data.error.details

object[]

data.error.message

string

Человекочитаемое сообщение об ошибке.

data.job_id

string

ID задачи, используемый для опроса статуса.

data.result

object

Созданные медиафайлы. Присутствует после перехода задачи в статус COMPLETED. Видеомаршруты возвращают `video`, Clean Audio возвращает `audio`, а Video Background Removal возвращает `files`.

data.result.audio

object

data.result.audio.content_type

string

MIME-тип файла.

data.result.audio.file_name

string

Имя файла.

data.result.audio.file_size

integer

Размер файла в байтах.Формат: `int64`

data.result.audio.url

string

URL, по которому можно скачать файл.

data.result.files

object[]

Результат Video Background Removal. Один WebM с альфа-каналом для `vp9` или видео в RGB и альфа-мат для `h264`.

data.result.files[].content_type

string

MIME-тип файла.

data.result.files[].file_name

string

Имя файла.

data.result.files[].file_size

integer

Размер файла в байтах.Формат: `int64`

data.result.files[].url

string

URL, по которому можно скачать файл.

data.result.video

object

data.result.video.content_type

string

MIME-тип файла.

data.result.video.file_name

string

Имя файла.

data.result.video.file_size

integer

Размер файла в байтах.Формат: `int64`

data.result.video.url

string

URL, по которому можно скачать файл.

data.status

string

Статус задачи: PROCESSING, COMPLETED, FAILED или CANCELLED.

## Примеры

### Входы
    
    
    {
      "audio_url": "https://static-assets.veed.io/api-examples/fabric-input.mp3",
      "image_url": "https://static-assets.veed.io/api-examples/fabric-input.png",
      "resolution": "720p"
    }
    

### Выходы
    
    
    {
      "data": {
        "credits_charged": 31,
        "job_id": "33250068-033e-4aa6-a4b5-a0de6e3bdc95",
        "result": {
          "video": {
            "content_type": "video/mp4",
            "url": "https://example.invalid/veed/video.mp4"
          }
        },
        "status": "COMPLETED"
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

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/veed/fabric-2-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/veed/fabric-2-0/code)

[Fabric 1.0](https://docs.comfy.org/ru/development/comfy-router/models/veed/fabric-1-0/code)[Fabric H3](https://docs.comfy.org/ru/development/comfy-router/models/veed/fabric-h3/code)
