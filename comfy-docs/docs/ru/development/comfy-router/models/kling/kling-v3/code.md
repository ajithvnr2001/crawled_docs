---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v3/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kling V3 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:44.689219+00:00
---

# Использовать Kling V3 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v3/code/

## На этой странице

Наверх

  * Быстрый старт
  * Провайдеры, обслуживающие модель
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Входы
    * Выходы
  * Перед публикацией



Kling

# Использовать Kling V3 с Comfy Router

Копировать страницуКопировать страницу

Вызов kling/kling-v3 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/kling-v3`, предоставляемая сервисом Comfy Router от Kling. **Вход:** изображение, текст · **Выход:** видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL это тот же вызов по «сырому» HTTP. **ID модели:** `kling/kling-v3` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/kling-v3`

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
            "kling/kling-v3",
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
    const { data } = await comfy.models.run("kling/kling-v3", {
      aspect_ratio: "16:9",
      duration: "5",
      mode: "std",
      prompt: "A red fox trotting through falling snow, cinematic lighting.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-v3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": \"5\", \"mode\": \"std\", \"prompt\": \"A red fox trotting through falling snow, cinematic lighting.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/kling-v3/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "kling/kling-v3",
                {
                    "aspect_ratio": "16:9",
                    "duration": "5",
                    "mode": "std",
                    "prompt": "A red fox trotting through falling snow, cinematic lighting.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственная полезная нагрузка провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, возбуждает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("kling/kling-v3", {
      aspect_ratio: "16:9",
      duration: "5",
      mode: "std",
      prompt: "A red fox trotting through falling snow, cinematic lighting.",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // То же значение, которое возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-v3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": \"5\", \"mode\": \"std\", \"prompt\": \"A red fox trotting through falling snow, cinematic lighting.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-v3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/kling-v3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Провайдеры, обслуживающие модель

Эта модель обслуживается напрямую через Comfy Router, если в запросе не указан другой провайдер. Провайдеры ниже также её обслуживают: на том же эндпоинте и с тем же ID модели, который выбирается параметром запроса `model_provider`.

  * **Comfy** (по умолчанию): `POST https://api.comfy.org/v2/models/kling/kling-v3`
  * **Higgsfield** , как `higgsfield/higgsfield-kling-3-std`: `POST https://api.comfy.org/v2/models/kling/kling-v3?model_provider=higgsfield`
    * Отклоняются с `invalid_input`: `image`, `image_tail`, `mode`, отличный от `std` (например, `"pro"`)
    * Резервный вариант: если Higgsfield завершается ошибкой, запрос один раз повторяется на Kling (провайдер по умолчанию). Отправьте `fallback_provider=false`, чтобы отказаться от этого. Отклонённые входы и запросы BYOK не переключаются на резервный провайдер.
  * **Tencent** : `POST https://api.comfy.org/v2/models/kling/kling-v3?model_provider=tencent`
    * Ограничения: 720P, без звука; 3–15 секунд (по умолчанию 5); соотношение сторон 16:9, 9:16 или 1:1
    * Отклоняются с `invalid_input`: `image`, `image_tail`, `sound: "on"`, `mode`, отличный от `std` (например, `"pro"`), `multi_shot`, `multi_prompt`, `shot_type`
    * Резервный вариант: если Tencent завершается ошибкой, запрос один раз повторяется на Kling (провайдер по умолчанию). Отправьте `fallback_provider=false`, чтобы отказаться от этого. Отклонённые входы и запросы BYOK не переключаются на резервный провайдер.

Значение `strict_mode` по умолчанию равно false, поэтому Router переводит нативное тело запроса, описанное на этой странице, в собственную схему провайдера и переводит ответ обратно. См. [`model_provider`, `strict_mode` и `fallback_provider`](https://docs.comfy.org/ru/development/comfy-router/reference#post-v2modelsprovidermodel) в справочнике по API, а также [Провайдеры, обслуживающие модель](https://docs.comfy.org/ru/development/comfy-router/providers), где перечислены все модели, маршрутизируемые таким образом.

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"16:9\""

Соотношение сторон видеоВозможные значения: `16:9`, `9:16`, `1:1`

callback_url

string (uri)

Адрес для callback-уведомлений. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает вместо вас.Формат: `uri`

camera_control

object

camera_control.config

object

camera_control.config.horizontal

number

Управляет движением камеры вдоль горизонтальной оси (ось x). Отрицательное значение означает движение влево, положительное означает движение вправо.Диапазон: от `-10` до `10`

camera_control.config.pan

number

Управляет поворотом камеры в вертикальной плоскости (ось x). Отрицательное значение означает поворот вниз, положительное означает поворот вверх.Диапазон: от `-10` до `10`

camera_control.config.roll

number

Управляет величиной крена камеры (ось z). Отрицательное значение означает против часовой стрелки, положительное означает по часовой стрелке.Диапазон: от `-10` до `10`

camera_control.config.tilt

number

Управляет поворотом камеры в горизонтальной плоскости (ось y). Отрицательное значение означает поворот влево, положительное означает поворот вправо.Диапазон: от `-10` до `10`

camera_control.config.vertical

number

Управляет движением камеры вдоль вертикальной оси (ось y). Отрицательное значение означает движение вниз, положительное означает движение вверх.Диапазон: от `-10` до `10`

camera_control.config.zoom

number

Управляет изменением фокусного расстояния камеры. Отрицательное значение означает более узкое поле зрения, положительное означает более широкое поле зрения.Диапазон: от `-10` до `10`

camera_control.type

string

Тип предустановленных движений камеры. simple: настраиваемое движение камеры. down_back: камера опускается и движется назад. forward_up: камера движется вперёд и наклоняется вверх. right_turn_forward: повернуть вправо и двигаться вперёд. left_turn_forward: повернуть влево и двигаться вперёд.Возможные значения: `simple`, `down_back`, `forward_up`, `right_turn_forward`, `left_turn_forward`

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

Пользовательский ID задачи. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает вместо вас.

model_name

string

Имя модели. Пропустите его или отправьте null при использовании Comfy Router; модель выбирается по пути запроса. Указанное имя должно совпадать с этим путём.

multi_prompt

object[]

Информация о каждом сториборде, например промпты и длительность. Поддерживается до 6 сторибордов, минимум 1. Обязательно, когда multi_shot равно true и shot_type равно customize.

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

Создавать ли видео из нескольких шотов. Если true, параметр prompt недействителен. Если false, параметры shot_type и multi_prompt недействительны.

negative_prompt

string

Негативный текстовый промпт. Рекомендуется дополнять негативную информацию негативными предложениями прямо в позитивном промпте.

prompt

string

Позитивный текстовый промпт. Используйте <<<voice_1>>>, чтобы указать голос, соответствующий порядку в параметре voice_list. Задача может ссылаться не более чем на 2 голоса. При указании голоса значение параметра sound должно быть on.

shot_type

string

Метод раскадровки. Обязательно, когда параметр multi_shot имеет значение true.Возможные значения: `customize`, `intelligence`

sound

string

по умолчанию:"\"off\""

Генерировать ли звук одновременно с видео. Только V2.6 и последующие версии модели поддерживают этот параметр.Возможные значения: `on`, `off`

voice_list

object[]

Список голосов, на которые ссылаются при генерации видео. Поддерживается до 2 голосов; ссылайтесь на них в `prompt` как <<<voice_1>>> и <<<voice_2>>> в порядке списка. Требуется `sound` со значением «on», что поддерживают только V2.6 и последующие версии модели; на более ранней модели или при `sound` со значением по умолчанию «off» голоса не применяются.

voice_list[].voice_id

string

обязательно

ID голоса, полученный через API настройки голосов, или системный предустановленный ID голоса.

watermark_info

object

Генерировать ли результаты с водяным знаком одновременно. Пользовательский водяной знак на данный момент не поддерживается.

watermark_info.enabled

boolean

true означает, что водяной знак генерируется, false означает, что он не генерируется.

image

string

Reference Image: URL или строка в кодировке Base64, размер не может превышать 10MB, разрешение не менее 300*300px, соотношение сторон от 1:2.5 до 2.5:1. Строка Base64 не должна содержать префикс data:image.

image_tail

string

Reference Image: управление конечным кадром. URL или строка в кодировке Base64, размер не может превышать 10MB, разрешение не менее 300*300px. Строка Base64 не должна содержать префикс data:image. Нельзя использовать одновременно с dynamic_masks/static_mask или camera_control.

mode

string

по умолчанию:"\"std\""

Режим генерации видео. std: стандартный режим, экономичный по стоимости. pro: профессиональный режим, генерирует видео большей длительности, но с более высоким качеством. 4k: режим Ultra-HD, генерирует видео с разрешением 4K. Только kling-v3 в этом семействе поддерживает 4k; все остальные модели Kling для текста в видео принимают только pro/std.Возможные значения: `std`, `pro`, `4k`

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/kling/kling-v3/openapi.json`, того же документа, по которому он проверяет вызов, до того как запрос достигнет провайдера.

### Выходы

code

integer

Код ошибки

data

object

data.created_at

integer

Время создания задачи, Unix-время в миллисекундах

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

Информация о статусе задачи. При ошибке отображается причина сбоя.

data.updated_at

integer

Время обновления задачи, Unix-время в миллисекундах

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/kling-v3/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/kling-v3/code)

[Kling V3 Omni](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v3-omni/code)[Kling Video O1](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-video-o1/code)
