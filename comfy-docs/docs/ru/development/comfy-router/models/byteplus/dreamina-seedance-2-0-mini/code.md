---
url: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/dreamina-seedance-2-0-mini/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Dreamina Seedance 2.0 Mini \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:34.938105+00:00
---

# Использовать Dreamina Seedance 2.0 Mini с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/dreamina-seedance-2-0-mini/code/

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



BytePlus

# Использовать Dreamina Seedance 2.0 Mini с Comfy Router

Копировать страницуКопировать страницу

Вызов byteplus/dreamina-seedance-2-0-mini через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `byteplus/dreamina-seedance-2-0-mini`, предоставляемый Comfy Router от BytePlus. **Вход:** Текст, Изображение, Видео, Аудио · **Выход:** Видео + Аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов по обычному HTTP. **ID модели:** `byteplus/dreamina-seedance-2-0-mini` **Эндпоинт:** `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-mini`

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
            "byteplus/dreamina-seedance-2-0-mini",
            {
                "content": [
                    {
                        "text": "A red fox trotting through a snowy pine forest",
                        "type": "text",
                    },
                ],
                "duration": 5,
                "ratio": "16:9",
                "resolution": "720p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("byteplus/dreamina-seedance-2-0-mini", {
      content: [
        {
          text: "A red fox trotting through a snowy pine forest",
          type: "text",
        },
      ],
      duration: 5,
      ratio: "16:9",
      resolution: "720p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-mini \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A red fox trotting through a snowy pine forest\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"720p\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-mini/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "byteplus/dreamina-seedance-2-0-mini",
                {
                    "content": [
                        {
                            "text": "A red fox trotting through a snowy pine forest",
                            "type": "text",
                        },
                    ],
                    "duration": 5,
                    "ratio": "16:9",
                    "resolution": "720p",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте до завершения запроса, ожидая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("byteplus/dreamina-seedance-2-0-mini", {
      content: [
        {
          text: "A red fox trotting through a snowy pine forest",
          type: "text",
        },
      ],
      duration: 5,
      ratio: "16:9",
      resolution: "720p",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте до завершения запроса, ожидая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-mini/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A red fox trotting through a snowy pine forest\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"720p\"}"
    
    # 2. Опрашивайте до статуса COMPLETED, ожидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-mini/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-mini/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

callback_url

string (uri)

Игнорируется. Принимается для совместимости с формой запроса BytePlus, но удаляется до отправки задачи, поэтому обратный вызов никогда не отправляется. Вместо этого опрашивайте маршрут статуса задачи, чтобы получить результат.Формат: `uri`

content

object[]

обязательно

Входное содержимое, по которому модель генерирует видео

content[].audio_url

object

Объект входного аудио. Только Seedance 2.5, 2.0, 2.0 fast и 2.0 mini поддерживают аудиовход. Seedance 2.0, 2.0 fast и 2.0 mini не могут использовать только аудио: они должны включать хотя бы 1 изображение или видео. Seedance 2.5 поддерживает ввод только аудио.

content[].audio_url.url

string

обязательно

URL аудио, кодировка Base64 или Asset ID. URL аудио: публичный URL аудио (wav, mp3). Base64: формат data:audio/<format>;base64,<content> Asset ID: формат asset://<ASSET_ID>

content[].draft_task

object

Только для Seedance 2.5. Задача Draft, которую нужно отрендерить как финальное видео. Она должна быть единственным элементом содержимого. Финальное видео повторно использует промпт, входные ассеты, длительность, соотношение, seed, generate_audio и omni_reference_task_type из задачи Draft; не отправляйте их снова. Задайте resolution в этом запросе для выходного уровня финального видео, включая 4k; если он не указан, финальное видео будет 1080p.

content[].draft_task.id

string

обязательно

Идентификатор задачи, возвращённый при создании Draft-видео с параметром `draft`, установленным в true.

content[].image_url

object

content[].image_url.url

string

обязательно

Содержимое изображения для генерации изображение в видео (когда type равен “image_url”) URL изображения: убедитесь, что URL изображения доступен. Содержимое в кодировке Base64: формат должен быть data:image/<format>;base64,<content> Asset ID: формат asset://<ASSET_ID>

content[].role

string

Роль или положение элемента содержимого. Для изображений: first_frame, last_frame или reference_image. Для видео: reference_video (только Seedance 2.5, 2.0, 2.0 fast и 2.0 mini). Для аудио: reference_audio (только Seedance 2.5, 2.0, 2.0 fast и 2.0 mini).Возможные значения: `first_frame`, `last_frame`, `reference_image`, `reference_video`, `reference_audio`

content[].text

string

Входная текстовая информация для модели. Включает текстовый промпт и необязательные параметры.Текстовый промпт (обязательно): описание видео, которое нужно сгенерировать, с использованием китайских и английских символов.Параметры (необязательно): добавьте —[parameters] после текстового промпта, чтобы управлять характеристиками видео:

  * —resolution (—rs): 480p, 720p, 1080p (по умолчанию: 720p)
  * —ratio (—rt): 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 9:21, adaptive (по умолчанию: 16:9 или adaptive)
  * —duration (—dur): 3-12 секунд (по умолчанию: 5)
  * —framepersecond (—fps): 24 (по умолчанию: 24)
  * —watermark (—wm): true/false (по умолчанию: false)
  * —seed (—seed): -1 до 2^32-1 (по умолчанию: -1)
  * —camerafixed (—cf): true/false (по умолчанию: false)

Пример: “A beautiful landscape —ratio 16:9 —resolution 720p —duration 5”Ограничение на стороне Comfy, а не ограничение BytePlus. BytePlus не публикует ограничение длины текста и принял 40 000 символов при тестировании (2026-09-17). Считаются символы, а не байты, поэтому многобайтовый промпт может занимать в передаче в несколько раз больше. Оно ограничивает только это одно поле, а не запрос: `content` это массив, и весь документ ограничивает лимит тела запроса. Comfy Router (/v2/models/byteplus/{model}) это поверхность, которая его применяет; при прямом вызове v1 /proxy вместо него отвечает собственный валидатор BytePlus. Значение задано намного выше реального трафика, чтобы оно никогда не затрагивало настоящий промпт: увеличьте его, если вызывающей стороне нужно больше.

content[].type

string

обязательно

Тип входного содержимогоВозможные значения: `text`, `image_url`, `video_url`, `audio_url`, `draft_task`

content[].video_url

object

Объект входного видео. Только Seedance 2.5, 2.0, 2.0 fast и 2.0 mini поддерживают видеовход.

content[].video_url.url

string

обязательно

URL видео или Asset ID. URL видео: публичный URL видео (mp4, mov). Asset ID: формат asset://<ASSET_ID>

draft

boolean

по умолчанию:"false"

Только для Seedance 2.5. Генерирует Draft-видео в 480p; разрешение должно быть 480p. Передайте возвращённый идентификатор задачи в элементе содержимого `draft_task`, чтобы отрендерить финальное видео. В этом запросе задаётся разрешение финального видео, включая 4k; если разрешение не указано, финальное видео будет 1080p. Идентификатор задачи Draft остаётся действительным 7 дней.

duration

integer

Длительность видео в секундах. Seedance 2.0, 2.0 fast и 2.0 mini: [4,15] или -1 (авто).Возможные значения: `-1`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`

execution_expires_after

integer

Порог тайм-аута задачи в секундах. По умолчанию 172800 (48 ч). Диапазон: [3600, 259200].Диапазон: от `3600` до `259200`

generate_audio

boolean

по умолчанию:"true"

Поддерживается Seedance 2.5, 2.0, 2.0 fast и 2.0 mini. Включает ли сгенерированное видео аудио, синхронизированное с изображением. true: модель выводит видео с синхронизированным аудио. false: модель выводит видео без звука. На моделях, где это поддерживается, сгенерированная аудиодорожка проверяется провайдером на содержимое отдельно от видео; отказ в этом случае возвращается как `content_policy_violation` и, поскольку аудио отличается при каждом запуске, может проявляться нестабильно для входа, который провайдер в остальном принимает. Если так произошло, отправьте `false`, чтобы получить видео без звука; это помогает только тогда, когда отказанной модальностью было именно аудио, что синхронный ответ Router указывает как `refusal_subject: output_audio` (запрос в очереди пока этого не сообщает). Финальный рендер Seedance 2.5 наследует `generate_audio` от своей задачи Draft, поэтому пересоздайте Draft с `false`.

model

string

ID вызываемой модели. Поддерживаемые модели: seedance-1-0-pro-250528, seedance-1-0-pro-fast-251015, dreamina-seedance-2-0-260128, dreamina-seedance-2-0-fast-260128, dreamina-seedance-2-0-mini и dreamina-seedance-2-5-260628. Прямой вызов v1 к POST /proxy/byteplus/api/v3/contents/generations/tasks ОБЯЗАН его передавать: прокси отклоняет с кодом 400 любое другое значение, а также его отсутствие. Его НЕТ в списке `required` этой схемы, потому что Comfy Router подставляет его из сегмента пути `{model}` в /v2/models/byteplus/{model}, поэтому вызывающий через Router его опускает.

omni_reference_task_type

string

Только Seedance 2.5. Задача, для которой используется референсный медиафайл. Если параметр опущен, используется авто: модель определяет задачу по промпту и референсным медиа, а настройка, противоречащая её трактовке (например, `duration` или `ratio` при том, что она распознала как редактирование), применяется только после начала генерации, которая тарифицируется. reference: Создаёт новое видео заданного `duration` на основе референсных изображений, видео и аудио. edit: Изменяет прикреплённое референсное видео. Результат сохраняет собственную длину и соотношение сторон исходного клипа, поэтому отправьте `duration: -1` и опустите `ratio` (или отправьте `adaptive`). extend: Продолжает референсное видео. Результат содержит только вновь сгенерированный сегмент заданного `duration`; его соотношение сторон следует за клипом. Явное значение проверяется провайдером при отправке (`InvalidParameter.TaskTypeConstraint` / `TaskTypeMismatch`), поэтому значение, не соответствующее запросу, отклоняется до начала генерации и не тарифицируется; для авто такой проверки нет. Эта проверка выполняется только на нативной ветке BytePlus: у альтернативной ветки провайдера (при fallback или выбранной через `model_provider`) нет поля типа задачи, она отбрасывает значение, и этот провайдер сам определяет задачу, как при авто. Об отбрасывании сообщается в `X-Comfy-Router-Dropped-Params`, в ответе синхронного маршрута запуска и в ответе `201` на постановку в очередь. У очереди нет fallback, поэтому до альтернативной ветки она доходит только через `model_provider`.Возможные значения: `reference`, `edit`, `extend`

output_format

string

по умолчанию:"\"mp4\""

Только Seedance 2.5. Формат контейнера выходного видео. mp4: Универсальный контейнер (H.264/AAC, yuv420p) с широкой совместимостью и меньшим размером файла. mov: Профессиональный контейнер (H.264 High 4:4:4 Predictive/PCM, yuv444p) с высокой точностью цвета, подходит для постпродакшена; больший размер файла.Возможные значения: `mp4`, `mov`

ratio

string

Соотношение сторон сгенерированного видео. По умолчанию для Seedance 2.0, 2.0 fast и 2.0 mini: adaptive. Генерация по первому кадру / первому и последнему кадру в Seedance 2.5: результат следует соотношению сторон первого кадра, поэтому принимается только `adaptive` (или отсутствие поля); конкретное соотношение отклоняется с кодом 400 до отправки. Seedance 2.0 принимает конкретное соотношение в этих режимах.Возможные значения: `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `21:9`, `9:21`, `adaptive`

resolution

string

Разрешение видео. По умолчанию для Seedance 2.5, 2.0, 2.0 fast, 2.0 mini и 1.0 lite: 720p. По умолчанию для Seedance 1.0 pro и pro-fast: 1080p. Примечание: Seedance 2.0, 2.0 fast и 2.0 mini не поддерживают 1080p. Seedance 2.5 поддерживает 480p, 720p, 1080p и 4k.Возможные значения: `480p`, `720p`, `1080p`, `4k`

return_last_frame

boolean

по умолчанию:"false"

Возвращать ли изображение последнего кадра сгенерированного видео. true: Возвращает изображение последнего кадра сгенерированного видео. Установив этот параметр в true, вы можете получить изображение последнего кадра, запросив информацию о задаче генерации видео. Изображение последнего кадра имеет формат PNG, его ширина и высота в пикселях совпадают с размерами сгенерированного видео, и оно не содержит водяных знаков. Этот параметр позволяет генерировать несколько последовательных видео: последний кадр предыдущего видео используется как первый кадр следующей задачи генерации видео, что обеспечивает быструю генерацию нескольких последовательных видео. false: Не возвращает изображение последнего кадра сгенерированного видео.

seed

integer

Целое число seed для управления случайностью. Диапазон: [-1, 2^32-1]. Значение -1 использует случайный seed.Диапазон: от `-1` до `4294967295`

service_tier

string

Уровень обслуживания для обработки. Seedance 2.5, 2.0 и 2.0 fast не поддерживают flex (офлайн-вывод).Возможные значения: `default`, `flex`

watermark

boolean

по умолчанию:"false"

Включает ли сгенерированное видео водяной знак.

Создано на основе схемы, которую Router отдаёт по `GET /v2/models/byteplus/dreamina-seedance-2-0-mini/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос достигает провайдера.

### Выходы

content

object

Результат после завершения задачи генерации видео: содержит URL для скачивания выходного видео и, если BytePlus его возвращает, URL для скачивания последнего кадра. И `video_url`, и `last_frame_url` РАЗМЕЩАЮТСЯ ЗАНОВО в хранилище Comfy; все остальные поля здесь принадлежат BytePlus. Допускает null: BytePlus очищает URL через 24 часа после задачи, и документ со статусом succeeded, запрошенный после этого, может содержать `content` отсутствующим или равным null.

content.last_frame_url

string

URL для скачивания последнего кадра сгенерированного видео; возвращается, когда в запросе задан `return_last_frame`. Не определяйте формат изображения по этому URL: BytePlus документирует последний кадр как PNG на стороне запроса, Router размещает заново те байты, которые ему передали, и определяет тип по заголовку Content-Type от upstream или по анализу содержимого, а `image/jpeg` это лишь крайний запасной вариант, когда не сработало ни то, ни другое. Router размещает последний кадр заново в хранилище Comfy и перезаписывает это поле, поэтому обычно это подписанный Comfy URL, действительный до 24 часов: он подписывается на 24 часа при создании и воспроизводится из 23-часовой записи кэша, поэтому более поздний запрос может вернуть URL, которому осталось всего около часа. Когда переразмещение выполнить не удалось, поле сохраняет собственный URL BytePlus, который BytePlus очищает через 24 часа после задачи. В любом случае ссылка истекает, поэтому скачайте кадр, а не сохраняйте URL.

content.output_format

string

Формат контейнера сгенерированного видео (mp4 или mov), когда BytePlus вкладывает его внутрь `content`. Модели Seedance чаще возвращают его как соседнее поле ВЕРХНЕГО УРОВНЯ рядом с `content`: см. поле `output_format` верхнего уровня; Router читает то из двух, которое присутствует.

content.upstream_expires_at

string (date-time)

Время в формате RFC 3339, когда upstream-URL перестают работать: самое раннее время подписи плюс срок действия, который несут сами URL, но не позже `updated_at` задачи плюс 24 часа (задокументированный BytePlus срок жизни URL), если `updated_at` присутствует; иначе `updated_at` задачи плюс 24 часа. Присутствует, только когда присутствует `upstream_video_url` или `upstream_last_frame_url`, и опускается, когда ни один источник не даёт время. Не связано со сроком жизни размещённых заново `video_url` / `last_frame_url`.Формат: `date-time`

content.upstream_last_frame_url

string

Собственный URL BytePlus для скачивания последнего кадра; возвращается байт в байт рядом с размещённым заново `last_frame_url` на тех же условиях, что и `upstream_video_url`: только для рабочих пространств, давших согласие, только для Seedance 2.x, отсутствует, как только BytePlus его очищает, и является bearer-учётными данными до `upstream_expires_at`.

content.upstream_video_url

string

Собственный URL BytePlus для скачивания выходного видео; возвращается байт в байт рядом с размещённым заново `video_url`. Присутствует ТОЛЬКО для задач Seedance 2.x, запрошенных рабочим пространством, которое Comfy одобрил на стороне сервера (параметра запроса нет); отсутствует для всех остальных, включая учётные данные, не относящиеся ни к одному рабочему пространству (например, классический API-ключ без привязки к рабочему пространству), и отсутствует, как только BytePlus очищает свои URL через 24 часа после генерации. Это предварительно подписанный URL объектного хранилища, а значит bearer-учётные данные: любой, у кого он есть, может скачать видео до истечения срока, поэтому обращайтесь с ним как с секретом. Срок истекает в `upstream_expires_at`, а в Seedance 2.5 BytePlus ограничивает его 100 загрузками, одну из которых расходует собственное переразмещение Router.

content.video_url

string

URL для скачивания выходного видео. Router размещает видео заново в хранилище Comfy и перезаписывает это поле, поэтому обычно это подписанный Comfy URL, действительный до 24 часов: он подписывается на 24 часа при создании и воспроизводится из 23-часовой записи кэша, поэтому более поздний запрос может вернуть URL, которому осталось всего около часа. Когда переразмещение выполнить не удалось, поле сохраняет собственный URL BytePlus, который BytePlus очищает через 24 часа после задачи и на некоторых моделях ограничивает 100 загрузками. В любом случае ссылка истекает, поэтому скачайте видео, а не сохраняйте URL.

created_at

integer

Время создания задачи. Значение представляет собой временную метку UNIX в секундах.

duration

number

Длительность сгенерированного видео в секундах. Объявлена как число, а не целое, потому что BytePlus непостоянен в этом: у видео-задач наблюдались целые секунды, а смежные интерфейсы BytePlus сообщают дробные длительности, поэтому клиент не должен предполагать целое значение. Собственное поле BytePlus; возвращается для успешных видео-задач и передаётся без изменений.

error

object

Информация об ошибке. Если задача завершается успешно, возвращается null. Если задача завершается ошибкой, возвращается информация об ошибке.

error.code

string

Код ошибки upstream ModelArk. SensitiveContentDetected, InputTextSensitiveContentDetected, InputImageSensitiveContentDetected, InputVideoSensitiveContentDetected, InputAudioSensitiveContentDetected, OutputTextSensitiveContentDetected, OutputImageSensitiveContentDetected, OutputVideoSensitiveContentDetected и OutputAudioSensitiveContentDetected обозначают отказы по политике содержимого. У семейства может быть причина, отделённая точкой, например InputImageSensitiveContentDetected.PrivacyInformation, OutputVideoSensitiveContentDetected.PolicyViolation или OutputImageSensitiveContentDetected.DeepFake. Это открытая строка, а не перечисление: другие коды описывают ошибки валидации и сбои провайдера. Router распознаёт семейства политик в конвертах ошибок HTTP 400 и в ответах HTTP 200 с неуспешной задачей, не подменяя транспортные сбои.

error.message

string

Сообщение об ошибке

id

string

Идентификатор задачи генерации видео

model

string

Название и версия модели, использованной в задаче

output_format

string

Формат контейнера сгенерированного видео (mp4 или mov), возвращаемый на ВЕРХНЕМ УРОВНЕ рядом с `content`: именно там его возвращает запрос задачи видео Seedance. Собственное поле BytePlus, передаётся без изменений.

resolution

string

Разрешение сгенерированного видео, например `1080p`. Собственное поле BytePlus, возвращается для успешно выполненных задач видео и передаётся без изменений.

seed

integer

Фактически использованное для задачи значение seed. Собственное поле BytePlus, возвращается для успешно выполненных задач видео и передаётся без изменений.Формат: `int64`

status

string

Статус задачиВозможные значения: `queued`, `running`, `cancelled`, `succeeded`, `failed`, `expired`

updated_at

integer

Время последнего обновления задачи. Значение представляет собой временную метку UNIX в секундах.

usage

object

Использование токенов для запроса

usage.completion_tokens

integer

Количество токенов, сгенерированных моделью

usage.total_tokens

integer

Для модели генерации видео количество входных токенов не вычисляется и по умолчанию равно 0. Следовательно, total_tokens = completion_tokens.

## Примеры

### Вход
    
    
    {
      "content": [
        {
          "text": "A red fox trotting through a snowy pine forest",
          "type": "text"
        }
      ],
      "duration": 5,
      "ratio": "16:9",
      "resolution": "720p"
    }
    

### Выход
    
    
    {
      "content": {
        "last_frame_url": "https://example.invalid/byteplus/seedance-1-0-pro-250528/last-frame",
        "video_url": "https://example.invalid/byteplus/seedance-1-0-pro-250528/generated.mp4"
      },
      "created_at": 1767225600,
      "duration": 5,
      "error": null,
      "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
      "model": "dreamina-seedance-2-0-mini-260615",
      "output_format": "mp4",
      "resolution": "1080p",
      "seed": 1234567890123,
      "status": "succeeded",
      "updated_at": 1767225730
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/byteplus/dreamina-seedance-2-0-mini/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/byteplus/dreamina-seedance-2-0-mini/code)

[Dreamina Seedance 2.0 Fast 260128](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/dreamina-seedance-2-0-fast-260128/code)[Dreamina Seedance 2.5 260628](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code)
