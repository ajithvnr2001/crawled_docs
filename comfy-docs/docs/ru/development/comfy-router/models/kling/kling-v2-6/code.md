---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v2-6/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kling V2.6 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:44.590954+00:00
---

# Использовать Kling V2.6 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v2-6/code/

## На этой странице

Наверх

  * Быстрый старт
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Вход
    * Выход
  * Перед публикацией



Kling

# Использовать Kling V2.6 с Comfy Router

Копировать страницуКопировать страницу

Вызов kling/kling-v2-6 через Comfy Router: конечная точка, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/kling-v2-6`, предоставляемого Comfy Router от Kling. **Вход:** изображение, текст · **Выход:** видео

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов по обычному HTTP. **ID модели:** `kling/kling-v2-6` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/kling-v2-6`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "kling/kling-v2-6",
            {
                "aspect_ratio": "16:9",
                "duration": "5",
                "mode": "std",
                "prompt": "A red fox trotting through falling snow, cinematic lighting.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("kling/kling-v2-6", {
      aspect_ratio: "16:9",
      duration: "5",
      mode: "std",
      prompt: "A red fox trotting through falling snow, cinematic lighting.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-v2-6 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": \"5\", \"mode\": \"std\", \"prompt\": \"A red fox trotting through falling snow, cinematic lighting.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/kling-v2-6/requests`. Router отвечает `201` с `request_id` сразу после того, как запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "kling/kling-v2-6",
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
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("kling/kling-v2-6", {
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
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-v2-6/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": \"5\", \"mode\": \"std\", \"prompt\": \"A red fox trotting through falling snow, cinematic lighting.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-v2-6/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/kling-v2-6/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

по умолчанию:"\"16:9\""

Соотношение сторон видеоВозможные значения: `16:9`, `9:16`, `1:1`

callback_url

string (uri)

Адрес для callback-уведомлений. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает за вас.Формат: `uri`

camera_control

object

camera_control.config

object

camera_control.config.horizontal

number

Управляет движением камеры вдоль горизонтальной оси (оси x). Отрицательное значение означает движение влево, положительное означает движение вправо.Диапазон: от `-10` до `10`

camera_control.config.pan

number

Управляет поворотом камеры в вертикальной плоскости (оси x). Отрицательное значение означает поворот вниз, положительное означает поворот вверх.Диапазон: от `-10` до `10`

camera_control.config.roll

number

Управляет величиной крена камеры (оси z). Отрицательное значение означает поворот против часовой стрелки, положительное означает поворот по часовой стрелке.Диапазон: от `-10` до `10`

camera_control.config.tilt

number

Управляет поворотом камеры в горизонтальной плоскости (оси y). Отрицательное значение означает поворот влево, положительное означает поворот вправо.Диапазон: от `-10` до `10`

camera_control.config.vertical

number

Управляет движением камеры вдоль вертикальной оси (оси y). Отрицательное значение означает движение вниз, положительное означает движение вверх.Диапазон: от `-10` до `10`

camera_control.config.zoom

number

Управляет изменением фокусного расстояния камеры. Отрицательное значение означает более узкое поле зрения, положительное означает более широкое поле зрения.Диапазон: от `-10` до `10`

camera_control.type

string

Предустановленный тип движения камеры. simple: настраиваемое движение камеры. down_back: камера опускается и движется назад. forward_up: камера движется вперёд и наклоняется вверх. right_turn_forward: повернуть вправо и двигаться вперёд. left_turn_forward: повернуть влево и двигаться вперёд.Возможные значения: `simple`, `down_back`, `forward_up`, `right_turn_forward`, `left_turn_forward`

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

Пользовательский ID задачи. Игнорируется: comfy-api отбрасывает это поле перед пересылкой; Comfy Router опрашивает за вас.

model_name

string

Имя модели. Пропустите его или отправьте null при использовании Comfy Router; модель выбирается по пути запроса. Указанное имя должно соответствовать этому пути.

multi_prompt

object[]

Информация о каждой раскадровке: промпты и длительность. Поддерживается до 6 раскадровок, минимум 1. Обязательно, когда multi_shot равен true, а shot_type равен customize.

multi_prompt[].duration

string

Длительность этой раскадровки в секундах. Не должна превышать общую длительность задачи и не должна быть меньше 1. Сумма длительностей всех раскадровок равна общей длительности задачи.

multi_prompt[].index

integer

Порядковый номер кадра

multi_prompt[].prompt

string

Текст промпта для этой раскадровки. Максимальная длина 512 символов.

multi_shot

boolean

по умолчанию:"false"

Генерировать ли видео с несколькими кадрами. Если true, параметр prompt недопустим. Если false, параметры shot_type и multi_prompt недопустимы.

negative_prompt

string

Негативный текстовый промпт. Рекомендуется дополнять информацию негативного промпта отрицательными предложениями непосредственно внутри положительных промптов.

prompt

string

Положительный текстовый промпт. Используйте <<<voice_1>>>, чтобы указать голос, соответствующий порядку в параметре voice_list. В одной задаче можно указать до 2 голосов. При указании голоса значение параметра sound должно быть on.

shot_type

string

Метод раскадровки. Обязательно, когда параметр multi_shot установлен в true.Возможные значения: `customize`, `intelligence`

sound

string

по умолчанию:"\"off\""

Генерировать ли звук одновременно с видео. Этот параметр поддерживают только V2.6 и последующие версии модели.Возможные значения: `on`, `off`

voice_list

object[]

Список голосов, на которые ссылаются при генерации видео. Поддерживается до 2 голосов; ссылайтесь на них в `prompt` как <<<voice_1>>> и <<<voice_2>>> в порядке списка. Требуется, чтобы `sound` был установлен в «on»; это поддерживают только V2.6 и последующие версии модели. На более ранней модели или если `sound` оставлен в значении по умолчанию «off», голоса не применяются.

voice_list[].voice_id

string

обязательно

ID голоса, полученный через API пользовательских голосов, или ID системного предустановленного голоса.

watermark_info

object

Генерировать ли результаты с водяным знаком одновременно. Пользовательский водяной знак сейчас не поддерживается.

watermark_info.enabled

boolean

true означает создавать водяной знак, false означает не создавать.

image

string

Референсное изображение: URL или строка в кодировке Base64, не может превышать 10MB, разрешение не менее 300*300px, соотношение сторон в диапазоне 1:2.5 ~ 2.5:1. Base64 не должен включать префикс data:image.

image_tail

string

Референсное изображение: управление конечным кадром. URL или строка в кодировке Base64, не может превышать 10MB, разрешение не менее 300*300px. Base64 не должен включать префикс data:image. Нельзя использовать одновременно с dynamic_masks/static_mask или camera_control.

mode

string

по умолчанию:"\"std\""

Режим генерации видео. std: стандартный режим, экономичный. pro: профессиональный режим, генерирует видео большей длительности, но с более высоким качеством.Возможные значения: `std`, `pro`

Сгенерировано из схемы, доступной в Router по адресу `GET /v2/models/kling/kling-v2-6/openapi.json`; это тот же документ, по которому проверяется вызов, прежде чем запрос достигнет провайдера.

### Выходы

code

integer

Код ошибки

data

object

data.created_at

integer

Время создания задачи, Unix timestamp в миллисекундах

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

Информация о статусе задачи: при ошибке отображается причина сбоя

data.updated_at

integer

Время обновления задачи, Unix timestamp в миллисекундах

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

### Вход
    
    
    {
      "aspect_ratio": "16:9",
      "duration": "5",
      "mode": "std",
      "prompt": "A red fox trotting through falling snow, cinematic lighting."
    }
    

### Выход
    
    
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/kling-v2-6/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/kling-v2-6/code)

[Kling V2.5 Turbo](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v2-5-turbo/code)[Kling V3 Omni](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v3-omni/code)
