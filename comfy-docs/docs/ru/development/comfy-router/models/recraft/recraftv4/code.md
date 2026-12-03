---
url: https://docs.comfy.org/ru/development/comfy-router/models/recraft/recraftv4/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Recraft V4 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:54.735229+00:00
---

# Использовать Recraft V4 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/recraft/recraftv4/code/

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



Recraft

# Использовать Recraft V4 с Comfy Router

Копировать страницуКопировать страницу

Вызов recraft/recraftv4 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `recraft/recraftv4`, предоставляемого Comfy Router от Recraft. **Вход:** текст · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по обычному HTTP. **ID модели:** `recraft/recraftv4` **Эндпоинт:** `POST https://api.comfy.org/v2/models/recraft/recraftv4`

  * Дождаться результата

  * Поставить в очередь и получить позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "recraft/recraftv4",
            {
                "n": 1,
                "prompt": "A single red maple leaf on a plain white background.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("recraft/recraftv4", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/recraft/recraftv4 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/recraft/recraftv4/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирают, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "recraft/recraftv4",
                {
                    "n": 1,
                    "prompt": "A single red maple leaf on a plain white background.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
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
    const handle = await comfy.models.submit("recraft/recraftv4", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/recraft/recraftv4/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/recraft/recraftv4/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение результата. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/recraft/recraftv4/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

controls

object

Параметры управления для сгенерированного изображения

controls.artistic_level

integer

Определяет художественный тон изображения. На простом уровне человек смотрит прямо в камеру в статичном и чистом стиле. Динамичные и эксцентричные уровни добавляют движение и креативность.Диапазон: от `0` до `5`

controls.background_color

object

Значения цвета в RGB

controls.background_color.rgb

integer[]

обязательно

controls.colors

object[]

Массив предпочтительных цветов

controls.colors[].rgb

integer[]

обязательно

controls.no_text

boolean

Не встраивать текстовые макеты

model

string

Модель для генерации (например, “recraftv3”). Это поле НЕ ограничено перечислением: прокси пересылает всё, что отправляет вызывающий код. Написания, которые поставляет Comfy, то есть набор, к которому Comfy Router обращается как `recraft/<model>`: recraftv2, recraftv3, recraftv4, recraftv4_pro, recraftv4_1, recraftv4_1_flash_v2, recraftv4_1_utility, recraftv4_1_pro, recraftv4_1_utility_pro, recraftv4_styles, recraftv4_styles_pro, recraftv4_1_vector, recraftv4_1_utility_vector, recraftv4_1_pro_vector, recraftv4_1_utility_pro_vector, recraftv4_styles_vector и recraftv4_styles_pro_vector. Они перечислены здесь явно, а не названы по ссылке, потому что компонент RecraftGenerationModel, который их объявляет, ни на что не ссылается через `$ref` и поэтому исключается из спецификации, отдаваемой по GET /openapi, так что указатель на него был бы битым в отдаваемом документе. Кроме того, четыре написания `recraftv4_styles*` требуют `style_id`, см. это поле.

n

integer

Количество изображений для генерации. Recraft принимает от 1 до 6.Диапазон: от `1` до `6`

prompt

string

обязательно

Текстовый промпт, описывающий изображение для генерации

response_format

string

Возможные значения: `url`, `b64_json`

size

string

Размер сгенерированного изображения (например, “1024x1024”)

style

string

Стиль, применяемый к сгенерированному изображению (например, “digital_illustration”)

style_id

string

Идентификатор стиля, применяемый к сгенерированному изображению (например, “123e4567-e89b-12d3-a456-426614174000”). Если указан style_id, style указывать не следует. ОБЯЗАТЕЛЕН для четырёх моделей `recraftv4_styles*`: Recraft отклоняет такие запросы без style_id или ссылки на стиль. Получите его с помощью `POST /proxy/recraft/styles`, который этот же прокси обслуживает с теми же учётными данными. Ничто на этом маршруте не проверяет эту пару: тело пересылается в Recraft без изменений, поэтому вызов `recraftv4_styles*` без него доходит до партнёра и возвращается с ошибкой 4xx.

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/recraft/recraftv4/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

created

integer

обязательно

Отметка времени Unix, когда была создана генерация

credits

integer

обязательно

Количество кредитов, использованных для генерации

data

object[]

обязательно

Массив с информацией о сгенерированных изображениях

data[].b64_json

string

Данные изображения в кодировке Base64 (присутствует вместо `url`, если в запросе задан `response_format: b64_json`)

data[].image_id

string

Уникальный идентификатор сгенерированного изображения

data[].url

string

URL для доступа к сгенерированному изображению (присутствует, если `response_format` равен `url`, что является значением по умолчанию)

style_id

string

Итоговый идентификатор стиля, возвращаемый Recraft при использовании ссылок на стиль (особенно для моделей с обязательным вводом recraftv4_styles*); его можно повторно использовать как `style_id` в последующих запросах.

## Примеры

### Входы
    
    
    {
      "n": 1,
      "prompt": "A single red maple leaf on a plain white background."
    }
    

### Выходы
    
    
    {
      "created": 1767225600,
      "credits": 1,
      "data": [
        {
          "image_id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
          "url": "https://example.invalid/recraft/recraftv3/generated.png"
        }
      ]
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/recraft/recraftv4/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/recraft/recraftv4/code)

[Recraft V4 Styles](https://docs.comfy.org/ru/development/comfy-router/models/recraft/recraftv4-styles/code)[Aleph 2](https://docs.comfy.org/ru/development/comfy-router/models/runway/aleph2/code)
