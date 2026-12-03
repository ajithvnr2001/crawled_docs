---
url: https://docs.comfy.org/ru/development/comfy-router/models/wavespeed/seedvr2/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Seedvr 2 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:05.720606+00:00
---

# Использовать Seedvr 2 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/wavespeed/seedvr2/code/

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

# Использовать Seedvr 2 с Comfy Router

Копировать страницуКопировать страницу

Вызов wavespeed/seedvr2 через Comfy Router: конечная точка, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `wavespeed/seedvr2`, предоставляемый Comfy Router от WaveSpeed. **Вход:** Изображение · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Во фрагментах на Python и TypeScript используются Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов напрямую по HTTP. **ID модели:** `wavespeed/seedvr2` **Эндпоинт:** `POST https://api.comfy.org/v2/models/wavespeed/seedvr2`

  * Дождаться результата

  * Отправить в очередь и забрать результат позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "wavespeed/seedvr2",
            {
                "image": "https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg",
                "target_resolution": "4k",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("wavespeed/seedvr2", {
      image: "https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg",
      target_resolution: "4k",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/wavespeed/seedvr2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg\", \"target_resolution\": \"4k\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/wavespeed/seedvr2/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. В разделе [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описаны статус, отмена и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "wavespeed/seedvr2",
                {
                    "image": "https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg",
                    "target_resolution": "4k",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("wavespeed/seedvr2", {
      image: "https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg",
      target_resolution: "4k",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/wavespeed/seedvr2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg\", \"target_resolution\": \"4k\"}"
    
    # 2. Опрашивать, пока статус не станет COMPLETED, выдерживая Retry-After секунд из каждого ответа.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/wavespeed/seedvr2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение результата. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/wavespeed/seedvr2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

enable_base64_output

boolean

по умолчанию:"false"

Если включено, результат будет закодирован в строку BASE64 вместо URL.

image

string

обязательно

URL изображения для увеличения разрешения.

output_format

string

по умолчанию:"\"jpeg\""

Формат выходного изображения.Возможные значения: `jpeg`, `png`, `webp`

target_resolution

string

по умолчанию:"\"4k\""

Целевое разрешение выходного изображения.Возможные значения: `2k`, `4k`, `8k`

Схема сгенерирована из документа, который Router отдаёт по адресу `GET /v2/models/wavespeed/seedvr2/openapi.json`, того же самого документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

code

integer

Собственный код статуса обёртки WavespeedAI, повторяющий HTTP-статус (200 в документе, который описывает эта схема). Некоторые сбои Wavespeed сообщает здесь, а не в транспортном статусе.

data

object

обязательно

data.created_at

string

Отметка времени в формате ISO-8601, когда Wavespeed создал предсказание.

data.error

string

Причина сбоя в свободной форме от Wavespeed, пустая строка, если сбоя нет. Предсказание, которое действительно завершилось ошибкой, доходит до вызывающего Router как ошибка Comfy Router, а не как этот документ.

data.id

string

Идентификатор Wavespeed для предсказания, которое Router отправил и опрашивал.

data.model

string

Идентификатор модели Wavespeed, на которой выполнялось предсказание.

data.outputs

string[]

обязательно

Завершённая генерация. Присутствует и не пуста в документе, который возвращает Router; этот список и есть результат. Каждый элемент - это URL сгенерированного содержимого (MP4 для `wavespeed/flashvsr`, изображение для двух моделей увеличения разрешения) или, для двух идентификаторов изображений, когда в запросе задан `enable_base64_output`, сами байты в кодировке base64. Ссылки принадлежат Wavespeed и имеют срок действия.

data.status

string

обязательно

Терминальное состояние предсказания так, как его записал Wavespeed. Здесь оно не сужено до перечисления: Router передаёт значение без изменений, а классификатор опроса приводит его к нижнему регистру перед сравнением, поэтому успешный результат вполне может прийти как `completed`, `succeeded`, `success` или `done` в любом регистре.

data.timings

object

Собственные измерения времени Wavespeed.

data.timings.inference

integer

Время вывода в миллисекундах. Это число Wavespeed, а не списанные средства Comfy.

data.urls

object

Собственные ссылки Wavespeed для предсказания.

data.urls.get

string

URL результата предсказания, который опрашивал Router.

message

string

Сообщение о статусе обёртки, например `success`.

## Примеры

### Входы
    
    
    {
      "image": "https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg",
      "target_resolution": "4k"
    }
    

### Выходы
    
    
    {
      "code": 200,
      "data": {
        "created_at": "2027-01-01T00:00:00Z",
        "error": "",
        "id": "3f6c1a90-2b47-4d18-9a55-7c0e8b21d4f3",
        "outputs": [
          "https://example.invalid/wavespeed/seedvr2/upscaled.png"
        ],
        "status": "completed",
        "timings": {
          "inference": 4200
        }
      },
      "message": "success"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/wavespeed/seedvr2/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/wavespeed/seedvr2/code)

[Flashvsr](https://docs.comfy.org/ru/development/comfy-router/models/wavespeed/flashvsr/code)[Ultimate Image Upscaler](https://docs.comfy.org/ru/development/comfy-router/models/wavespeed/ultimate-image-upscaler/code)
