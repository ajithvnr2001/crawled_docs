---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-video-o1/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kling Video O1 \u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:44.414656+00:00
---

# Использовать Kling Video O1 в Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-video-o1/code/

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

# Использовать Kling Video O1 в Comfy Router

Копировать страницуКопировать страницу

Вызов kling/kling-video-o1 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/kling-video-o1`, предоставляемый Comfy Router от Kling. **Вход:** текст, изображение, видео · **Выход:** видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. В сниппетах Python и TypeScript используются Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL делает тот же вызов напрямую по HTTP. **ID модели:** `kling/kling-video-o1` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/kling-video-o1`

  * Дождаться результата

  * Поставить в очередь и забрать результат позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "kling/kling-video-o1",
            {
                "aspect_ratio": "16:9",
                "duration": "5",
                "mode": "pro",
                "prompt": "A paper boat drifting down a rain-soaked street at dusk.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("kling/kling-video-o1", {
      aspect_ratio: "16:9",
      duration: "5",
      mode: "pro",
      prompt: "A paper boat drifting down a rain-soaked street at dusk.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-video-o1 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": \"5\", \"mode\": \"pro\", \"prompt\": \"A paper boat drifting down a rain-soaked street at dusk.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/kling-video-o1/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. Страница [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "kling/kling-video-o1",
                {
                    "aspect_ratio": "16:9",
                    "duration": "5",
                    "mode": "pro",
                    "prompt": "A paper boat drifting down a rain-soaked street at dusk.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственная полезная нагрузка провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("kling/kling-video-o1", {
      aspect_ratio: "16:9",
      duration: "5",
      mode: "pro",
      prompt: "A paper boat drifting down a rain-soaked street at dusk.",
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
    curl https://api.comfy.org/v2/models/kling/kling-video-o1/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": \"5\", \"mode\": \"pro\", \"prompt\": \"A paper boat drifting down a rain-soaked street at dusk.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая указанные в каждом ответе секунды Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-video-o1/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/kling-video-o1/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

Соотношение сторон кадра сгенерированного видео (ширина:высота). Обязательно, когда не используются функции ссылки на первый кадр или редактирования видео.Возможные значения: `16:9`, `9:16`, `1:1`

callback_url

string (uri)

Адрес для callback-уведомлений о результате этой задачи. Если он настроен, сервер будет активно уведомлять об изменении статуса задачи. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает статус за вас.Формат: `uri`

duration

string

по умолчанию:"\"5\""

Длительность видео в секундах. При использовании функции редактирования видео (refer_type: base) длительность результата совпадает с входным видео, и этот параметр недействителен.Возможные значения: `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`

element_list

object[]

Список референсных элементов, настроенный по ID элемента.

element_list[].element_id

integer

обязательно

ID элементаФормат: `int64`

external_task_id

string

Пользовательский ID задачи. Должен быть уникальным в пределах одной учётной записи пользователя. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает статус за вас.

image_list

object[]

Список референсных изображений. Может включать референсные изображения элемента, сцены, стиля и т. п. либо использоваться как первый или последний кадр для генерации видео.

image_list[].image_url

string

Изображение в кодировке Base64 или URL изображения (убедитесь в доступности). Поддерживаемые форматы: .jpg/.jpeg/.png. Размер файла не может превышать 10MB. Ширина и высота должны быть не менее 300px, соотношение сторон от 1:2.5 до 2.5:1.

image_list[].type

string

Первый или последний кадр изображения. first_frame означает первый кадр, end_frame: последний кадр. В настоящее время не поддерживается только последний кадр.Возможные значения: `first_frame`, `end_frame`

model_name

string

Имя модели. Пропустите его или отправьте null при использовании Comfy Router: модель выбирается по пути запроса. Переданное имя должно совпадать с этим путём.

multi_prompt

object[]

Информация о каждом сториборде, например промпты и длительность. Поддерживается до 6 сторибордов, минимум 1. Обязательно, когда multi_shot имеет значение true и shot_type имеет значение customize.

multi_prompt[].duration

string

Длительность этого сториборда в секундах. Не должна превышать общую длительность задачи и не должна быть меньше 1. Сумма длительностей всех сторибордов равна общей длительности задачи.

multi_prompt[].index

integer

Порядковый номер шота

multi_prompt[].prompt

string

Промпт для этого сториборда. Максимальная длина: 512 символов.

multi_shot

boolean

по умолчанию:"false"

Генерировать ли видео с несколькими шотами. Если true, параметр prompt недействителен. Если false, параметры shot_type и multi_prompt недействительны.

prompt

string

Текстовые промпты, которые могут содержать позитивные и негативные описания. Не должны превышать 2 500 символов. Можно указывать элементы, изображения или видео в формате <<<>>> например <<element_1>>, <<<image_1>>>, <<<video_1>>>.

shot_type

string

Метод раскадровки. Обязательно, когда параметр multi_shot имеет значение true.Возможные значения: `customize`, `intelligence`

sound

string

по умолчанию:"\"off\""

Генерировать ли звук одновременно с генерацией видео.Возможные значения: `on`, `off`

video_list

object[]

Список референсных видео. Может использоваться как референсное видео функции или как видео для редактирования; по умолчанию это видео для редактирования.

video_list[].keep_original_sound

string

Сохранять ли оригинальный звук видео. yes означает сохранение, no: без сохранения.Возможные значения: `yes`, `no`

video_list[].refer_type

string

Тип референсного видео. feature: референсное видео функции, base: видео для редактирования.Возможные значения: `feature`, `base`

video_list[].video_url

string

обязательно

URL загруженного видео. Поддерживаются только форматы .mp4/.mov. Длительность от 3 до 10 секунд. Разрешение должно быть от 720px до 2160px. Поддерживается частота кадров 24-60 fps. Можно загрузить только 1 видео размером не более 200MB.

watermark_info

object

Генерировать ли результаты с водяным знаком одновременно. Пользовательский водяной знак в настоящее время не поддерживается.

watermark_info.enabled

boolean

true означает генерацию водяного знака, false: без генерации.

mode

string

по умолчанию:"\"pro\""

Режим генерации видео. std: стандартный режим, генерирует видео 720P, экономичен. pro: профессиональный режим, генерирует видео 1080P, более высокое качество выходного видео.Возможные значения: `pro`, `std`

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/kling/kling-video-o1/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос достигнет провайдера.

### Выходы

code

integer

Код ошибки

data

object

data.created_at

integer

Время создания задачи, метка времени Unix в миллисекундах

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

URL сгенерированного видео с водяным знаком, формат защиты от хотлинкингаФормат: `uri`

data.task_status

string

Статус задачиВозможные значения: `submitted`, `processing`, `succeed`, `failed`

data.task_status_msg

string

Информация о статусе задачи, при неудаче отображается причина сбоя

data.updated_at

integer

Время обновления задачи, метка времени Unix в миллисекундах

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
      "aspect_ratio": "16:9",
      "duration": "5",
      "mode": "pro",
      "prompt": "A paper boat drifting down a rain-soaked street at dusk."
    }
    

### Выходы
    
    
    {
      "code": 0,
      "data": {
        "created_at": 1798761600000,
        "task_id": "kling-task-1a2b3c4d5e6f",
        "task_result": {
          "videos": [
            {
              "duration": "5",
              "id": "kling-video-6f5e4d3c2b1a",
              "url": "https://example.invalid/kling/kling-v2-5-turbo/generated.mp4"
            }
          ]
        },
        "task_status": "succeed",
        "task_status_msg": "",
        "updated_at": 1798761840000
      },
      "message": "SUCCEED",
      "request_id": "9f2c1a04-7b6e-4d38-8a51-3c0e7d9b2f46"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/kling-video-o1/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/kling-video-o1/code)

[Kling V3](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v3/code)[Videos Avatar Image 2video](https://docs.comfy.org/ru/development/comfy-router/models/kling/videos-avatar-image2video/code)
