---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/videos-lip-sync/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Videos Lip Sync \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:44.798266+00:00
---

# Использовать Videos Lip Sync с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/videos-lip-sync/code/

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



Kling

# Использовать Videos Lip Sync с Comfy Router

Копировать страницуКопировать страницу

Вызов kling/videos-lip-sync через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/videos-lip-sync`, предоставляемого Comfy Router от Kling. **Вход:** Видео, Аудио · **Выход:** Видео

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов по чистому HTTP. **ID модели:** `kling/videos-lip-sync` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/videos-lip-sync`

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
            "kling/videos-lip-sync",
            {
                "input": {
                    "mode": "text2video",
                    "text": "Welcome to Comfy Cloud.",
                    "video_id": "kling-video-6f5e4d3c2b1a",
                    "voice_id": "genshin_vindi2",
                    "voice_language": "en",
                    "voice_speed": 1,
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("kling/videos-lip-sync", {
      input: {
        mode: "text2video",
        text: "Welcome to Comfy Cloud.",
        video_id: "kling-video-6f5e4d3c2b1a",
        voice_id: "genshin_vindi2",
        voice_language: "en",
        voice_speed: 1,
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/videos-lip-sync \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"mode\":\"text2video\",\"text\":\"Welcome to Comfy Cloud.\",\"video_id\":\"kling-video-6f5e4d3c2b1a\",\"voice_id\":\"genshin_vindi2\",\"voice_language\":\"en\",\"voice_speed\":1}}"
    

То же тело, отправленное на `POST https://api.comfy.org/v2/models/kling/videos-lip-sync/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "kling/videos-lip-sync",
                {
                    "input": {
                        "mode": "text2video",
                        "text": "Welcome to Comfy Cloud.",
                        "video_id": "kling-video-6f5e4d3c2b1a",
                        "voice_id": "genshin_vindi2",
                        "voice_language": "en",
                        "voice_speed": 1,
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("kling/videos-lip-sync", {
      input: {
        mode: "text2video",
        text: "Welcome to Comfy Cloud.",
        video_id: "kling-video-6f5e4d3c2b1a",
        voice_id: "genshin_vindi2",
        voice_language: "en",
        voice_speed: 1,
      },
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
    curl https://api.comfy.org/v2/models/kling/videos-lip-sync/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"mode\":\"text2video\",\"text\":\"Welcome to Comfy Cloud.\",\"video_id\":\"kling-video-6f5e4d3c2b1a\",\"voice_id\":\"genshin_vindi2\",\"voice_language\":\"en\",\"voice_speed\":1}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/videos-lip-sync/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/videos-lip-sync/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

callback_url

string (uri)

Адрес для callback-уведомлений. Сервер уведомит об изменении статуса задачи. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает статус за вас.Формат: `uri`

input

object

обязательно

input.audio_file

string

Локальный путь к аудиофайлу. Поддерживаемые форматы: .mp3/.wav/.m4a/.aac, максимальный размер файла 5 МБ. Код в Base64.

input.audio_type

string

Метод передачи аудиофайлов для lip-sync. Обязательно, если mode имеет значение audio2video.Возможные значения: `file`, `url`

input.audio_url

string

URL для скачивания аудиофайла. Поддерживаемые форматы: .mp3/.wav/.m4a/.aac, максимальный размер файла 5 МБ.

input.mode

string

обязательно

Режим генерации видео. text2video: режим генерации видео из текста; audio2video: режим генерации видео из аудиоВозможные значения: `text2video`, `audio2video`

input.text

string

Текстовое содержимое для генерации видео с lip-sync. Обязательно, если mode имеет значение text2video. Максимальная длина: 120 символов.

input.video_id

string

ID видео, сгенерированного Kling AI. Поддерживаются только видео длительностью 5 и 10 секунд, сгенерированные за последние 30 дней.

input.video_url

string

Ссылка на загруженное видео. Поддерживаются видеофайлы .mp4/.mov, размер файла не превышает 100 МБ, длительность видео от 2 до 10 с.

input.voice_id

string

ID голоса. Обязательно, если mode имеет значение text2video. Система предлагает на выбор множество вариантов голоса.

input.voice_language

string

по умолчанию:"\"en\""

Язык голоса соответствует Voice ID.Возможные значения: `zh`, `en`

input.voice_speed

number

по умолчанию:"1"

Скорость речи. Допустимый диапазон: 0.8~2.0, с точностью до одного знака после запятой.Диапазон: от `0.8` до `2`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/kling/videos-lip-sync/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

code

integer

Код ошибки

data

object

data.created_at

integer

Время создания задачи

data.task_id

string

ID задачи

data.task_info

object

data.task_info.external_task_id

string

data.task_result

object

data.task_result.videos

object[]

data.task_result.videos[].duration

string

Общая длительность видео в секундах

data.task_result.videos[].id

string

ID сгенерированного видео

data.task_result.videos[].url

string (uri)

URL сгенерированного видеоФормат: `uri`

data.task_result.videos[].watermark_url

string (uri)

URL сгенерированного видео с водяным знаком, формат с защитой от хотлинкаФормат: `uri`

data.task_status

string

Статус задачиВозможные значения: `submitted`, `processing`, `succeed`, `failed`

data.updated_at

integer

Время обновления задачи

message

string

Сообщение об ошибке

request_id

string

ID запроса

## Примеры

### Вход
    
    
    {
      "input": {
        "mode": "text2video",
        "text": "Welcome to Comfy Cloud.",
        "video_id": "kling-video-6f5e4d3c2b1a",
        "voice_id": "genshin_vindi2",
        "voice_language": "en",
        "voice_speed": 1
      }
    }
    

### Выход
    
    
    {
      "code": 0,
      "data": {
        "created_at": 1798761600000,
        "task_id": "kling-lip-sync-task-4f3e2d1c0b9a",
        "task_result": {
          "videos": [
            {
              "duration": "8",
              "id": "kling-video-9a8b7c6d5e4f",
              "url": "https://example.invalid/kling/videos-lip-sync/generated.mp4"
            }
          ]
        },
        "task_status": "succeed",
        "updated_at": 1798761780000
      },
      "message": "SUCCEED",
      "request_id": "5e0a9b17-6d3c-42f8-91b4-7a2c8d6e0f35"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/videos-lip-sync/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/videos-lip-sync/code)

[Videos Avatar Image 2video](https://docs.comfy.org/ru/development/comfy-router/models/kling/videos-avatar-image2video/code)[Krea 2 Large](https://docs.comfy.org/ru/development/comfy-router/models/krea/krea-2-large/code)
