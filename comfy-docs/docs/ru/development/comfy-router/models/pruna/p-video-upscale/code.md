---
url: https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-upscale/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c P Video Upscale \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:52.853737+00:00
---

# Использовать P Video Upscale с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-upscale/code/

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

# Использовать P Video Upscale с Comfy Router

Копировать страницуКопировать страницу

Вызов pruna/p-video-upscale через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `pruna/p-video-upscale`, предоставляемой Comfy Router от Pruna. **Вход:** Видео · **Выход:** Видео + Аудио

Эта модель работает только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/pruna/p-video-upscale/requests` и опрашивайте результат, как показано во фрагментах ниже. Синхронный маршрут (`POST /v2/models/pruna/p-video-upscale`) возвращает `403` / `not_enabled`. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `pruna/p-video-upscale` **Эндпоинт:** `POST https://api.comfy.org/v2/models/pruna/p-video-upscale/requests` Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого.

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
                "pruna/p-video-upscale",
                {
                    "input": {
                        "target": "1080p",
                        "video": "https://example.com/source.mp4",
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
    const handle = await comfy.models.submit("pruna/p-video-upscale", {
      input: {
        target: "1080p",
        video: "https://example.com/source.mp4",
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
    curl https://api.comfy.org/v2/models/pruna/p-video-upscale/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"target\":\"1080p\",\"video\":\"https://example.com/source.mp4\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pruna/p-video-upscale/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/pruna/p-video-upscale/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Параметры P-Video-Upscale. Задача оплачивается за каждую секунду возвращённого видео: длительность измеряется по возвращённому файлу и округляется вверх до целой секунды. Тариф определяется размером возвращённого видео, который соответствует `target`, а для источника, уже большего, чем `target`, используется более высокий уровень, с которым оно возвращается (размер выше 4k тарифицируется как 4k), а также тем, превышает ли частота кадров выходного видео 30 fps. Если `fps` не указан, выход сохраняет частоту кадров `video`, поэтому именно она определяет уровень. Задача `turbo` тарифицируется по тарифу turbo для этого размера при любой частоте кадров.

input.enable_safety_filter

boolean

по умолчанию:"true"

Применяет фильтр безопасности провайдера к этому запросу. Включён, если не задано значение false. Некоторые категории провайдер проверяет всегда.

input.fps

integer

Частота кадров на выходе (16-60). Значение выше частоты кадров источника интерполируется. Если параметр не указан, выход сохраняет частоту кадров источника.Диапазон: `16`–`60`

input.target

string

по умолчанию:"\"1080p\""

Пресет разрешения на выходе: 720p, 1080p, 2k или 4k. Пресет задаёт площадь в пикселях; видео, не являющееся 16:9, сохраняет своё соотношение сторон. Видео, которое уже больше целевого, не уменьшается, а тарифицируется по более высокому уровню, соответствующему полученному размеру (всё, что выше 4k, тарифицируется как 4k).Возможные значения: `720p`, `1080p`, `2k`, `4k`

input.turbo

boolean

по умолчанию:"false"

Более быстрое выполнение задачи с немного более низким качеством, оплачиваемое по тарифу turbo (примерно треть стандартного тарифа) при любой частоте кадров.

input.video

string

обязательно

Входной URI видео, не более 512 MiB. Если `fps` не указан, это должен быть публично доступный URL http(s), поскольку частота кадров считывается до отправки задачи.

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/pruna/p-video-upscale/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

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
        "target": "1080p",
        "video": "https://example.com/source.mp4"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/pruna/p-video-upscale/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/pruna/p-video-upscale/code)

[P Video 2](https://docs.comfy.org/ru/development/comfy-router/models/pruna/p-video-2/code)[Arrow 2.5 Edit SVG](https://docs.comfy.org/ru/development/comfy-router/models/quiver/arrow-2-5-edit-svg/code)
