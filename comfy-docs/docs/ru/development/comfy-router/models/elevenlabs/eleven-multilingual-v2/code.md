---
url: https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Eleven Multilingual V2 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:37.739881+00:00
---

# Использовать Eleven Multilingual V2 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code/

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



Elevenlabs

# Использовать Eleven Multilingual V2 с Comfy Router

Копировать страницуКопировать страницу

Вызов elevenlabs/eleven_multilingual_v2 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `elevenlabs/eleven_multilingual_v2`, предоставляемого Comfy Router от Elevenlabs. **Вход:** Текст · **Выход:** Аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по чистому HTTP. **ID модели:** `elevenlabs/eleven_multilingual_v2` **Эндпоинт:** `POST https://api.comfy.org/v2/models/elevenlabs/eleven_multilingual_v2`

  * Дождаться результата

  * Отправить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "elevenlabs/eleven_multilingual_v2",
            {
                "text": "Hello from Comfy Router.",
                "voice_id": "21m00Tcm4TlvDq8ikWAM",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("elevenlabs/eleven_multilingual_v2", {
      text: "Hello from Comfy Router.",
      voice_id: "21m00Tcm4TlvDq8ikWAM",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_multilingual_v2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"text\": \"Hello from Comfy Router.\", \"voice_id\": \"21m00Tcm4TlvDq8ikWAM\"}"
    

То же тело запроса, отправленное в `POST https://api.comfy.org/v2/models/elevenlabs/eleven_multilingual_v2/requests`. Router отвечает `201` с `request_id` сразу после того, как запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "elevenlabs/eleven_multilingual_v2",
                {
                    "text": "Hello from Comfy Router.",
                    "voice_id": "21m00Tcm4TlvDq8ikWAM",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("elevenlabs/eleven_multilingual_v2", {
      text: "Hello from Comfy Router.",
      voice_id: "21m00Tcm4TlvDq8ikWAM",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_multilingual_v2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"text\": \"Hello from Comfy Router.\", \"voice_id\": \"21m00Tcm4TlvDq8ikWAM\"}"
    
    # 2. Опрашивайте, пока status не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/elevenlabs/eleven_multilingual_v2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_multilingual_v2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

apply_language_text_normalization

boolean

по умолчанию:"false"

Управляет нормализацией текста для конкретного языка. Может сильно увеличить задержку. Сейчас поддерживается только для японского.

apply_text_normalization

string

по умолчанию:"\"auto\""

Управляет нормализацией текста. ‘auto’ позволяет системе решить самостоятельно, ‘on’ всегда применяет нормализацию, ‘off’ пропускает нормализацию.Возможные значения: `auto`, `on`, `off`

language_code

string

Код языка (ISO 639-1), который нужно принудительно задать для модели. Если он не поддерживается, возвращается ошибка.

model_id

string

по умолчанию:"\"eleven_multilingual_v2\""

Идентификатор используемой модели. Чтобы получить список доступных моделей, выполните запрос /v1/models.

next_request_ids

string[]

ID запросов следующих генераций для обеспечения непрерывности. Максимум 3.

next_text

string

Текст, который идёт после этого запроса; используется для улучшения непрерывности речи.

previous_request_ids

string[]

ID запросов предыдущих генераций для обеспечения непрерывности. Максимум 3.

previous_text

string

Текст, который шёл до этого запроса; используется для улучшения непрерывности речи.

pronunciation_dictionary_locators

object[]

Список локаторов словарей произношения (id, version_id). Максимум 3 на запрос.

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

Начальное значение для детерминированной генерации. Должно быть от 0 до 4294967295.Диапазон: от `0` до `4294967295`

text

string

обязательно

Текст, который будет преобразован в речь.

use_pvc_as_ivc

boolean

по умолчанию:"false"

Устаревший параметр. Если true, используется IVC-версия голоса вместо PVC.

voice_settings

object

Настройки голоса

voice_settings.similarity_boost

number

по умолчанию:"0.75"

Насколько точно ИИ придерживается оригинального голоса при его воспроизведении.Диапазон: от `0` до `1`Формат: `double`

voice_settings.speed

number

по умолчанию:"1"

Настройка скорости. 1.0 — значение по умолчанию, меньшие значения замедляют, большие ускоряют.Диапазон: от `0.7` до `1.2`Формат: `double`

voice_settings.stability

number

по умолчанию:"0.5"

Стабильность голоса. Меньшие значения дают более широкий эмоциональный диапазон.Диапазон: от `0` до `1`Формат: `double`

voice_settings.style

number

по умолчанию:"0"

Усиление стиля. Подчёркивает стиль оригинального диктора.Диапазон: от `0` до `1`Формат: `double`

voice_settings.use_speaker_boost

boolean

по умолчанию:"true"

Повышает сходство с оригинальным диктором. Требует больших вычислительных затрат.

voice_id

string

обязательно

ID используемого голоса, только буквы и цифры. Router подставляет его в путь запроса к ElevenLabs.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/elevenlabs/eleven_multilingual_v2/openapi.json`, — того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

*/*

string (binary)

Необработанные байты аудио. Content-Type и кодировка соответствуют запрошенному output_format и передаются от ElevenLabs. Пример — это заглушка для бинарного тела, а не JSON или base64.

## Примеры

### Вход
    
    
    {
      "text": "Hello from Comfy Router.",
      "voice_id": "21m00Tcm4TlvDq8ikWAM"
    }
    

### Выход

Двоичное тело: необработанные байты, а не документ JSON, возвращается как `*/*`, поэтому JSON-примера для показа нет. `Content-Type` и кодировка ответа соответствуют запросу, как описано в схеме выходных данных выше.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code)

[Swing Sketch](https://docs.comfy.org/ru/development/comfy-router/models/cartwheel/swing-sketch/code)[Eleven Sfx V2](https://docs.comfy.org/ru/development/comfy-router/models/elevenlabs/eleven-sfx-v2/code)
