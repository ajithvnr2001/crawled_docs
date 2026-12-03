---
url: https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-image-3-5/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Hunyuan Image 3.5 \u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:59.367820+00:00
---

# Использовать Hunyuan Image 3.5 в Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-image-3-5/code/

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



Tencent

# Использовать Hunyuan Image 3.5 в Comfy Router

Копировать страницуКопировать страницу

Вызов tencent/hunyuan-image-3.5 через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для модели `tencent/hunyuan-image-3.5`, предоставляемой Comfy Router от Tencent. **Вход:** текст · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов через обычный HTTP. **ID модели:** `tencent/hunyuan-image-3.5` **Эндпоинт:** `POST https://api.comfy.org/v2/models/tencent/hunyuan-image-3.5`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "tencent/hunyuan-image-3.5",
            {
                "aspect_ratio": "16:9",
                "output_format": "png",
                "prompt": "a serene mountain lake at sunrise, ultra detailed, cinematic lighting",
                "resolution": "1080p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("tencent/hunyuan-image-3.5", {
      aspect_ratio: "16:9",
      output_format: "png",
      prompt: "a serene mountain lake at sunrise, ultra detailed, cinematic lighting",
      resolution: "1080p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tencent/hunyuan-image-3.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"output_format\": \"png\", \"prompt\": \"a serene mountain lake at sunrise, ultra detailed, cinematic lighting\", \"resolution\": \"1080p\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/tencent/hunyuan-image-3.5/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "tencent/hunyuan-image-3.5",
                {
                    "aspect_ratio": "16:9",
                    "output_format": "png",
                    "prompt": "a serene mountain lake at sunrise, ultra detailed, cinematic lighting",
                    "resolution": "1080p",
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
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("tencent/hunyuan-image-3.5", {
      aspect_ratio: "16:9",
      output_format: "png",
      prompt: "a serene mountain lake at sunrise, ultra detailed, cinematic lighting",
      resolution: "1080p",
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
    curl https://api.comfy.org/v2/models/tencent/hunyuan-image-3.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"output_format\": \"png\", \"prompt\": \"a serene mountain lake at sunrise, ultra detailed, cinematic lighting\", \"resolution\": \"1080p\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hunyuan-image-3.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/tencent/hunyuan-image-3.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

Соотношение сторон в виде W:H, например 16:9.

images

string (uri)[]

Референсные изображения, по публичному https URL. На этом маршруте ОТКЛОНЯЕТСЯ: Hunyuan Image 3.5 запущен только в текстовом режиме, поэтому непустой `images` отклоняется с ошибкой 400. MPS загружает референсное изображение только по URL, доступному краулеру, и не может принимать очищенные байты, поэтому данные о местоположении из EXIF в изображениях вызывающего нельзя удалить заранее; ввод изображений пока не поддерживается. Отправляйте только промпт.

n

integer

по умолчанию:"1"

Количество изображений для генерации. Предоставляется только 1 (тарифицируемое количество).Возможные значения: `1`

negative_prompt

string

Текст, описывающий, чего изображение должно избегать.

output_format

string

Кодирование изображения для сгенерированного результата. Одно из png или jpeg.Возможные значения: `png`, `jpeg`

prompt

string

обязательно

Текстовый промпт, описывающий изображение для генерации. Обязательно: этот маршрут только текстовый, поэтому промпт является единственным принимаемым вводом. Обрезается до подписания.

resolution

string

по умолчанию:"\"1080p\""

Уровень разрешения вывода, он же тарифицируемый уровень. Одно из 720p, 1080p, 2k или 4k.Возможные значения: `720p`, `1080p`, `2k`, `4k`

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/tencent/hunyuan-image-3.5/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

Response

object

обязательно

Response.ImageUrls

string (uri)[]

обязательно

URL-адреса для скачивания сгенерированных изображений. Присутствуют и не пусты в документе, который возвращает Router; хотя бы один элемент является загружаемым URL. Это собственные ссылки Tencent, документированные как действительные около 12 часов.

Response.Message

string

Сообщение о статусе от Tencent, документированное как пустая строка при отсутствии ошибки.

Response.RequestId

string

Собственный идентификатор запроса Tencent для обращения в Tencent при устранении неполадок. Это не id задачи и не ресурс.

Response.Status

string

обязательно

Финальный статус успеха. Этот документ возвращается только для `DONE`; другие статусы MPS доходят до вызывающего Router как ошибка.Возможные значения: `DONE`

## Примеры

### Входы
    
    
    {
      "aspect_ratio": "16:9",
      "output_format": "png",
      "prompt": "a serene mountain lake at sunrise, ultra detailed, cinematic lighting",
      "resolution": "1080p"
    }
    

### Выходы
    
    
    {
      "Response": {
        "ImageUrls": [
          "https://example.invalid/tencent/hunyuan-image-3.5/generated.png"
        ],
        "Message": "",
        "RequestId": "9a1c0d4e-77b2-4e0c-8f2e-2f9a1c0d4e77",
        "Status": "DONE"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/tencent/hunyuan-image-3-5/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/tencent/hunyuan-image-3-5/code)

[Hunyuan 3D Uv](https://docs.comfy.org/ru/development/comfy-router/models/tencent/hunyuan-3d-uv/code)[Hy 3D 3.6](https://docs.comfy.org/ru/development/comfy-router/models/tencent/hy-3d-3-6/code)
