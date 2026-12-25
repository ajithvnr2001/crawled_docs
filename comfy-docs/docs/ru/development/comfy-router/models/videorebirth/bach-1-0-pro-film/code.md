---
url: https://docs.comfy.org/ru/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Bach 1.0 Pro Film \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:51.909333+00:00
---

# Использовать Bach 1.0 Pro Film с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code/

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



Videorebirth

# Использовать Bach 1.0 Pro Film с Comfy Router

Копировать страницуКопировать страницу

Вызов videorebirth/bach-1.0-pro-film через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `videorebirth/bach-1.0-pro-film`, предоставляемой Comfy Router от Videorebirth. **Вход:** Текст, Изображение, Видео, Аудио · **Выход:** Видео + Аудио

Эта модель работает только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests` и опрашивайте результат, как показано во фрагментах ниже. Синхронный маршрут (`POST /v2/models/videorebirth/bach-1.0-pro-film`) возвращает `403` / `not_enabled`. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `videorebirth/bach-1.0-pro-film` **Эндпоинт:** `POST https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests` Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого.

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
                "videorebirth/bach-1.0-pro-film",
                {
                    "input": {
                        "aspect_ratio": "16:9",
                        "duration": 5,
                        "prompt": "A cinematic daytime street scene, slow dolly forward, light rain",
                        "resolution": "1080p",
                        "task": "t2v",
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
    const handle = await comfy.models.submit("videorebirth/bach-1.0-pro-film", {
      input: {
        aspect_ratio: "16:9",
        duration: 5,
        prompt: "A cinematic daytime street scene, slow dolly forward, light rain",
        resolution: "1080p",
        task: "t2v",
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
    curl https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"aspect_ratio\":\"16:9\",\"duration\":5,\"prompt\":\"A cinematic daytime street scene, slow dolly forward, light rain\",\"resolution\":\"1080p\",\"task\":\"t2v\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Видео, которое нужно сгенерировать

input.aspect_ratio

string

Соотношение сторон: 4:3, 3:4, 16:9, 9:16, 21:9, 1:1 или auto. По умолчанию 16:9. Для i2v всегда используется auto

input.duration

number

Длительность результата в секундах: от 5 до 16 для t2v и i2v, от 4 до 30 для r2v. По умолчанию 5. Оплачиваемые секунды округляются вверх до целой секунды. В режиме edit не используетсяФормат: `double`

input.end_image_url

string

URL изображения последнего кадра для i2v

input.generate_audio

boolean

Есть ли в видео аудиодорожка. По умолчанию true

input.image_url

string

URL изображения первого кадра для i2v. Отправьте это поле, end_image_url или оба

input.prompt

string

обязательно

Текстовое описание видео, до 6500 символов. Указывайте референсы как @Image1, @Video1 и @Audio1

input.reference_inputs

object[]

Референсные медиа для r2v. Как минимум одно изображение или видео. До 3 видео и 3 аудиоклипов

input.reference_inputs[].start_time

number

Начальное смещение в этом ресурсе, в секундахФормат: `double`

input.reference_inputs[].type

string

обязательно

Тип медиа: image, video или audio. Оплачивается каждая секунда референсного видео. Изображения и аудио бесплатны

input.reference_inputs[].url

string

обязательно

Публичный HTTP- или HTTPS-URL ресурса

input.resolution

string

Разрешение результата: 480p, 1080p или 4k. По умолчанию 1080p. Определяет цену за секунду

input.seed

integer

Случайный сид, от 1 до 100000

input.task

string

Режим генерации: t2v, i2v или r2v. По умолчанию t2v. t2v игнорирует image_url, end_image_url и reference_inputs

input.task_mode

string

Подрежим референсов: auto или edit. По умолчанию auto. Для edit нужны task r2v и ровно одно видео в reference_inputs, а длительность результата соответствует этому видео

model_name

string

Название модели: Bach-1.0-Pro, Bach-1.0-Pro-Ads или Bach-1.0-Pro-Film. Регистр не учитывается. На маршруте Comfy Router значение берётся из пути, и его можно не указывать

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/videorebirth/bach-1.0-pro-film/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

code

integer

Код результата, 200 при успехе

data

object

Задача

data.completed_at

number

Время завершения, временная метка Unix в секундах, присутствует у завершённой задачиФормат: `double`

data.created_at

number

Время создания, временная метка Unix в секундахФормат: `double`

data.estimated_seconds

number

Расчётное время генерации в секундах, присутствует, пока задача обрабатываетсяФормат: `double`

data.message

string

Причина сбоя, присутствует, когда status равен TASK_FAILED

data.started_at

number

Время начала, временная метка Unix в секундахФормат: `double`

data.status

string

TASK_PENDING, TASK_PROCESSING, TASK_SUCCEEDED или TASK_FAILED

data.task_id

string

ID задачи

data.usage

object

Данные об использовании для завершённой задачи

data.usage.video_output

number

Оплачиваемые секунды результата, округлённые вверх. В режиме edit это длительность референсного видео. 0 для неудавшейся задачиФормат: `double`

data.video_url

string

URL готового видео, присутствует, когда status равен TASK_SUCCEEDED

message

string

Описание результата

timestamp

number

Время ответа, временная метка Unix в секундахФормат: `double`

## Примеры

### Входы
    
    
    {
      "input": {
        "aspect_ratio": "16:9",
        "duration": 5,
        "prompt": "A cinematic daytime street scene, slow dolly forward, light rain",
        "resolution": "1080p",
        "task": "t2v"
      }
    }
    

### Выходы
    
    
    {
      "code": 200,
      "data": {
        "completed_at": 1778313700,
        "created_at": 1778313600,
        "started_at": 1778313610,
        "status": "TASK_SUCCEEDED",
        "task_id": "550e8400-e29b-41d4-a716-446655440000",
        "usage": {
          "video_output": 5
        },
        "video_url": "https://example.com/result.mp4"
      },
      "message": "Success",
      "timestamp": 1778313700
    }
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Последнее изменение 24 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code)

[Bach 1.0 Pro Ads](https://docs.comfy.org/ru/development/comfy-router/models/videorebirth/bach-1-0-pro-ads/code)[Bach 1.0 Pro](https://docs.comfy.org/ru/development/comfy-router/models/videorebirth/bach-1-0-pro/code)
