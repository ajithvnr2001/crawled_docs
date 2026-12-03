---
url: https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-sfx-v3/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Eleven Sfx V3 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:37.909905+00:00
---

# Использовать Eleven Sfx V3 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-sfx-v3/code/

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



Elevenlabs

# Использовать Eleven Sfx V3 с Comfy Router

Копировать страницуКопировать страницу

Вызов elevenlabs/eleven_sfx_v3 через Comfy Router: конечная точка, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `elevenlabs/eleven_sfx_v3`, предоставляемого Comfy Router от Elevenlabs. **Вход:** Текст · **Выход:** Аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL представляет собой тот же вызов через обычный HTTP. **ID модели:** `elevenlabs/eleven_sfx_v3` **Эндпоинт:** `POST https://api.comfy.org/v2/models/elevenlabs/eleven_sfx_v3`

  * Дождаться результата

  * Поставить в очередь и получить позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "elevenlabs/eleven_sfx_v3",
            {
                "duration_seconds": 5,
                "text": "A distant rumble of thunder rolling across a valley.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("elevenlabs/eleven_sfx_v3", {
      duration_seconds: 5,
      text: "A distant rumble of thunder rolling across a valley.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_sfx_v3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_seconds\": 5, \"text\": \"A distant rumble of thunder rolling across a valley.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/elevenlabs/eleven_sfx_v3/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. Страница [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "elevenlabs/eleven_sfx_v3",
                {
                    "duration_seconds": 5,
                    "text": "A distant rumble of thunder rolling across a valley.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивает сервер, пока запрос не завершится, выжидая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("elevenlabs/eleven_sfx_v3", {
      duration_seconds: 5,
      text: "A distant rumble of thunder rolling across a valley.",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивает сервер, пока запрос не завершится, выжидая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_sfx_v3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_seconds\": 5, \"text\": \"A distant rumble of thunder rolling across a valley.\"}"
    
    # 2. Опрос, пока статус не станет COMPLETED, с ожиданием Retry-After секунд из каждого ответа.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/elevenlabs/eleven_sfx_v3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_sfx_v3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

duration_seconds

number

обязательно

Длительность генерируемого звука в секундах. Должна быть не менее 0.5 и не более 30. ОБЯЗАТЕЛЬНО на этом маршруте: в отличие от исходного API ElevenLabs, который подбирает оптимальную длительность, когда поле равно null, этот маршрут отклоняет запрос, в котором оно опущено, с ошибкой 400 «Duration is required». Поле остаётся nullable только для того, чтобы явный null оставался корректным документом; такой запрос всё равно отклоняется. Именно это значение является величиной, по которой тарифицируется запрос.Диапазон: от `0.5` до `30`Формат: `double`

loop

boolean

по умолчанию:"false"

Создавать ли звуковой эффект, который зацикливается плавно.

model_id

string

Идентификатор модели, который используется для генерации звука. Этот маршрут принимает только Comfy-id из перечисления в запросе v1; любое другое значение отклоняется с ошибкой 400 до того, как запрос достигнет ElevenLabs. Каждое из них является id Comfy для модели ElevenLabs (модель ‘eleven_sfx_v2’ это та, которую ElevenLabs называет ‘eleven_text_to_sound_v2’). Прокси переписывает передаваемое тело в написание вендора, которого требует собственное перечисление ElevenLabs (оно отклоняет ‘eleven_sfx_v2’ с ошибкой 422), поэтому вызывающая сторона никогда не отправляет id вендора. Его НЕТ в списке `required` этой схемы, потому что Comfy Router заполняет его из сегмента пути `{model}` в /v2/models/elevenlabs/{model}, поэтому вызывающая сторона Router его опускает.

prompt_influence

number

Более высокое влияние промпта заставляет генерацию точнее следовать промпту, а также делает генерации менее вариативными. Должно быть значением от 0 до 1. По умолчанию 0.3.Диапазон: от `0` до `1`Формат: `double`

text

string

обязательно

Текст, который будет преобразован в звуковой эффект.

Создано из схемы, которую Router отдаёт по адресу `GET /v2/models/elevenlabs/eleven_sfx_v3/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

*/*

string (binary)

Необработанные байты аудио. Content-Type и кодировка соответствуют запрошенному output_format и передаются от ElevenLabs. Пример является заполнителем для бинарного тела, а не JSON или base64.

## Примеры

### Входы
    
    
    {
      "duration_seconds": 5,
      "text": "A distant rumble of thunder rolling across a valley."
    }
    

### Выходы

Двоичное тело: необработанные байты, а не JSON-документ, возвращается как `*/*`, поэтому примера JSON нет. `Content-Type` ответа и кодировка соответствуют запросу, как описано в схеме выходов выше.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/elevenlabs/eleven-sfx-v3/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/elevenlabs/eleven-sfx-v3/code)

[Eleven Sfx V2](https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-sfx-v2/code)[Eleven V3](https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-v3/code)
