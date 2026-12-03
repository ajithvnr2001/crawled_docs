---
url: https://docs.comfy.org/ru/development/comfy-router/models/ideogram/ideogram-v4/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Ideogram 4.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:42.437229+00:00
---

# Использовать Ideogram 4.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/ideogram/ideogram-v4/code/

## На этой странице

Наверх

  * Быстрый старт
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Вход
    * Выход
  * Перед публикацией



Ideogram

# Использовать Ideogram 4.0 с Comfy Router

Копировать страницуКопировать страницу

Примеры на Python, TypeScript и cURL для создания изображений с Ideogram 4.0 по HTTP через Comfy Router, поля запроса и форма результата.

Копировать страницуКопировать страницу

Справочник по API для Ideogram 4.0. Ideogram 4.0 это модель текст в изображение от Ideogram, которая отрисовывает разборчивый текст внутри сгенерированных изображений. **Вход:** текст · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов по обычному HTTP. **ID модели:** `ideogram/ideogram-v4` **Эндпоинт:** `POST https://api.comfy.org/v2/models/ideogram/ideogram-v4`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "ideogram/ideogram-v4",
                {
                    "text_prompt": "a single red maple leaf on a plain white background, studio lighting",
                    "resolution": "1024x1024",
                    "rendering_speed": "DEFAULT",
                },
            )
    
        print("image:", result["data"][0]["url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    type Result = { data: { url: string }[] };
    const result = await comfy.models.run<Result>("ideogram/ideogram-v4", {
      text_prompt: "a single red maple leaf on a plain white background, studio lighting",
      resolution: "1024x1024",
      rendering_speed: "DEFAULT",
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.data[0].url);
    
    
    
    curl https://api.comfy.org/v2/models/ideogram/ideogram-v4 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"text_prompt\": \"a single red maple leaf on a plain white background, studio lighting\", \"resolution\": \"1024x1024\", \"rendering_speed\": \"DEFAULT\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/ideogram/ideogram-v4/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или из другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "ideogram/ideogram-v4",
                {
                    "text_prompt": "a single red maple leaf on a plain white background, studio lighting",
                    "resolution": "1024x1024",
                    "rendering_speed": "DEFAULT",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, который указал сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print("image:", result["data"][0]["url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    type Result = { data: { url: string }[] };
    const handle = await comfy.models.submit<Result>("ideogram/ideogram-v4", {
      text_prompt: "a single red maple leaf on a plain white background, studio lighting",
      resolution: "1024x1024",
      rendering_speed: "DEFAULT",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, который указал сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.data[0].url);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/ideogram/ideogram-v4/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"text_prompt\": \"a single red maple leaf on a plain white background, studio lighting\", \"resolution\": \"1024x1024\", \"rendering_speed\": \"DEFAULT\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ideogram/ideogram-v4/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/ideogram/ideogram-v4/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

enable_copyright_detection

boolean

Включить детекцию авторских прав после генерации (проверки сходства и логотипов Hive).

json_prompt

object

Структурированный промпт V4. Отключает Magic Prompt и используется напрямую. Укажите ровно одно из полей: text_prompt или json_prompt.

rendering_speed

string

по умолчанию:"\"DEFAULT\""

Настройка скорости рендеринга, которая определяет баланс между скоростью генерации и качествомВозможные значения: `DEFAULT`, `TURBO`, `QUALITY`

resolution

string

Разрешение результата в формате ШИРИНАxВЫСОТА. Не указывайте, чтобы модель сама выбрала соотношение сторон. Поддерживаемые значения 2K: 2048x2048, 1440x2880, 2880x1440, 1664x2496, 2496x1664, 1792x2240, 2240x1792, 1440x2560, 2560x1440, 1600x2560, 2560x1600, 1728x2304, 2304x1728, 1296x3168, 3168x1296, 1152x2944, 2944x1152, 1248x3328, 3328x1248, 1280x3072, 3072x1280.

text_prompt

string

Промпт на естественном языке. Автоматически включает Magic Prompt. Укажите ровно одно из полей: text_prompt или json_prompt.

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/ideogram/ideogram-v4/openapi.json`. Это тот же документ, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

created

string (date-time)

Временная метка создания генерации.Формат: `date-time`

data

object[]

Массив информации о сгенерированных изображениях.

data[].is_image_safe

boolean

Указывает, считается ли изображение безопасным.

data[].prompt

string

Промпт, использованный для генерации этого изображения.

data[].resolution

string

Разрешение сгенерированного изображения (например, ‘1024x1024’).

data[].seed

integer

Значение seed, использованное для этой генерации.

data[].style_type

string

Тип стиля, использованный для генерации (например, ‘REALISTIC’, ‘ANIME’).

data[].url

string

URL сгенерированного изображения.

## Примеры

### Вход
    
    
    {
      "text_prompt": "a single red maple leaf on a plain white background, studio lighting",
      "resolution": "1024x1024",
      "rendering_speed": "DEFAULT"
    }
    

### Выход
    
    
    {
      "response_type": "url",
      "created": "2026-08-27T21:00:00Z",
      "data": [
        {
          "url": "https://.../image.png",
          "prompt": "a single red maple leaf on a plain white background, studio lighting",
          "resolution": "1024x1024",
          "seed": 1234567890,
          "is_image_safe": true
        }
      ]
    }
    

URL временный. Скачайте изображение сразу, если вам нужно его сохранить.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/ideogram/ideogram-v4/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/ideogram/ideogram-v4/code)

[Ideogram V3](https://docs.comfy.org/ru/development/comfy-router/models/ideogram/ideogram-v3/code)[P Image Ideogram](https://docs.comfy.org/ru/development/comfy-router/models/ideogram/p-image-ideogram/code)
