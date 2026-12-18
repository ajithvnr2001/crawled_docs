---
url: https://docs.comfy.org/ru/development/comfy-router/models/wavespeed/flashvsr/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Flashvsr \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:43:00.135048+00:00
---

# Использовать Flashvsr с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/wavespeed/flashvsr/code/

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



WaveSpeed

# Использовать Flashvsr с Comfy Router

Копировать страницуКопировать страницу

Вызов wavespeed/flashvsr через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `wavespeed/flashvsr`, предоставляемой Comfy Router от WaveSpeed. **Вход:** Видео · **Выход:** Видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `wavespeed/flashvsr` **Эндпоинт:** `POST https://api.comfy.org/v2/models/wavespeed/flashvsr`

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
            "wavespeed/flashvsr",
            {
                "duration": 30,
                "target_resolution": "1080p",
                "video": "https://samplelib.com/mp4/sample-30s.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("wavespeed/flashvsr", {
      duration: 30,
      target_resolution: "1080p",
      video: "https://samplelib.com/mp4/sample-30s.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/wavespeed/flashvsr \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 30, \"target_resolution\": \"1080p\", \"video\": \"https://samplelib.com/mp4/sample-30s.mp4\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/wavespeed/flashvsr/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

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
                "wavespeed/flashvsr",
                {
                    "duration": 30,
                    "target_resolution": "1080p",
                    "video": "https://samplelib.com/mp4/sample-30s.mp4",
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
    const handle = await comfy.models.submit("wavespeed/flashvsr", {
      duration: 30,
      target_resolution: "1080p",
      video: "https://samplelib.com/mp4/sample-30s.mp4",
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
    curl https://api.comfy.org/v2/models/wavespeed/flashvsr/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 30, \"target_resolution\": \"1080p\", \"video\": \"https://samplelib.com/mp4/sample-30s.mp4\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/wavespeed/flashvsr/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/wavespeed/flashvsr/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

duration

number

обязательно

Длительность видео в секундах

target_resolution

string

по умолчанию:"\"1080p\""

Целевое разрешение для upscale.Возможные значения: `720p`, `1080p`, `2k`, `4k`

video

string

обязательно

Видео для апскейла. Может быть URL-адресом видеофайла или видео в кодировке base64.

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/wavespeed/flashvsr/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

code

integer

Собственный код статуса конверта WavespeedAI, повторяющий HTTP-статус (200 в документе, который описывает эта схема). Wavespeed сообщает здесь о некоторых сбоях, а не в статусе транспорта.

data

object

обязательно

data.created_at

string

Отметка времени в формате ISO-8601, когда Wavespeed создал прогноз.

data.error

string

Причина сбоя от Wavespeed в виде текста произвольной формы; пустая строка, если причины нет. Предсказание, которое действительно завершилось сбоем, передаётся вызывающему коду Router как ошибка Comfy Router, а не как этот документ.

data.id

string

Идентификатор Wavespeed для прогноза, который Router отправил и опрашивал.

data.model

string

Идентификатор модели Wavespeed, на которой выполнялся прогноз.

data.outputs

string[]

обязательно

Завершённая генерация. Присутствует и не пусто в документе, который возвращает Router; этот список И ЕСТЬ результат. Каждый элемент — это URL на сгенерированное содержимое (MP4 для `wavespeed/flashvsr`, изображение для двух апскейлеров) или, для двух идентификаторов изображений, когда в запросе задан `enable_base64_output`, сами байты в кодировке base64. Ссылки принадлежат Wavespeed и истекают.

data.status

string

обязательно

Конечное состояние прогноза в том виде, как его записал Wavespeed. Здесь оно не сужено до перечисления: Router пересылает значение без изменений, а классификатор опроса приводит его к нижнему регистру перед сравнением, поэтому успех может законно прийти как `completed`, `succeeded`, `success` или `done`, в любом регистре.

data.timings

object

Собственные измерения времени Wavespeed.

data.timings.inference

integer

Время вывода в миллисекундах. Это значение Wavespeed, а не списание средств Comfy.

data.urls

object

Собственные ссылки Wavespeed для предсказания.

data.urls.get

string

URL результата предсказания, который опрашивал Router.

message

string

Сообщение о статусе конверта, например `success`.

## Примеры

### Входы
    
    
    {
      "duration": 30,
      "target_resolution": "1080p",
      "video": "https://samplelib.com/mp4/sample-30s.mp4"
    }
    

### Выходы
    
    
    {
      "code": 200,
      "data": {
        "created_at": "2027-01-01T00:00:00Z",
        "error": "",
        "id": "3f6c1a90-2b47-4d18-9a55-7c0e8b21d4f3",
        "outputs": [
          "https://example.invalid/wavespeed/flashvsr/upscaled.mp4"
        ],
        "status": "completed",
        "timings": {
          "inference": 128000
        }
      },
      "message": "success"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/wavespeed/flashvsr/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/wavespeed/flashvsr/code)

[Wan 3.0 Video](https://docs.comfy.org/ru/development/comfy-router/models/wan/wan3-0-video/code)[Seedvr 2](https://docs.comfy.org/ru/development/comfy-router/models/wavespeed/seedvr2/code)
