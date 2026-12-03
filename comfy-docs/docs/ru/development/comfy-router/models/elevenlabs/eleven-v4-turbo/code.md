---
url: https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-v4-turbo/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Eleven V4 Turbo \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:37.838167+00:00
---

# Использовать Eleven V4 Turbo с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-v4-turbo/code/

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

# Использовать Eleven V4 Turbo с Comfy Router

Копировать страницуКопировать страницу

Вызов elevenlabs/eleven_v4_turbo через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `elevenlabs/eleven_v4_turbo`, предоставляемая Comfy Router от Elevenlabs. **Вход:** текст · **Выход:** аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL это тот же вызов по чистому HTTP. **ID модели:** `elevenlabs/eleven_v4_turbo` **Эндпоинт:** `POST https://api.comfy.org/v2/models/elevenlabs/eleven_v4_turbo`

  * Дождаться результата

  * Отправить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "elevenlabs/eleven_v4_turbo",
            {
                "inputs": [
                    {
                        "text": "Hello from Comfy Router.",
                        "voice_id": "21m00Tcm4TlvDq8ikWAM",
                    },
                ],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("elevenlabs/eleven_v4_turbo", {
      inputs: [
        {
          text: "Hello from Comfy Router.",
          voice_id: "21m00Tcm4TlvDq8ikWAM",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_v4_turbo \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [{\"text\":\"Hello from Comfy Router.\",\"voice_id\":\"21m00Tcm4TlvDq8ikWAM\"}]}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/elevenlabs/eleven_v4_turbo/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "elevenlabs/eleven_v4_turbo",
                {
                    "inputs": [
                        {
                            "text": "Hello from Comfy Router.",
                            "voice_id": "21m00Tcm4TlvDq8ikWAM",
                        },
                    ],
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
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("elevenlabs/eleven_v4_turbo", {
      inputs: [
        {
          text: "Hello from Comfy Router.",
          voice_id: "21m00Tcm4TlvDq8ikWAM",
        },
      ],
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправьте запрос. Router ответит 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_v4_turbo/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [{\"text\":\"Hello from Comfy Router.\",\"voice_id\":\"21m00Tcm4TlvDq8ikWAM\"}]}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/elevenlabs/eleven_v4_turbo/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Заберите результат. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_v4_turbo/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

apply_text_normalization

string

по умолчанию:"\"auto\""

Управляет нормализацией текста с помощью трёх режимов: ‘auto’ - система автоматически решает, применять ли нормализацию текста ‘on’ - нормализация текста применяется всегда ‘off’ - нормализация текста пропускаетсяВозможные значения: `auto`, `on`, `off`

inputs

object[]

обязательно

Список входов диалога, каждый из которых содержит текст и ID голоса, которые будут преобразованы в речь. Максимальное количество уникальных ID голосов: 10.

inputs[].text

string

обязательно

Текст, который будет преобразован в речь.

inputs[].voice_id

string

обязательно

ID голоса, который будет использоваться для генерации.

language_code

string

Код языка (ISO 639-1), используемый для принудительного задания языка модели и нормализации текста. Если модель не поддерживает указанный код языка, будет возвращена ошибка.

model_id

string

Идентификатор модели, которая будет использована. Этот маршрут принимает ‘eleven_v3’, ‘eleven_v4’ и ‘eleven_v4_turbo’ и ничего больше; любое другое значение отклоняется с кодом 400 до того, как запрос достигнет ElevenLabs. Рекомендация ElevenLabs запрашивать GET /v1/models для получения доступного набора НЕ описывает этот маршрут, который обслуживает только эти модели. Поле НЕ входит в список `required` этой схемы, потому что Comfy Router заполняет его из сегмента пути `{model}` в /v2/models/elevenlabs/{model}, поэтому вызывающая сторона Router его опускает.

pronunciation_dictionary_locators

object[]

Список локаторов словарей произношения (id, version_id), которые будут применены к тексту. Они применяются по порядку. В одном запросе можно указать до 3 локаторов.

pronunciation_dictionary_locators[].pronunciation_dictionary_id

string

обязательно

ID словаря произношения

pronunciation_dictionary_locators[].version_id

string

обязательно

ID версии словаря произношения

seed

integer

Если указано, система приложит максимум усилий для детерминированной выборки. Повторные запросы с тем же seed и параметрами должны возвращать одинаковый результат. Должно быть целым числом от 0 до 4294967295.Диапазон: от `0` до `4294967295`

settings

object

Настройки, управляющие генерацией диалога

settings.stability

number

по умолчанию:"0.5"

Определяет, насколько стабилен голос и насколько велика случайность между генерациями. Более низкие значения дают голосу более широкий эмоциональный диапазон. Более высокие значения могут привести к монотонному голосу с ограниченным набором эмоций.Формат: `double`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/elevenlabs/eleven_v4_turbo/openapi.json`, того же документа, с которым он проверяет вызов перед тем, как запрос достигнет провайдера.

### Выходы

*/*

string (binary)

Необработанные байты аудио. Content-Type и кодировка соответствуют запрошенному output_format и передаются от ElevenLabs. Пример является заглушкой для бинарного тела, а не JSON или base64.

## Примеры

### Входы
    
    
    {
      "inputs": [
        {
          "text": "Hello from Comfy Router.",
          "voice_id": "21m00Tcm4TlvDq8ikWAM"
        }
      ]
    }
    

### Выходы

Двоичное тело ответа: не документ JSON, а необработанные байты, возвращаемые как `*/*`, поэтому примера JSON для показа нет. Заголовок `Content-Type` и кодировка ответа соответствуют запросу, как описано в схеме выходов выше.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/elevenlabs/eleven-v4-turbo/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/elevenlabs/eleven-v4-turbo/code)

[Eleven V3](https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-v3/code)[Eleven V4](https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-v4/code)
