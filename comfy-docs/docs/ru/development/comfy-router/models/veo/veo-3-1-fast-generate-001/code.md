---
url: https://docs.comfy.org/ru/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Veo 3.1 Fast Generate 001 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-28T17:34:46.980866+00:00
---

# Использовать Veo 3.1 Fast Generate 001 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code/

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



Veo

# Использовать Veo 3.1 Fast Generate 001 с Comfy Router

Копировать страницуКопировать страницу

Вызов veo/veo-3.1-fast-generate-001 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `veo/veo-3.1-fast-generate-001`, предоставляемой Comfy Router от Veo. **Вход:** Текст, Изображение, Видео · **Выход:** Видео + Аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `veo/veo-3.1-fast-generate-001` **Эндпоинт:** `POST https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001`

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
            "veo/veo-3.1-fast-generate-001",
            {
                "instances": [
                    {
                        "prompt": "a single red maple leaf falling onto still water, slow motion",
                    },
                ],
                "parameters": {
                    "durationSeconds": 4,
                    "generateAudio": False,
                    "sampleCount": 1,
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("veo/veo-3.1-fast-generate-001", {
      instances: [
        {
          prompt: "a single red maple leaf falling onto still water, slow motion",
        },
      ],
      parameters: {
        durationSeconds: 4,
        generateAudio: false,
        sampleCount: 1,
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"instances\": [{\"prompt\":\"a single red maple leaf falling onto still water, slow motion\"}], \"parameters\": {\"durationSeconds\":4,\"generateAudio\":false,\"sampleCount\":1}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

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
                "veo/veo-3.1-fast-generate-001",
                {
                    "instances": [
                        {
                            "prompt": "a single red maple leaf falling onto still water, slow motion",
                        },
                    ],
                    "parameters": {
                        "durationSeconds": 4,
                        "generateAudio": False,
                        "sampleCount": 1,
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
    const handle = await comfy.models.submit("veo/veo-3.1-fast-generate-001", {
      instances: [
        {
          prompt: "a single red maple leaf falling onto still water, slow motion",
        },
      ],
      parameters: {
        durationSeconds: 4,
        generateAudio: false,
        sampleCount: 1,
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
    curl https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"instances\": [{\"prompt\":\"a single red maple leaf falling onto still water, slow motion\"}], \"parameters\": {\"durationSeconds\":4,\"generateAudio\":false,\"sampleCount\":1}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

instances

object[]

instances[].cameraControl

string

Тип движения камеры. Требуется предоставить изображение.Возможные значения: `fixed`, `pan_left`, `pan_right`, `tilt_up`, `tilt_down`, `truck_left`, `truck_right`, `pedestal_up`, `pedestal_down`, `push_in`, `pull_out`

instances[].image

object

Необязательное изображение первого кадра для управления генерацией видео

instances[].image.bytesBase64Encoded

string (byte)

Данные изображения в кодировке Base64Формат: `byte`

instances[].image.gcsUri

string

URI Cloud Storage для изображения. В запросе без BYOK URI `gs://` (или его вариант `https://storage.googleapis.com`), указывающий на бакет, принадлежащий Comfy, отклоняется с кодом 400, если объект не находится под вашим собственным префиксом `POST /customers/storage` или не является видео, которое для вас записала предыдущая генерация Veo.

instances[].image.mimeType

string

MIME-тип изображения (image/jpeg или image/png)Возможные значения: `image/jpeg`, `image/png`

instances[].lastFrame

object

Необязательное изображение последнего кадра. Используется вместе с изображением для генерации видео между первым и последним кадрами. Поддерживается моделями Veo 3.0+.

instances[].lastFrame.bytesBase64Encoded

string (byte)

Данные изображения в кодировке Base64Формат: `byte`

instances[].lastFrame.gcsUri

string

URI Cloud Storage для изображения. В запросе без BYOK URI `gs://` (или его вариант `https://storage.googleapis.com`), указывающий на бакет, принадлежащий Comfy, отклоняется с кодом 400, если объект не находится под вашим собственным префиксом `POST /customers/storage` или не является видео, которое для вас записала предыдущая генерация Veo.

instances[].lastFrame.mimeType

string

MIME-тип изображения (image/jpeg или image/png)Возможные значения: `image/jpeg`, `image/png`

instances[].mask

object

Необязательная маска для редактирования видео. Применяется к входному видео.

instances[].mask.bytesBase64Encoded

string (byte)

Байты маски в кодировке Base64Формат: `byte`

instances[].mask.gcsUri

string

URI Cloud Storage для файла маски. В запросе без BYOK URI `gs://` (или его форма `https://storage.googleapis.com`), указывающий на бакет, принадлежащий Comfy, отклоняется с кодом 400, за исключением случаев, когда объект находится под вашим собственным префиксом `POST /customers/storage` или является видео, которое предыдущая генерация Veo записала для вас.

instances[].mask.maskMode

string

Как применяется маскаВозможные значения: `insert`, `remove`, `remove_static`, `outpaint`

instances[].mask.mimeType

string

MIME-тип маски (image/png, image/jpeg, image/webp или форматы видео)

instances[].prompt

string

обязательно

Текстовое описание видео, которое нужно сгенерировать

instances[].referenceImages

object[]

Необязательные референсные изображения для управления генерацией видео. Поддерживается до 3 изображений ресурсов или 1 изображение стиля. Поддерживается моделями veo-3.1-generate-001 и veo-3.1-fast-generate-001; недоступно для veo-3.1-lite-generate-001.

instances[].referenceImages[].image

object

обязательно

instances[].referenceImages[].image.bytesBase64Encoded

string (byte)

Данные изображения в кодировке Base64Формат: `byte`

instances[].referenceImages[].image.gcsUri

string

URI Cloud Storage для изображения. В запросе без BYOK URI `gs://` (или его вариант `https://storage.googleapis.com`), указывающий на бакет, принадлежащий Comfy, отклоняется с кодом 400, если объект не находится под вашим собственным префиксом `POST /customers/storage` или не является видео, которое для вас записала предыдущая генерация Veo.

instances[].referenceImages[].image.mimeType

string

MIME-тип изображения (image/jpeg или image/png)Возможные значения: `image/jpeg`, `image/png`

instances[].referenceImages[].referenceId

string

Необязательный идентификатор референсного изображения

instances[].referenceImages[].referenceType

string

обязательно

Тип референсного изображенияВозможные значения: `asset`, `style`

instances[].video

object

Необязательное входное видео для расширения видео или его редактирования. Несовместимо с image и referenceImages.

instances[].video.bytesBase64Encoded

string (byte)

Байты видео в кодировке Base64Формат: `byte`

instances[].video.gcsUri

string

URI Cloud Storage для входного видео. В запросе без BYOK URI `gs://` (или его форма `https://storage.googleapis.com`), указывающий на бакет, принадлежащий Comfy, отклоняется с кодом 400, если только объект не находится под вашим собственным префиксом `POST /customers/storage` или не является видео, которое для вас записал предыдущий запуск генерации Veo.

instances[].video.mimeType

string

MIME-тип видеоВозможные значения: `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/x-flv`

parameters

object

parameters.aspectRatio

string

Соотношение сторон сгенерированного видео. По умолчанию: 16:9Возможные значения: `16:9`, `9:16`

parameters.compressionQuality

string

Качество сжатия видео. По умолчанию: optimizedВозможные значения: `optimized`, `lossless`

parameters.durationSeconds

number

по умолчанию:"8"

Целевая длительность сгенерированного видео в секундах: 4, 6 или 8. По умолчанию: 8; это значение передаётся, если поле не указано.Возможные значения: `4`, `6`, `8`

parameters.enhancePrompt

boolean

Автоматически улучшает промпт для повышения качества. По умолчанию: true.

parameters.fps

integer

Частота кадров сгенерированных видео в кадрах в секунду

parameters.generateAudio

boolean

Следует ли генерировать аудио вместе с видео. По умолчанию true. Поддерживается моделями Veo 3.0+.

parameters.negativePrompt

string

Текст с описанием того, чего следует избегать в сгенерированном видео

parameters.personGeneration

string

Управляет отображением людей в сгенерированных видео. По умолчанию: allow_adult. `ALLOW` и `BLOCK` также принимаются по той же причине совместимости, по которой их содержит перечисление personGeneration в Veo2GenVidRequest (см. примечание к этому компоненту): партнёрский узел Veo 3 в ComfyUI (comfy_api_nodes/nodes_veo2.py) всегда отправляет один из этих двух вариантов написания, а не собственный вариант Vertex, в `/proxy/veo/{model}/generate` для veo-3.1-generate-001, veo-3.1-fast-generate-001 и veo-3.1-lite-generate-001. Это три идентификатора, которые Router обслуживает по этой структуре. При отправке через Router (`model_provider=veo`) для одного из этих идентификаторов, синхронной или поставленной в очередь (`/v2/models/veo/{model}/requests`), `ALLOW` сопоставляется с `allow_adult`, а `BLOCK` с `dont_allow` до того, как запрос достигнет Vertex (routerVeoMapPersonGeneration, server/middleware/router_veo_person_generation.go), поскольку сам Vertex не принимает ни одного из этих вариантов написания. Прямой вызывающий клиент v1 `/proxy/veo/:modelId/generate` в любом случае не затрагивается: comfy-api не устанавливает валидатор запросов на `/proxy/*`, поэтому это перечисление там уже было документацией без принудительной проверки, а сопоставление, выполняемое только Router, для него не запускается.Возможные значения: `dont_allow`, `allow_adult`, `allowAll`, `ALLOW`, `BLOCK`

parameters.pubsubTopic

string

Топик Cloud Pub/Sub для обновлений о ходе выполнения (projects/{project}/topics/{topic}). Не принимается в запросах с учетными данными Comfy (не BYOK): маршрут генерации отвечает 400, если он присутствует, поскольку операция выполняется в проекте Comfy, и Vertex опубликовал бы сообщение от имени сервисного агента Comfy. Принимается только в запросах с собственным ключом, где Vertex проверяет разрешение на топик в вашем собственном проекте.

parameters.resizeMode

string

Способ изменения размера входного изображения. По умолчанию: padВозможные значения: `pad`, `crop`

parameters.resolution

string

Разрешение выходного видео. Поддерживается моделями Veo 3.0+; 4k недоступно для veo-3.1-lite-generate-001. По умолчанию: 720pВозможные значения: `720p`, `1080p`, `4k`

parameters.sampleCount

integer

Количество генерируемых видео. Если не указано, генерируется 1 видео.Диапазон: `1`–`4`

parameters.seed

integer

Случайный сид для детерминированного результата. Если `sampleCount` > 1, для каждого видео используются разные сиды.Формат: `uint32`

parameters.storageUri

string

Необязательное назначение Cloud Storage для сгенерированных видео, задаваемое как URI `gs://`. ОНО ДОЛЖНО УКАЗЫВАТЬ НА ВАШ СОБСТВЕННЫЙ БАКЕТ. Вне bring-your-own-key этот маршрут работает под собственными учётными данными Google Cloud Comfy, а не под вашими, поэтому назначение внутри бакета, принадлежащего Comfy, было бы записью, выполняемой сервисной учётной записью Comfy в общую структуру и оплачиваемой из проекта Comfy. Запрос, указывающий на такой бакет, отклоняется с кодом 400, и ничего не генерируется: с одним исключением для синхронного вызова Comfy Router (`POST /v2/models/{provider}/{model}`), когда включено платформенное хранилище: значение, указывающее на собственный бакет активов Veo или Gemini Router, заменяется на назначение, которое Router создаёт в вашем собственном платформенном префиксе для этого вызова (см. маршрут Router Veo), и пропускается только это точное назначение, созданное Router. Отправка в очередь Router (`POST /v2/models/{provider}/{model}/requests`) не выполняет такой замены, поэтому отклоняет это значение с кодом 400, как и любой другой бакет, принадлежащий Comfy. Любое другое назначение передаётся в Vertex без изменений, и доступ к нему предоставляете вы. Вызов bring-your-own-key выполняется в вашем собственном проекте и передаётся как есть.

parameters.task

string

Не поддерживается в Veo 3.1: не указывайте это поле. Операция определяется по image, video или referenceImages.Возможные значения: `textToVideo`, `imageToVideo`, `referenceToVideo`, `edit`, `extend`, `upscale`

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/veo/veo-3.1-fast-generate-001/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

done

boolean

Завершена ли операция

error

object

Детали ошибки, присутствуют, если операция завершилась с ошибкой

error.code

integer

Код ошибки gRPC

error.message

string

Сообщение об ошибке

name

string

Имя ресурса операции

response

object

Ответ прогноза, присутствующий, когда значение done равно true

response.@type

string

response.raiMediaFilteredCount

integer

Количество видео, отфильтрованных согласно политикам ответственного ИИ

response.raiMediaFilteredReasons

string[]

Причины, по которым видео были отфильтрованы политиками ответственного использования ИИ

response.videos

object[]

response.videos[].bytesBase64Encoded

string

Содержимое видео в кодировке Base64

response.videos[].gcsUri

string

URI облачного хранилища сгенерированного видео

response.videos[].mimeType

string

MIME-тип видео (video/mp4)

## Примеры

### Входы
    
    
    {
      "instances": [
        {
          "prompt": "a single red maple leaf falling onto still water, slow motion"
        }
      ],
      "parameters": {
        "durationSeconds": 4,
        "generateAudio": false,
        "sampleCount": 1
      }
    }
    

### Выходы
    
    
    {
      "done": true,
      "name": "projects/example-project/locations/us-central1/publishers/google/models/veo-3.1-fast-generate-001/operations/1a2b3c4d",
      "response": {
        "@type": "type.googleapis.com/cloud.ai.large_models.vision.GenerateVideoResponse",
        "raiMediaFilteredCount": 0,
        "videos": [
          {
            "gcsUri": "https://storage.googleapis.com/EXAMPLE_BUCKET/veo/USER_ID/REQUEST_ID/sample_0.mp4",
            "mimeType": "video/mp4"
          }
        ]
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

Последнее изменение 27 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code)

[Video Background Removal](https://docs.comfy.org/ru/development/comfy-router/models/veed/video-background-removal/code)[Veo 3.1 Generate 001](https://docs.comfy.org/ru/development/comfy-router/models/veo/veo-3-1-generate-001/code)
