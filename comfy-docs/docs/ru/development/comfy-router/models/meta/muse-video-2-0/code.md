---
url: https://docs.comfy.org/ru/development/comfy-router/models/meta/muse-video-2-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Muse Video 2.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:52.455633+00:00
---

# Использовать Muse Video 2.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meta/muse-video-2-0/code/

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



Meta

# Использовать Muse Video 2.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов meta/muse-video-2.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `meta/muse-video-2.0`, предоставляемой Comfy Router от Meta. **Вход:** Текст, Изображение, Видео, Аудио · **Выход:** Видео + Аудио

Эта модель работает только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/meta/muse-video-2.0/requests` и опрашивайте результат, как показано во фрагментах ниже. Синхронный маршрут (`POST /v2/models/meta/muse-video-2.0`) возвращает `403` / `not_enabled`. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `meta/muse-video-2.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meta/muse-video-2.0/requests` Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого.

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
                "meta/muse-video-2.0",
                {
                    "duration": 4,
                    "prompt": "A paper boat drifts down a rain-filled street, close-up, soft light",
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
    const handle = await comfy.models.submit("meta/muse-video-2.0", {
      duration: 4,
      prompt: "A paper boat drifts down a rain-filled street, close-up, soft light",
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
    curl https://api.comfy.org/v2/models/meta/muse-video-2.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 4, \"prompt\": \"A paper boat drifts down a rain-filled street, close-up, soft light\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meta/muse-video-2.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meta/muse-video-2.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

duration

integer

Длительность результата в целых секундах, от 4 до 30. По умолчанию 10

model

string

ID модели: muse-video-2.0. В маршруте Comfy Router он берется из пути и может быть опущен

previous_video

object

Одно входное видео. Задайте ровно одно из полей video_url или video_id

previous_video.video_id

string

id видео, созданного вами ранее

previous_video.video_url

string

URL входного видео в формате MP4 или MOV

prompt

string

обязательно

Текстовое описание видео. Ссылайтесь на референсы как @Image1, @Video1 и @Audio1

ratio

string

Соотношение сторон: 16:9, 9:16, 4:3, 3:4, 1:1 или 21:9. По умолчанию 16:9

reference_audios

object[]

Референсные аудиоклипы, до 5. Каждый элемент содержит audio_url

reference_audios[].audio_url

string

URL или base64 data URL входного аудиоклипа

reference_images

object[]

Референсные изображения, до 20. Каждый элемент содержит image_url

reference_images[].image_url

string

URL или base64 data URL входного изображения

reference_videos

object[]

Референсные видео для редактирования или следования, до 5. Каждый элемент содержит video_url или video_id ранее созданного видео. Оплата за каждую секунду входного видео

reference_videos[].video_id

string

id видео, созданного вами ранее

reference_videos[].video_url

string

URL входного видео в формате MP4 или MOV

resolution

string

Выходное разрешение. Только 720p

safety_identifier

string

Стабильный идентификатор конечного пользователя, помогающий выявлять злоупотребления и противодействовать им

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/meta/muse-video-2.0/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

completed_at

integer

Unix-метка времени (в секундах) завершения задания

created_at

integer

Unix-метка времени (в секундах) создания задания

error

object

Присутствует, когда статус имеет значение «Ошибка».

error.code

string

Код ошибки, например content_policy_violation или service_overloaded

error.message

string

Сообщение об ошибке

error.retryable

boolean

Может ли повторная отправка запроса завершиться успешно

id

string

id видео

model

string

Модель, создавшая видео

object

string

Всегда video

progress

integer

0 до завершения задания, затем 100

prompt

string

Промпт, использованный для видео

seconds

string

Длительность результата в секундах

size

string

Размер результата в виде width x height

status

string

queued, in_progress, completed или failed

url

string

Подписанный URL готового MP4, который Comfy добавляет, когда status равен completed. Срок действия истекает через 12 часов

usage

object

Тарифицируемые объемы готового видео

usage.input_images

integer

Количество входных изображений

usage.input_video_seconds

number

Секунды входного видео из reference_videos и previous_videoФормат: `double`

usage.output_video_seconds

number

Секунды сгенерированного видеоФормат: `double`

## Примеры

### Входы
    
    
    {
      "duration": 4,
      "prompt": "A paper boat drifts down a rain-filled street, close-up, soft light"
    }
    

### Выходы
    
    
    {
      "completed_at": 1797465655,
      "created_at": 1797465600,
      "id": "video_abc123",
      "model": "muse-video-2.0",
      "object": "video",
      "progress": 100,
      "seconds": "4",
      "size": "1280x720",
      "status": "completed",
      "url": "https://storage.googleapis.com/partner-nodes-assets/meta/user-video_abc123.mp4",
      "usage": {
        "input_images": 0,
        "input_video_seconds": 0,
        "output_video_seconds": 4
      }
    }
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meta/muse-video-2-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meta/muse-video-2-0/code)

[Muse Image 2.0](https://docs.comfy.org/ru/development/comfy-router/models/meta/muse-image-2-0/code)[MiniMax H3 Image Highspeed](https://docs.comfy.org/ru/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)
