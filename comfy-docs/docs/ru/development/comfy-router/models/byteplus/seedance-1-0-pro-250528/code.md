---
url: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedance-1-0-pro-250528/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Seedance 1.0 Pro 250528 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:36.259439+00:00
---

# Использовать Seedance 1.0 Pro 250528 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedance-1-0-pro-250528/code/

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



BytePlus

# Использовать Seedance 1.0 Pro 250528 с Comfy Router

Копировать страницуКопировать страницу

Вызов byteplus/seedance-1-0-pro-250528 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `byteplus/seedance-1-0-pro-250528`, предоставляемый Comfy Router от BytePlus. **Вход:** текст, изображение · **Выход:** видео

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL представляет собой тот же вызов напрямую по HTTP. **ID модели:** `byteplus/seedance-1-0-pro-250528` **Эндпоинт:** `POST https://api.comfy.org/v2/models/byteplus/seedance-1-0-pro-250528`

  * Дождаться результата

  * Поставить в очередь и забрать результат позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "byteplus/seedance-1-0-pro-250528",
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
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("byteplus/seedance-1-0-pro-250528", {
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
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/seedance-1-0-pro-250528 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A red fox trotting through a snowy pine forest\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"720p\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/byteplus/seedance-1-0-pro-250528/requests`. Router отвечает `201` с `request_id` сразу после того, как запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает работу со статусом, отменой и получением результата.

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
                "byteplus/seedance-1-0-pro-250528",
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
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("byteplus/seedance-1-0-pro-250528", {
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
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // То же значение, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/seedance-1-0-pro-250528/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A red fox trotting through a snowy pine forest\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"720p\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/seedance-1-0-pro-250528/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/byteplus/seedance-1-0-pro-250528/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

callback_url

string (uri)

Игнорируется. Принимается для совместимости с форматом запроса BytePlus, но удаляется до отправки задачи, поэтому обратный вызов никогда не отправляется; вместо этого опрашивайте маршрут статуса задачи для получения результата.Формат: `uri`

content

object[]

обязательно

Входное содержимое, по которому модель генерирует видео

content[].audio_url

object

Объект входного аудио. Только Seedance 2.5, 2.0, 2.0 fast и 2.0 mini поддерживают аудиовход. Seedance 2.0, 2.0 fast и 2.0 mini не могут использовать только аудио: они должны включать как минимум 1 изображение или видео; Seedance 2.5 поддерживает ввод только аудио.

content[].audio_url.url

string

обязательно

URL аудио, кодировка Base64 или Asset ID. URL аудио: публичный URL аудиофайла (wav, mp3). Base64: формат data:audio/<format>;base64,<content> Asset ID: формат asset://<ASSET_ID>

content[].draft_task

object

Только для Seedance 2.5. Задача Draft, которую нужно отрендерить как итоговое видео. Она должна быть единственным элементом содержимого. Итоговое видео повторно использует промпт, входные ресурсы, длительность, соотношение, seed, generate_audio и omni_reference_task_type задачи Draft; не отправляйте их снова. Задайте разрешение в этом запросе для выходного уровня итогового видео, включая 4k; если оно не указано, итоговое видео будет 1080p.

content[].draft_task.id

string

обязательно

ID задачи, возвращённый при создании видео Draft с параметром `draft`, равным true.

content[].image_url

object

content[].image_url.url

string

обязательно

Содержимое изображения для генерации изображение в видео (когда type равен “image_url”) URL изображения: убедитесь, что URL изображения доступен. Содержимое в кодировке Base64: формат должен быть data:image/<format>;base64,<content> Asset ID: формат asset://<ASSET_ID>

content[].role

string

Роль/положение элемента содержимого. Для изображений: first_frame, last_frame или reference_image. Для видео: reference_video (только Seedance 2.5, 2.0, 2.0 fast и 2.0 mini). Для аудио: reference_audio (только Seedance 2.5, 2.0, 2.0 fast и 2.0 mini).Возможные значения: `first_frame`, `last_frame`, `reference_image`, `reference_video`, `reference_audio`

content[].text

string

Входная текстовая информация для модели. Включает текстовый промпт и необязательные параметры.Текстовый промпт (обязательно): описание видео, которое нужно сгенерировать, на китайских и английских символах.Параметры (необязательно): добавьте —[parameters] после текстового промпта, чтобы управлять параметрами видео:

  * —resolution (—rs): 480p, 720p, 1080p (по умолчанию: 720p)
  * —ratio (—rt): 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 9:21, adaptive (по умолчанию: 16:9 или adaptive)
  * —duration (—dur): 3-12 секунд (по умолчанию: 5)
  * —framepersecond (—fps): 24 (по умолчанию: 24)
  * —watermark (—wm): true/false (по умолчанию: false)
  * —seed (—seed): от -1 до 2^32-1 (по умолчанию: -1)
  * —camerafixed (—cf): true/false (по умолчанию: false)

Пример: “A beautiful landscape —ratio 16:9 —resolution 720p —duration 5”Ограничение на стороне Comfy, а не ограничение BytePlus. BytePlus не публикует лимит длины текста и в тестах принимал 40 000 символов (2026-09-17). Оно считает символы, а не байты, поэтому многобайтовый промпт может быть в несколько раз больше при передаче. Оно ограничивает только это поле, а не запрос: `content` — это массив, и именно лимит тела запроса ограничивает весь документ. Comfy Router (/v2/models/byteplus/{model}) — та поверхность, которая его применяет; при прямом вызове v1 /proxy вместо этого отвечает собственный валидатор BytePlus. Значение задано намного выше реального трафика, чтобы оно никогда не влияло на настоящий промпт: увеличьте его, если вызывающей стороне нужно больше.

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

Только для Seedance 2.5. Генерирует черновое видео 480p; разрешение должно быть 480p. Передайте возвращённый ID задачи в элементе содержимого `draft_task`, чтобы отрендерить итоговое видео. В этом запросе задаётся разрешение итогового видео, включая 4k; если разрешение не указано, итоговое видео будет 1080p. ID задачи Draft остаётся действительным 7 дней.

duration

integer

Длительность видео в секундах. Seedance 1.0 pro и 1.0 pro fast: [2,12].Возможные значения: `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`

execution_expires_after

integer

Порог тайм-аута задачи в секундах. По умолчанию 172800 (48 ч). Диапазон: [3600, 259200].Диапазон: от `3600` до `259200`

generate_audio

boolean

по умолчанию:"true"

Поддерживается Seedance 2.5, 2.0, 2.0 fast и 2.0 mini. Включает ли сгенерированное видео аудио, синхронизированное с изображением. true: модель выводит видео с синхронизированным аудио. false: модель выводит видео без звука. На моделях, где это поддерживается, сгенерированную звуковую дорожку провайдер проверяет на соответствие контенту отдельно от видео; отказ в этом случае возвращается как `content_policy_violation` и, поскольку звук при каждом запуске разный, может быть непостоянным для входа, который провайдер в остальном принимает. Если так произошло, отправьте `false` для видео без звука; это помогает только тогда, когда отказанной модальностью был именно звук, что синхронный ответ Router показывает как `refusal_subject: output_audio` (в поставленном в очередь запросе он пока не определяется). Финальный рендер Seedance 2.5 наследует `generate_audio` от своей задачи Draft, поэтому создайте Draft заново с `false`.

model

string

Идентификатор модели, которую нужно вызвать. Поддерживаемые модели: seedance-1-0-pro-250528, seedance-1-0-pro-fast-251015, dreamina-seedance-2-0-260128, dreamina-seedance-2-0-fast-260128, dreamina-seedance-2-0-mini и dreamina-seedance-2-5-260628. Прямой вызов v1 `POST /proxy/byteplus/api/v3/contents/generations/tasks` ОБЯЗАН его передавать: прокси отклоняет любое другое значение, как и его отсутствие, с кодом 400. Его НЕТ в списке `required` этой схемы, потому что Comfy Router заполняет его из сегмента пути `{model}` в `/v2/models/byteplus/\{model}`, поэтому вызывающий Router его не передаёт.

omni_reference_task_type

string

Только для Seedance 2.5. Задача, для которой используется референсное медиа. Если поле не указано, подразумевается auto: модель определяет задачу по промпту и референсному медиа, а настройка, противоречащая её трактовке (например, `duration` или `ratio` при том, что она распознала редактирование), применяется только после начала генерации, которая тарифицируется. reference: Создаёт новое видео запрошенной `duration` на основе референсных изображений, видео и аудио. edit: Изменяет прикреплённое референсное видео. Выходные данные сохраняют собственную длину и соотношение сторон исходного клипа, поэтому отправьте `duration: -1` и опустите `ratio` (или отправьте `adaptive`). extend: Продолжает референсное видео. Выходные данные содержат только вновь сгенерированный сегмент запрошенной `duration`; соотношение сторон следует за клипом. Явное значение проверяется провайдером при отправке (`InvalidParameter.TaskTypeConstraint` / `TaskTypeMismatch`), поэтому значение, не подходящее к запросу, отклоняется до начала генерации и не тарифицируется; у auto такой проверки нет. Эта проверка выполняется только на нативном узле BytePlus: у альтернативного узла провайдера (при fallback или выбранного через `model_provider`) нет поля типа задачи, он отбрасывает значение, и этот провайдер определяет задачу сам, как при auto. Об отбрасывании сообщается в `X-Comfy-Router-Dropped-Params`, в ответе синхронного маршрута запуска и в `201` постановки в очередь. У маршрута с очередью нет fallback, поэтому он попадает на альтернативный узел только через `model_provider`.Возможные значения: `reference`, `edit`, `extend`

output_format

string

по умолчанию:"\"mp4\""

Только для Seedance 2.5. Формат контейнера выходного видео. mp4: Универсальный контейнер (H.264/AAC, yuv420p) с широкой совместимостью и меньшим размером файла. mov: Профессиональный контейнер (H.264 High 4:4:4 Predictive/PCM, yuv444p) с высокой точностью цвета, подходит для постпродакшена; больший размер файла.Возможные значения: `mp4`, `mov`

ratio

string

Соотношение сторон сгенерированного видео. По умолчанию для Seedance 2.0, 2.0 fast и 2.0 mini: adaptive. Генерация по первому кадру / первому и последнему кадру в Seedance 2.5: выходные данные следуют соотношению сторон первого кадра, поэтому принимается только `adaptive` (или отсутствие поля); конкретное соотношение отклоняется с кодом 400 до отправки. Seedance 2.0 принимает конкретное соотношение в этих режимах.Возможные значения: `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `21:9`, `9:21`, `adaptive`

resolution

string

Разрешение видео. По умолчанию для Seedance 2.5, 2.0, 2.0 fast и 2.0 mini, 1.0 lite: 720p. По умолчанию для Seedance 1.0 pro и pro-fast: 1080p. Примечание: Seedance 2.0, 2.0 fast и 2.0 mini не поддерживают 1080p. Seedance 2.5 поддерживает 480p, 720p, 1080p и 4k.Возможные значения: `480p`, `720p`, `1080p`, `4k`

return_last_frame

boolean

по умолчанию:"false"

Возвращать ли изображение последнего кадра сгенерированного видео. true: Возвращает изображение последнего кадра сгенерированного видео. Установив этот параметр в true, вы можете получить изображение последнего кадра, запросив сведения о задаче генерации видео. Изображение последнего кадра имеет формат PNG, его ширина и высота в пикселях совпадают с размерами сгенерированного видео, и оно не содержит водяных знаков. Использование этого параметра позволяет генерировать несколько последовательных видео: последний кадр предыдущего сгенерированного видео используется как первый кадр следующей задачи генерации видео, что позволяет быстро создавать несколько последовательных видео. false: Не возвращает изображение последнего кадра сгенерированного видео.

seed

integer

Целое значение seed для управления случайностью. Диапазон: [-1, 2^32-1]. Значение -1 использует случайный seed.Диапазон: от `-1` до `4294967295`

service_tier

string

Уровень обслуживания для обработки. Seedance 2.5, 2.0 и 2.0 fast не поддерживают flex (офлайн-вывод).Возможные значения: `default`, `flex`

watermark

boolean

по умолчанию:"false"

Включает ли сгенерированное видео водяной знак.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/byteplus/seedance-1-0-pro-250528/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

content

object

Результат после завершения задачи генерации видео: содержит URL для скачивания выходного видео и, если BytePlus его возвращает, URL для скачивания последнего кадра. И `video_url`, и `last_frame_url` ПЕРЕЗАЛИТЫ в хранилище Comfy; все остальные поля здесь принадлежат BytePlus. Может быть null: BytePlus очищает URL через 24 часа после задачи, и документ об успешной задаче, запрошенный после этого, может содержать `content` отсутствующим или равным null.

content.last_frame_url

string

URL для скачивания последнего кадра сгенерированного видео; возвращается, когда в запросе задан `return_last_frame`. Не выводите формат изображения из этого URL: BytePlus на стороне запроса документирует последний кадр как PNG, Router перезаливает те байты, которые ему отдали, и определяет их тип по Content-Type от апстрима или по содержимому, а `image/jpeg` \- лишь крайний fallback, когда не сработало ни то, ни другое. Router перезаливает последний кадр в хранилище Comfy и переписывает это поле, поэтому обычно это подписанный Comfy URL, действительный до 24 часов: он подписывается на 24 часа при создании и воспроизводится из 23-часового мемо, так что более поздний запрос может вернуть URL, которому остался всего час. Если перезалив выполнить не удалось, поле сохраняет собственный URL BytePlus, который BytePlus очищает через 24 часа после задачи. В любом случае ссылка истекает, поэтому скачайте кадр, а не сохраняйте URL.

content.output_format

string

Формат контейнера сгенерированного видео (mp4 или mov), когда BytePlus вкладывает его внутрь `content`. Модели Seedance чаще возвращают его как поле верхнего уровня, соседнее с `content`, см. поле `output_format` верхнего уровня; Router читает то из двух, которое присутствует.

content.upstream_expires_at

string (date-time)

Время в RFC 3339, когда апстрим-URL перестают работать: самое раннее время подписи плюс срок действия, указанный в самих URL, но не позже `updated_at` задачи плюс 24 часа (задокументированный BytePlus срок жизни URL), когда `updated_at` присутствует; иначе `updated_at` задачи плюс 24 часа. Присутствует только когда присутствует `upstream_video_url` или `upstream_last_frame_url`, и опускается, когда ни один источник не даёт времени. Не связано со сроком жизни перезалитых `video_url` / `last_frame_url`.Формат: `date-time`

content.upstream_last_frame_url

string

Собственный URL BytePlus для скачивания последнего кадра, возвращаемый байт в байт рядом с перезалитым `last_frame_url` на тех же условиях, что и `upstream_video_url`: только для рабочих пространств с включённой опцией, только для Seedance 2.x, отсутствует, как только BytePlus его очищает, и является bearer-учётными данными до `upstream_expires_at`.

content.upstream_video_url

string

Собственный URL BytePlus для скачивания выходного видео, возвращаемый байт в байт рядом с перезалитым `video_url`. Присутствует ТОЛЬКО для задач Seedance 2.x, запрошенных рабочим пространством, которое Comfy включил на стороне сервера (параметра запроса нет); отсутствует для всех остальных, включая учётные данные, не соответствующие ни одному рабочему пространству (например, классический API-ключ, не привязанный к рабочему пространству), и отсутствует, как только BytePlus очищает свои URL через 24 часа после генерации. Это presigned URL объектного хранилища, а значит bearer-учётные данные: любой, у кого он есть, может скачать видео до истечения срока, поэтому обращайтесь с ним как с секретом. Он истекает в `upstream_expires_at`, а в Seedance 2.5 BytePlus ограничивает его 100 загрузками, одну из которых расходует собственный перезалив Router.

content.video_url

string

URL для скачивания выходного видео. Router перезаливает видео в хранилище Comfy и переписывает это поле, поэтому обычно это подписанный Comfy URL, действительный до 24 часов: он подписывается на 24 часа при создании и воспроизводится из 23-часового мемо, так что более поздний запрос может вернуть URL, которому остался всего час. Если перезалив выполнить не удалось, поле сохраняет собственный URL BytePlus, который BytePlus очищает через 24 часа после задачи и ограничивает 100 загрузками на некоторых моделях. В любом случае ссылка истекает, поэтому скачайте видео, а не сохраняйте URL.

created_at

integer

Время создания задачи. Значение - UNIX-временная метка в секундах.

duration

number

Длительность сгенерированного видео в секундах. Объявлена как число, а не целое, потому что BytePlus непостоянен в этом: задачи с видео возвращали целые секунды, а другие интерфейсы BytePlus сообщают дробные длительности, поэтому клиент не должен предполагать целое значение. Собственное поле BytePlus, возвращается для успешных задач с видео и передаётся без изменений.

error

object

Информация об ошибке. Если задача завершилась успешно, возвращается null. Если задача завершилась с ошибкой, возвращается информация об ошибке.

error.code

string

Код ошибки апстрима ModelArk. SensitiveContentDetected, InputTextSensitiveContentDetected, InputImageSensitiveContentDetected, InputVideoSensitiveContentDetected, InputAudioSensitiveContentDetected, OutputTextSensitiveContentDetected, OutputImageSensitiveContentDetected, OutputVideoSensitiveContentDetected и OutputAudioSensitiveContentDetected обозначают отказы по политике содержимого. У семейства может быть причина, отделённая точкой, например InputImageSensitiveContentDetected.PrivacyInformation, OutputVideoSensitiveContentDetected.PolicyViolation или OutputImageSensitiveContentDetected.DeepFake. Это открытая строка, а не enum: другие коды описывают ошибки валидации и сбои провайдера. Router распознаёт семейства политик в конвертах ошибок HTTP 400 и в ответах HTTP 200 с неуспешной задачей, не переопределяя транспортные сбои.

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

Формат контейнера сгенерированного видео (mp4 или mov). Возвращается на ВЕРХНЕМ УРОВНЕ, как соседнее поле `content`: именно там его возвращает запрос задачи видео Seedance. Собственное поле BytePlus, передаётся без изменений.

resolution

string

Разрешение сгенерированного видео, например `1080p`. Собственное поле BytePlus: возвращается для успешно выполненных задач видео и передаётся без изменений.

seed

integer

Фактически использованное в задаче зерно генерации. Собственное поле BytePlus: возвращается для успешно выполненных задач видео и передаётся без изменений.Формат: `int64`

status

string

Состояние задачиВозможные значения: `queued`, `running`, `cancelled`, `succeeded`, `failed`, `expired`

updated_at

integer

Время последнего обновления задачи. Значение представляет собой метку времени UNIX в секундах.

usage

object

Использование токенов для запроса

usage.completion_tokens

integer

Количество токенов, сгенерированных моделью

usage.total_tokens

integer

Для модели генерации видео количество входных токенов не вычисляется и по умолчанию равно 0. Поэтому total_tokens = completion_tokens.

## Примеры

### Входы
    
    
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
    

### Выходы
    
    
    {
      "content": {
        "last_frame_url": "https://example.invalid/byteplus/seedance-1-0-pro-250528/last-frame",
        "video_url": "https://example.invalid/byteplus/seedance-1-0-pro-250528/generated.mp4"
      },
      "created_at": 1767225600,
      "duration": 5,
      "error": null,
      "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
      "model": "seedance-1-0-pro-250528",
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/byteplus/seedance-1-0-pro-250528/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/byteplus/seedance-1-0-pro-250528/code)

[Seed Audio 1.5 261128](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code)[Seedance 1.0 Pro Fast 251015](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedance-1-0-pro-fast-251015/code)
