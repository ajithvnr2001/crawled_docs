---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/videos-avatar-image2video/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Videos Avatar Image 2video \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:44.503161+00:00
---

# Использовать Videos Avatar Image 2video с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/videos-avatar-image2video/code/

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



Kling

# Использовать Videos Avatar Image 2video с Comfy Router

Копировать страницуКопировать страницу

Вызов kling/videos-avatar-image2video через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/videos-avatar-image2video`, предоставляемого Comfy Router от Kling. **Вход:** изображение, аудио · **Выход:** видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов по обычному HTTP. **ID модели:** `kling/videos-avatar-image2video` **Конечная точка:** `POST https://api.comfy.org/v2/models/kling/videos-avatar-image2video`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "kling/videos-avatar-image2video",
            {
                "image": "https://example.invalid/kling/avatar.png",
                "mode": "std",
                "prompt": "The presenter smiles and gestures towards the camera.",
                "sound_file": "https://example.invalid/kling/voice.mp3",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("kling/videos-avatar-image2video", {
      image: "https://example.invalid/kling/avatar.png",
      mode: "std",
      prompt: "The presenter smiles and gestures towards the camera.",
      sound_file: "https://example.invalid/kling/voice.mp3",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/videos-avatar-image2video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://example.invalid/kling/avatar.png\", \"mode\": \"std\", \"prompt\": \"The presenter smiles and gestures towards the camera.\", \"sound_file\": \"https://example.invalid/kling/voice.mp3\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/videos-avatar-image2video/requests`. Router отвечает `201` с `request_id` сразу после того, как запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "kling/videos-avatar-image2video",
                {
                    "image": "https://example.invalid/kling/avatar.png",
                    "mode": "std",
                    "prompt": "The presenter smiles and gestures towards the camera.",
                    "sound_file": "https://example.invalid/kling/voice.mp3",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте состояние, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("kling/videos-avatar-image2video", {
      image: "https://example.invalid/kling/avatar.png",
      mode: "std",
      prompt: "The presenter smiles and gestures towards the camera.",
      sound_file: "https://example.invalid/kling/voice.mp3",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте состояние, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/kling/videos-avatar-image2video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://example.invalid/kling/avatar.png\", \"mode\": \"std\", \"prompt\": \"The presenter smiles and gestures towards the camera.\", \"sound_file\": \"https://example.invalid/kling/voice.mp3\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/videos-avatar-image2video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/videos-avatar-image2video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

audio_id

string

ID аудио, сгенерированный через TTS API. Поддерживается только аудио длительностью 2-300 секунд, созданное за последние 30 дней. Необходимо указать либо audio_id, либо sound_file (взаимоисключающие).

callback_url

string (uri)

Адрес для уведомления о результате этой задачи. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает состояние за вас.Формат: `uri`

external_task_id

string

Пользовательский ID задачи. Должен быть уникальным в пределах одной учётной записи пользователя. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает состояние за вас.

image

string

обязательно

Референсное изображение аватара. Поддерживается кодирование Base64 или URL изображения. Поддерживаемые форматы: .jpg/.jpeg/.png. Макс. 10 МБ, мин. 300 px по ширине и высоте, соотношение сторон от 1:2.5 до 2.5:1.

mode

string

по умолчанию:"\"std\""

Режим генерации видео. std: стандартный режим (экономичный), pro: профессиональный режим (большая длительность, более высокое качество).Возможные значения: `std`, `pro`

prompt

string

Позитивный текстовый промпт. Может задавать действия аватара, эмоции и движения камеры.

sound_file

string

Звуковой файл. Поддерживается аудио в кодировке Base64 или доступный URL аудио. Принимаемые форматы: .mp3/.wav/.m4a/.aac (макс. 5 МБ), 2-300 секунд. Необходимо указать либо audio_id, либо sound_file (взаимоисключающие).

watermark_info

object

watermark_info.enabled

boolean

Создавать ли одновременно результаты с водяным знаком.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/kling/videos-avatar-image2video/openapi.json`, того же документа, по которому он проверяет вызов перед передачей запроса провайдеру.

### Выходы

code

integer

Код ошибки

data

object

data.created_at

integer

Время создания задачи, Unix-временная метка в миллисекундах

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

URL сгенерированного видео с водяным знаком, формат с защитой от хотлинкингаФормат: `uri`

data.task_status

string

Статус задачиВозможные значения: `submitted`, `processing`, `succeed`, `failed`

data.task_status_msg

string

Информация о статусе задачи; при сбое задачи отображает причину

data.updated_at

integer

Время обновления задачи, Unix-временная метка в миллисекундах

data.watermark_info

object

data.watermark_info.enabled

boolean

message

string

Сообщение об ошибке

request_id

string

ID запроса

## Примеры

### Входы
    
    
    {
      "image": "https://example.invalid/kling/avatar.png",
      "mode": "std",
      "prompt": "The presenter smiles and gestures towards the camera.",
      "sound_file": "https://example.invalid/kling/voice.mp3"
    }
    

### Выходы
    
    
    {
      "code": 0,
      "data": {
        "created_at": 1798761600000,
        "task_id": "kling-avatar-task-8b7a6c5d4e3f",
        "task_result": {
          "videos": [
            {
              "duration": "10",
              "id": "kling-video-1c2d3e4f5a6b",
              "url": "https://example.invalid/kling/videos-avatar-image2video/generated.mp4"
            }
          ]
        },
        "task_status": "succeed",
        "task_status_msg": "",
        "updated_at": 1798761900000
      },
      "message": "SUCCEED",
      "request_id": "b41d7c58-9e26-4f03-a7d1-5c8e0b3f2a69"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/videos-avatar-image2video/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/videos-avatar-image2video/code)

[Kling Video O1](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-video-o1/code)[Videos Lip Sync](https://docs.comfy.org/ru/development/comfy-router/models/kling/videos-lip-sync/code)
