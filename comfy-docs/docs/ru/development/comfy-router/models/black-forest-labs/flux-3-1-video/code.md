---
url: https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-3-1-video/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c FLUX 3.1 Video \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:06.461541+00:00
---

# Использовать FLUX 3.1 Video с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-3-1-video/code/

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



Black Forest Labs

# Использовать FLUX 3.1 Video с Comfy Router

Копировать страницуКопировать страницу

Вызов bfl/flux-3.1-video через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `bfl/flux-3.1-video`, предоставляемой Comfy Router от Black Forest Labs. **Вход:** Текст, Изображение, Видео, Аудио · **Выход:** Видео + Аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `bfl/flux-3.1-video` **Эндпоинт:** `POST https://api.comfy.org/v2/models/bfl/flux-3.1-video`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    with Comfy() as client:
        result = client.models.run(
            "bfl/flux-3.1-video",
            {
                "aspect_ratio": "16:9",
                "duration": 5,
                "mode": "fast",
                "prompt": "A slow dolly shot through a rain-soaked neon street at night",
                "resolution": "hd",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("bfl/flux-3.1-video", {
      aspect_ratio: "16:9",
      duration: 5,
      mode: "fast",
      prompt: "A slow dolly shot through a rain-soaked neon street at night",
      resolution: "hd",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"mode\": \"fast\", \"prompt\": \"A slow dolly shot through a rain-soaked neon street at night\", \"resolution\": \"hd\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/bfl/flux-3.1-video/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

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
                "bfl/flux-3.1-video",
                {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "mode": "fast",
                    "prompt": "A slow dolly shot through a rain-soaked neon street at night",
                    "resolution": "hd",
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
    const handle = await comfy.models.submit("bfl/flux-3.1-video", {
      aspect_ratio: "16:9",
      duration: 5,
      mode: "fast",
      prompt: "A slow dolly shot through a rain-soaked neon street at night",
      resolution: "hd",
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
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"mode\": \"fast\", \"prompt\": \"A slow dolly shot through a rain-soaked neon street at night\", \"resolution\": \"hd\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-3.1-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"auto\""

Соотношение сторон результата: auto, 21:9, 2:1, 16:9, 4:3, 1:1, 3:4, 9:16 или 9:21. auto позволяет BFL выбрать значение на основе промпта и любых входов.

duration

integer

обязательно

Длительность видео в целых секундах, от 5 до 20. Цена рассчитывается за секунду выходного видео. Обязательно: auto и отсутствующая длительность пока отклоняются с кодом 400, поскольку BFL при отправке задачи оценивает их по тарифу для 20 секунд.Диапазон: `5`–`20`

mode

string

по умолчанию:"\"quality\""

quality даёт лучший результат, особенно при использовании референсов; fast отвечает быстрее и стоит меньше за секунду. Оба режима принимают одни и те же поля.Возможные значения: `quality`, `fast`

prompt

string

обязательно

Текстовое описание видео. Указывайте референсы по типу и порядку: IMAGE_1, VIDEO_1, AUDIO_1.

references

object[]

От одного до восьми входов-ссылок: изображения, видео или аудио. Запрос со ссылками тарифицируется по тарифу reference-to-video, который также распространяется на редактирование видео. Изображения и аудио до 20 MB, видео MP4 до 50 MB. Длительность аудио может составлять не более 60 секунд, а из видео используются только первые 20 секунд. Нельзя комбинировать с start_frame.

references[].base64

string

Медиа в виде необработанного base64 или data URI. Аудио в необработанном base64 считывается как WAV; тип медиа из data URI задаёт формат аудио.

references[].type

string

обязательно

Тип медиа.Возможные значения: `image`, `video`, `audio`

references[].url

string

Публичный URL (http(s)) для этого медиафайла.

resolution

string

по умолчанию:"\"hd\""

Класс разрешения: hd, fhd, qhd (2K) или uhd (4K). Цена за секунду зависит от класса. Точные размеры кратны 32 и меняются в зависимости от соотношения сторон.Возможные значения: `hd`, `fhd`, `qhd`, `uhd`

safety_tolerance

integer

по умолчанию:"2"

Уровень допуска для модерации входных и выходных данных, где 0 означает наиболее строгий уровень. Согласно документации BFL, максимум равен 4, если BFL не одобрила для организации более высокий уровень.Диапазон: `0`–`…`

start_frame

string

Только изображение в видео. Начальный кадр видео: изображение JPEG, PNG или WebP в виде URL http(s) или строки base64, размером не более 20 МБ. Нельзя комбинировать с референсами.

user

string

Необязательный идентификатор конечного пользователя для платформы, обслуживающей собственных пользователей.

version

string

по умолчанию:"\"latest\""

Версия эндпоинта. Последняя соответствует текущему релизу.

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/bfl/flux-3.1-video/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

cost

number

Стоимость в кредитах, указанная провайдером. Заполняется, когда задача переходит в состояние «Готов».Формат: `float`

id

string

обязательно

Идентификатор задачи BFL.

progress

number

Необязательный прогресс генерации, сообщаемый BFL.Диапазон: `0`–`1`Формат: `float`

result

object

обязательно

Завершённая генерация. Значение здесь не может быть null: запись `required` этого компонента служит гарантией того, что ответ `200` несёт результат, а допускающий null `result` свёл бы её к проверке наличия ключа.

result.cost

number

Стоимость генерации, указанная провайдером. Это число BFL, а не списание средств Comfy.Формат: `double`

result.duration

number

Длительность генерации в секундах, сообщаемая провайдером.Формат: `double`

result.end_time

number

Время завершения генерации, сообщаемое провайдером, в секундах с начала эпохи Unix. `double` по той же причине, что и `start_time`.Формат: `double`

result.prompt

string

Промпт, который фактически использовался при генерации, после любого увеличения промпта.

result.sample

string (uri)

Подписанный URL для сгенерированного ресурса. Router повторно размещает ресурс в хранилище Comfy и перезаписывает это поле, поэтому обычно это URL, размещённый в Comfy, действительный до 24 часов: при выпуске он подписывается на 24 часа и воспроизводится из 23-часовой записи, поэтому при последующем опросе может вернуться URL, у которого осталось всего около часа; конечный узел, для которого не удалось выполнить повторное размещение, вместо этого сохраняет собственный короткоживущий URL доставки BFL: примерно два часа для видео и примерно десять минут для изображений. В любом случае срок действия ссылки истекает, поэтому скачайте ресурс, а не сохраняйте URL.Формат: `uri`

result.seed

integer

Сид, использованный при генерации: переданный или выбранный провайдером. Объявлен как `int64`, поскольку BFL возвращает сиды выше 2^31 (например, 2784347701), а неформатированный `integer` генерирует их как 32-битное поле во многих генераторах SDK.Формат: `int64`

result.start_time

number

Время начала генерации, сообщённое провайдером, в секундах с начала эпохи Unix. `double`, а не `float`: шаг float32 вблизи современного значения эпохи составляет ~128 секунд, из-за чего весь интервал генерации схлопывается в одно декодированное значение.Формат: `double`

status

string

обязательно

Статус задачи: В ожидании, Рассуждение, Генерация, Готов, Запрос проверен модерацией, Содержимое проверено модерацией, Ошибка или Задача не найдена.

## Примеры

### Входы
    
    
    {
      "aspect_ratio": "16:9",
      "duration": 5,
      "mode": "fast",
      "prompt": "A slow dolly shot through a rain-soaked neon street at night",
      "resolution": "hd"
    }
    

### Выходы
    
    
    {
      "cost": null,
      "id": "b2e0c1a4-0f2f-4a55-9f2e-2f9a1c0d4e77",
      "progress": null,
      "result": {
        "cost": null,
        "duration": 3.4,
        "end_time": 1767225603.4,
        "prompt": "A watercolor painting of a lighthouse at dawn, soft light on the water",
        "sample": "https://example.invalid/bfl/flux-pro-1.1/sample.png",
        "seed": 2784347701,
        "start_time": 1767225600
      },
      "status": "Ready"
    }
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Последнее изменение 29 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/black-forest-labs/flux-3-1-video/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/black-forest-labs/flux-3-1-video/code)

[FLUX 3.1 Image](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-3-1-image/code)[FLUX 3 Image](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-3-image/code)
