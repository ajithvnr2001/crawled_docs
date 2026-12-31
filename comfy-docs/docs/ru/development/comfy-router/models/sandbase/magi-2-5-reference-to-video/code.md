---
url: https://docs.comfy.org/ru/development/comfy-router/models/sandbase/magi-2-5-reference-to-video/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Magi 2.5 Reference To Video \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-31T15:08:48.700791+00:00
---

# Использовать Magi 2.5 Reference To Video с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/sandbase/magi-2-5-reference-to-video/code/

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



Sandbase

# Использовать Magi 2.5 Reference To Video с Comfy Router

Копировать страницуКопировать страницу

Вызов sandbase/magi-2.5-reference-to-video через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `sandbase/magi-2.5-reference-to-video`, предоставляемой Comfy Router от Sandbase. **Вход:** Изображение, Видео, Аудио, Текст · **Выход:** Видео + Аудио

Эта модель работает только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests` и опрашивайте результат, как показано во фрагментах ниже. Синхронный маршрут (`POST /v2/models/sandbase/magi-2.5-reference-to-video`) возвращает `403` / `not_enabled`. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `sandbase/magi-2.5-reference-to-video` **Эндпоинт:** `POST https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests` Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого.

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
                "sandbase/magi-2.5-reference-to-video",
                {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "generate_audio": True,
                    "images": ["https://cdn.example.com/jazz-bar.jpg", "https://cdn.example.com/player.webp"],
                    "prompt": "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
                    "resolution": "1080p",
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
    const handle = await comfy.models.submit("sandbase/magi-2.5-reference-to-video", {
      aspect_ratio: "16:9",
      duration: 5,
      generate_audio: true,
      images: ["https://cdn.example.com/jazz-bar.jpg", "https://cdn.example.com/player.webp"],
      prompt: "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
      resolution: "1080p",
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
    curl https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"generate_audio\": true, \"images\": [\"https://cdn.example.com/jazz-bar.jpg\",\"https://cdn.example.com/player.webp\"], \"prompt\": \"The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.\", \"resolution\": \"1080p\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"16:9\""

Соотношение сторон выходного изображения.Возможные значения: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`

audios

string[]

До 10 общедоступных HTTPS-URL референсных аудиоклипов в формате WAV или MP3 длительностью от 2 до 30 секунд каждый и всего 30 секунд.

duration

integer

по умолчанию:"5"

Длительность видео в секундах, от 4 до 30. Средства списываются за каждую секунду.Диапазон: `4`–`30`

generate_audio

boolean

по умолчанию:"true"

Генерировать аудио вместе с видео. Цена одинакова с аудио и без него.

images

string[]

До 50 общедоступных HTTPS-URL референсных изображений, каждое размером менее 30 МБ.

prompt

string

обязательно

Опишите, как использовать референсы, а также сцену, движение и звук. До 20,000 символов.

resolution

string

по умолчанию:"\"1080p\""

Разрешение вывода. Доступно только 1080p.Возможные значения: `1080p`

seed

integer

Необязательный seed для воспроизводимости. Опустите его, чтобы получить случайный seed.Диапазон: `0`–`4294967295`Формат: `int64`

videos

string[]

До 10 общедоступных HTTPS-URL референсных видео в формате MP4 или MOV длительностью от 2 до 30 секунд и размером до 200 МБ каждое, всего 30 секунд. Фрагментированный файл, а также файл, в заголовке которого длительность не указана или слишком велика, отклоняется. Общая длительность референсных видео оплачивается посекундно, по более низкой цене, чем выходное видео. Если звук длиннее изображения, он тоже учитывается.

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/sandbase/magi-2.5-reference-to-video/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

error

object

Устанавливается при ошибке или превышении времени ожидания запуска.

error.message

string

error.type

string

id

string

обязательно

Непрозрачный ID запуска. Используйте его точно в том виде, в котором он был возвращён.

model

string

Идентификатор модели Sandbase, например `sandai/magi-2/text-to-video`.

outputs

object[]

Сгенерированные выходы. Не отображаются, пока запуск не находится в состоянии Терминал, а также для запуска в состоянии Завершено, чьи выходы Sandbase ещё не передал.

outputs[].content_type

string

MIME-тип выходных данных.

outputs[].url

string

URL-адрес выходных данных.

status

string

обязательно

Статус: в ожидании, выполняется, завершено, ошибка или тайм-аут.

usage

object

Детали использования конкретных моделей, когда Sandbase сообщает о них.

## Примеры

### Входы
    
    
    {
      "aspect_ratio": "16:9",
      "duration": 5,
      "generate_audio": true,
      "images": [
        "https://cdn.example.com/jazz-bar.jpg",
        "https://cdn.example.com/player.webp"
      ],
      "prompt": "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
      "resolution": "1080p"
    }
    

### Выходы
    
    
    {
      "id": "7b14644a-2110-4c80-951a-b216233e04fb",
      "model": "sandai/magi-2.5/text-to-video",
      "outputs": [
        {
          "content_type": "video/mp4",
          "url": "https://example.invalid/sandbase/magi-2.5/output.mp4"
        }
      ],
      "status": "completed"
    }
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Последнее изменение 31 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/sandbase/magi-2-5-reference-to-video/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/sandbase/magi-2-5-reference-to-video/code)

[Magi 2.5 Image To Video](https://docs.comfy.org/ru/development/comfy-router/models/sandbase/magi-2-5-image-to-video/code)[Magi 2.5 Text To Video](https://docs.comfy.org/ru/development/comfy-router/models/sandbase/magi-2-5-text-to-video/code)
