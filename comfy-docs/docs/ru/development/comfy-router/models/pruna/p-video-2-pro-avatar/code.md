---
url: https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-2-pro-avatar/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c P Video 2 Pro Avatar \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:53.224497+00:00
---

# Использовать P Video 2 Pro Avatar с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-2-pro-avatar/code/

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



Pruna

# Использовать P Video 2 Pro Avatar с Comfy Router

Копировать страницуКопировать страницу

Вызов pruna/p-video-2-pro-avatar через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `pruna/p-video-2-pro-avatar`, предоставляемой Comfy Router от Pruna. **Вход:** Изображение, Аудио, Текст · **Выход:** Видео + Аудио

Эта модель работает только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests` и опрашивайте результат, как показано во фрагментах ниже. Синхронный маршрут (`POST /v2/models/pruna/p-video-2-pro-avatar`) возвращает `403` / `not_enabled`. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `pruna/p-video-2-pro-avatar` **Эндпоинт:** `POST https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests` Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого.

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
                "pruna/p-video-2-pro-avatar",
                {
                    "input": {
                        "audio": "https://example.com/speech.mp3",
                        "image": "https://example.com/portrait.png",
                        "resolution": "768p",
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
    const handle = await comfy.models.submit("pruna/p-video-2-pro-avatar", {
      input: {
        audio: "https://example.com/speech.mp3",
        image: "https://example.com/portrait.png",
        resolution: "768p",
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
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"audio\":\"https://example.com/speech.mp3\",\"image\":\"https://example.com/portrait.png\",\"resolution\":\"768p\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Параметры P-Video-2-Pro Avatar. Задача оплачивается за каждую секунду возвращённого видео, измеряемую по возвращённому файлу и округляемую вниз до целой секунды, по тарифу для `resolution`.

input.audio

string

URI аудио речи, от 1 секунды до 3 минут, не более 64 MiB. Он задаёт длительность вывода. Если указан, `voice_script` игнорируется.

input.enable_safety_filter

boolean

по умолчанию:"true"

Применяет фильтр безопасности провайдера к этому запросу. Включён, если не задано значение false. Некоторые категории провайдер проверяет всегда.

input.image

string

обязательно

URI портрета, используется как первый кадр. jpg, png или webp, не более 20 MiB. Задаёт соотношение сторон.

input.prompt

string

по умолчанию:"\"The person is talking.\""

Что показано в видео.

input.prompt_upsampling

boolean

по умолчанию:"true"

Добавляет движение сцены с портрета в `prompt`.

input.resolution

string

по умолчанию:"\"768p\""

Разрешение вывода: 480p, 768p, 1080p, 2k или 4k. 1080p, 2k и 4k выполняют upscale видео 768p.

input.seed

integer

Сид для воспроизводимой генерации.

input.voice

string

Голос синтеза речи для `voice_script`, например `Zephyr (Female)`.

input.voice_language

string

Язык синтеза речи для `voice_script`, например `English (US)`.

input.voice_prompt

string

Инструкции по подаче для `voice_script` (тон, темп, акцент). Не произносятся вслух.

input.voice_script

string

Слова, которые нужно произнести с помощью синтеза речи, если `audio` не задан.

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/pruna/p-video-2-pro-avatar/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

error

string

Сообщение об ошибке. Присутствует, когда статус имеет значение «Ошибка».

generation_url

string

URL готового видео. Присутствует, когда статус имеет значение `succeeded`.

message

string

Понятное человеку сообщение о ходе выполнения.

moderation

object

Вердикт системы проверки безопасности Pruna. Присутствует при статусе «Ошибка», когда модерация содержимого заблокировала предсказание.

moderation.blocked

boolean

Указывает, заблокировала ли проверка безопасности предсказание.

moderation.can_disable

boolean

Указывает, вызвана ли блокировка фильтром безопасности, который можно было отключить в запросе.

moderation.categories

string[]

Категории политики в отношении содержимого, которые вызвали блокировку, например sexual.

moderation.message

string

Удобочитаемое описание блока.

moderation.phase

string

Что проверялось: вход (отправленный запрос) или выход (сгенерированное видео).

moderation.reason

string

Причина блокировки, понятная человеку.

status

string

Статус прогноза: Запуск, Обработка, Успешно, Ошибка или Отменено.

## Примеры

### Входы
    
    
    {
      "input": {
        "audio": "https://example.com/speech.mp3",
        "image": "https://example.com/portrait.png",
        "resolution": "768p"
      }
    }
    

### Выходы
    
    
    {
      "generation_url": "https://example.invalid/pruna/p-video-2/output.mp4",
      "status": "succeeded"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/pruna/p-video-2-pro-avatar/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/pruna/p-video-2-pro-avatar/code)

[V7](https://docs.comfy.org/ru/development/comfy-router/models/pixverse/v7/code)[P Video 2 Pro Lipsync](https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-2-pro-lipsync/code)
