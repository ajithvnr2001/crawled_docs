---
url: https://docs.comfy.org/ru/development/comfy-router/models/viggle/remake/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Remake \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:36.849182+00:00
---

# Использовать Remake с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/viggle/remake/code/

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



Viggle

# Использовать Remake с Comfy Router

Копировать страницуКопировать страницу

Вызов viggle/remake через Comfy Router: эндпоинт, структура запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Ссылка на API для `viggle/remake`, которую обслуживает Comfy Router от Viggle. **Вход:** изображение, видео, текст · **Выход:** видео

Эта модель доступна только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/viggle/remake/requests` и опрашивайте результат, как показано в примерах ниже. Синхронный маршрут (`POST /v2/models/viggle/remake`) возвращает `403` / `not_enabled`. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и сбор результатов.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов по чистому HTTP. **ID модели:** `viggle/remake` **Эндпоинт:** `POST https://api.comfy.org/v2/models/viggle/remake/requests` Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого.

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
                "viggle/remake",
                {
                    "character_image_urls": ["https://example.invalid/viggle/character.png"],
                    "driving_video_url": "https://example.invalid/viggle/dance.mp4",
                    "enhance_mode": "planner",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("viggle/remake", {
      character_image_urls: ["https://example.invalid/viggle/character.png"],
      driving_video_url: "https://example.invalid/viggle/dance.mp4",
      enhance_mode: "planner",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/viggle/remake/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"character_image_urls\": [\"https://example.invalid/viggle/character.png\"], \"driving_video_url\": \"https://example.invalid/viggle/dance.mp4\", \"enhance_mode\": \"planner\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/viggle/remake/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/viggle/remake/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

character_image_url

string

Публичный https-URL одного изображения персонажа. Отправьте это поле или `character_image_urls`, но не оба.

character_image_urls

string[]

Публичные https-URL до 10 изображений персонажей по порядку (Character1, Character2 и так далее). Отправьте это поле или `character_image_url`, но не оба.

driving_video_url

string

обязательно

Публичный https-URL управляющего видео размером до 100 MiB: от 5 до 16 секунд для `normal` и `planner`, от 5 до 60 секунд для `agent`.

enhance_mode

string

по умолчанию:"\"planner\""

Уровень подготовки. Он задаёт цену за каждую начатую секунду управляющего видео: `normal` стоит 1 кредит Viggle, `planner` стоит 5, `agent` стоит 10.Возможные значения: `normal`, `planner`, `agent`

prompt

string

Упорядоченные целевые теги `<Character1>`, `<Character2>` для `normal` и `planner` или произвольная инструкция по редактированию для `agent`.

watermark

boolean

Накладывает водяной знак Viggle на видео. На цену это не влияет.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/viggle/remake/openapi.json`. Это тот же документ, по которому Router проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

alpha_url

string

Видео альфа-маски (alpha matte) прозрачного рендера, когда оно будет готово.

completed_at

string

created_at

string

credits_used

number

Кредиты Viggle, которые списываются за задачу; устанавливается, когда задача готова.Формат: `double`

duration_seconds

number

Длительность в секундах, на которой основано списание; устанавливается, когда задача готова.Формат: `double`

error

object

Объект ошибки Viggle; устанавливается, когда задача не выполнена.

error.code

string

error.message

string

error.request_id

string

error.retryable

boolean

estimated_wait_seconds

integer

Примерное количество секунд, оставшихся у Remake в очереди или в работе. Null после завершения.

id

string

Идентификатор рендера (префикс `render_`) или идентификатор Remake (префикс `anim_`). Опрашивайте его на маршруте videos.

progress

integer

Прогресс от 0 до 100, если он известен.

queue_position

integer

Количество задач перед Remake в очереди. Null, когда он начинает выполняться.

stage

string

Общий этап прогресса, пока рендер выполняется.

status

string

Статус: queued, processing, ready, failed или cancelled.

video_url

string

Готовое видео, когда оно будет завершено. URL действует один час.

## Примеры

### Входы
    
    
    {
      "character_image_urls": [
        "https://example.invalid/viggle/character.png"
      ],
      "driving_video_url": "https://example.invalid/viggle/dance.mp4",
      "enhance_mode": "planner"
    }
    

### Выходы
    
    
    {
      "alpha_url": null,
      "credits_used": 5.04,
      "duration_seconds": 5.04,
      "error": null,
      "id": "render_job_38d67fcfb717e8d4",
      "progress": 100,
      "status": "ready",
      "video_url": "https://example.invalid/viggle/output.mp4"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/viggle/remake/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/viggle/remake/code)

[Motion Capture](https://docs.comfy.org/ru/development/comfy-router/models/viggle/motion-capture/code)[Text To Motion](https://docs.comfy.org/ru/development/comfy-router/models/viggle/text-to-motion/code)
