---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v2-5-turbo/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kling V2.5 Turbo \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:44.017378+00:00
---

# Использовать Kling V2.5 Turbo с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v2-5-turbo/code/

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

# Использовать Kling V2.5 Turbo с Comfy Router

Копировать страницуКопировать страницу

Вызов kling/kling-v2-5-turbo через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/kling-v2-5-turbo`, предоставляемый Comfy Router от Kling. **Вход:** Изображение, Текст · **Выход:** Видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов по «сырому» HTTP. **ID модели:** `kling/kling-v2-5-turbo` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/kling-v2-5-turbo`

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
            "kling/kling-v2-5-turbo",
            {
                "aspect_ratio": "16:9",
                "duration": "5",
                "mode": "std",
                "prompt": "A red fox trotting through falling snow, cinematic lighting.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("kling/kling-v2-5-turbo", {
      aspect_ratio: "16:9",
      duration: "5",
      mode: "std",
      prompt: "A red fox trotting through falling snow, cinematic lighting.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-v2-5-turbo \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": \"5\", \"mode\": \"std\", \"prompt\": \"A red fox trotting through falling snow, cinematic lighting.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/kling-v2-5-turbo/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "kling/kling-v2-5-turbo",
                {
                    "aspect_ratio": "16:9",
                    "duration": "5",
                    "mode": "std",
                    "prompt": "A red fox trotting through falling snow, cinematic lighting.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте до завершения запроса, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, здесь возбуждает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("kling/kling-v2-5-turbo", {
      aspect_ratio: "16:9",
      duration: "5",
      mode: "std",
      prompt: "A red fox trotting through falling snow, cinematic lighting.",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте до завершения запроса, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-v2-5-turbo/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": \"5\", \"mode\": \"std\", \"prompt\": \"A red fox trotting through falling snow, cinematic lighting.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-v2-5-turbo/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока она ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/kling-v2-5-turbo/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"16:9\""

Соотношение сторон видеоВозможные значения: `16:9`, `9:16`, `1:1`

callback_url

string (uri)

Адрес для callback-уведомлений. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает статус за вас.Формат: `uri`

camera_control

object

camera_control.config

object

camera_control.config.horizontal

number

Управляет движением камеры вдоль горизонтальной оси (оси x). Отрицательное значение означает движение влево, положительное означает движение вправо.Диапазон: от `-10` до `10`

camera_control.config.pan

number

Управляет поворотом камеры в вертикальной плоскости (ось x). Отрицательное значение означает поворот вниз, положительное означает поворот вверх.Диапазон: от `-10` до `10`

camera_control.config.roll

number

Управляет величиной крена камеры (ось z). Отрицательное значение означает поворот против часовой стрелки, положительное означает поворот по часовой стрелке.Диапазон: от `-10` до `10`

camera_control.config.tilt

number

Управляет поворотом камеры в горизонтальной плоскости (ось y). Отрицательное значение означает поворот влево, положительное означает поворот вправо.Диапазон: от `-10` до `10`

camera_control.config.vertical

number

Управляет движением камеры вдоль вертикальной оси (оси y). Отрицательное значение означает движение вниз, положительное означает движение вверх.Диапазон: от `-10` до `10`

camera_control.config.zoom

number

Управляет изменением фокусного расстояния камеры. Отрицательное значение означает более узкое поле зрения, положительное означает более широкое поле зрения.Диапазон: от `-10` до `10`

camera_control.type

string

Предопределённый тип движения камеры. simple: настраиваемое движение камеры. down_back: камера опускается и движется назад. forward_up: камера движется вперёд и наклоняется вверх. right_turn_forward: поворот вправо и движение вперёд. left_turn_forward: поворот влево и движение вперёд.Возможные значения: `simple`, `down_back`, `forward_up`, `right_turn_forward`, `left_turn_forward`

cfg_scale

number

по умолчанию:"0.5"

Гибкость при генерации видео. Чем выше значение, тем ниже степень гибкости модели и тем сильнее соответствие промпту пользователя.Диапазон: от `0` до `1`Формат: `float`

duration

string

по умолчанию:"\"5\""

Длительность видео в секундахВозможные значения: `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`

external_task_id

string

Пользовательский ID задачи. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает статус за вас.

model_name

string

Имя модели. Пропустите его или передайте null при использовании Comfy Router; модель выбирается по пути запроса. Переданное имя должно соответствовать этому пути.

multi_prompt

object[]

Информация о каждой раскадровке: промпты и длительность. Поддерживается до 6 раскадровок, минимум 1. Обязательно, когда multi_shot имеет значение true, а shot_type имеет значение customize.

multi_prompt[].duration

string

Длительность этой раскадровки в секундах. Не должна превышать общую длительность задачи и не должна быть меньше 1. Сумма длительностей всех раскадровок равна общей длительности задачи.

multi_prompt[].index

integer

Порядковый номер кадра

multi_prompt[].prompt

string

Промпт для этой раскадровки. Максимальная длина: 512 символов.

multi_shot

boolean

по умолчанию:"false"

Генерировать ли видео из нескольких кадров. Если true, параметр prompt недействителен. Если false, параметры shot_type и multi_prompt недействительны.

negative_prompt

string

Негативный текстовый промпт. Рекомендуется дополнять негативный промпт негативными формулировками прямо в положительном промпте.

prompt

string

Положительный текстовый промпт. Используйте <<<voice_1>>>, чтобы указать голос в соответствии с порядком в параметре voice_list. Задача может ссылаться максимум на 2 голоса. При указании голоса параметр sound должен иметь значение on.

shot_type

string

Метод раскадровки. Обязательно, когда параметр multi_shot имеет значение true.Возможные значения: `customize`, `intelligence`

sound

string

по умолчанию:"\"off\""

Генерировать ли звук одновременно с видео. Этот параметр поддерживается только в модели V2.6 и более поздних версиях.Возможные значения: `on`, `off`

voice_list

object[]

Список голосов, на которые ссылаются при генерации видео. Поддерживается до 2 голосов; ссылайтесь на них в `prompt` как <<<voice_1>>> и <<<voice_2>>> в порядке списка. Требует, чтобы для `sound` было задано «on», что поддерживается только в модели V2.6 и более поздних версиях; в более ранней модели или если `sound` оставлен по умолчанию «off», голоса не применяются.

voice_list[].voice_id

string

обязательно

ID голоса, полученный через API настройки голоса, или ID системного предустановленного голоса.

watermark_info

object

Генерировать ли результаты с водяным знаком. Пользовательский водяной знак в настоящее время не поддерживается.

watermark_info.enabled

boolean

true означает, что водяной знак генерируется, false означает, что он не генерируется.

image

string

Референсное изображение: URL или строка в кодировке Base64, не должна превышать 10MB, разрешение не менее 300*300px, соотношение сторон в диапазоне от 1:2.5 до 2.5:1. Base64 не должен содержать префикс data:image.

image_tail

string

Референсное изображение: управление конечным кадром. URL или строка в кодировке Base64, не должна превышать 10MB, разрешение не менее 300*300px. Base64 не должен содержать префикс data:image. Нельзя использовать одновременно с dynamic_masks/static_mask или camera_control.

mode

string

по умолчанию:"\"std\""

Режим генерации видео. std: Standard Mode, экономичный вариант. pro: Professional Mode, генерирует видео большей длительности, но с более высоким качеством.Возможные значения: `std`, `pro`

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/kling/kling-v2-5-turbo/openapi.json`: это тот же документ, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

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

URL сгенерированного видео с водяным знаком, формат с защитой от хотлинкингаФормат: `uri`

data.task_status

string

Статус задачиВозможные значения: `submitted`, `processing`, `succeed`, `failed`

data.task_status_msg

string

Информация о статусе задачи: при сбое задачи отображается причина ошибки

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
      "mode": "std",
      "prompt": "A red fox trotting through falling snow, cinematic lighting."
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/kling-v2-5-turbo/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/kling-v2-5-turbo/code)

[Kling Long Image 4.0](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-long-image-4-0/code)[Kling V2.6](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v2-6/code)
