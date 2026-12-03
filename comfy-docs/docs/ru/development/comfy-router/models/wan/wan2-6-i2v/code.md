---
url: https://docs.comfy.org/ru/development/comfy-router/models/wan/wan2-6-i2v/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Wan 2.6 I2V \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:04.246734+00:00
---

# Использовать Wan 2.6 I2V с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/wan/wan2-6-i2v/code/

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



Wan

# Использовать Wan 2.6 I2V с Comfy Router

Копировать страницуКопировать страницу

Примеры на Python, TypeScript и cURL для вызова wan/wan2.6-i2v по HTTP через Comfy Router, поля запроса и форма результата

Копировать страницуКопировать страницу

Справочник по API для Wan 2.6 I2V. Wan 2.6 в режиме изображение в видео анимирует статичный первый кадр в разрешении 720P или 1080P и длительностью до 15 секунд. **Вход:** Изображение, Аудио, Текст · **Выход:** Видео + Аудио

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по обычному HTTP. **ID модели:** `wan/wan2.6-i2v` **Эндпоинт:** `POST https://api.comfy.org/v2/models/wan/wan2.6-i2v`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "wan/wan2.6-i2v",
                {
                    "input": {
                        "prompt": "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady",
                        "img_url": "https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png",
                    },
                    "parameters": {
                        "resolution": "720P",
                        "duration": 5,
                    },
                },
            )
    
        print("video:", result["output"]["video_url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    type Result = { output: { video_url: string } };
    const result = await comfy.models.run<Result>("wan/wan2.6-i2v", {
      input: {
        prompt: "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady",
        img_url: "https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png",
      },
      parameters: {
        resolution: "720P",
        duration: 5,
      },
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.output.video_url);
    
    
    
    curl https://api.comfy.org/v2/models/wan/wan2.6-i2v \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"prompt\":\"the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady\",\"img_url\":\"https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png\"}, \"parameters\": {\"resolution\":\"720P\",\"duration\":5}}"
    

Тот же текст запроса, отправленный на `POST https://api.comfy.org/v2/models/wan/wan2.6-i2v/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "wan/wan2.6-i2v",
                {
                    "input": {
                        "prompt": "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady",
                        "img_url": "https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png",
                    },
                    "parameters": {
                        "resolution": "720P",
                        "duration": 5,
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать до завершения запроса, выдерживая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print("video:", result["output"]["video_url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    type Result = { output: { video_url: string } };
    const handle = await comfy.models.submit<Result>("wan/wan2.6-i2v", {
      input: {
        prompt: "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady",
        img_url: "https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png",
      },
      parameters: {
        resolution: "720P",
        duration: 5,
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать до завершения запроса, выдерживая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.output.video_url);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/wan/wan2.6-i2v/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"prompt\":\"the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady\",\"img_url\":\"https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png\"}, \"parameters\": {\"resolution\":\"720P\",\"duration\":5}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/wan/wan2.6-i2v/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/wan/wan2.6-i2v/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Введите основную информацию, например промпт, и т. д.

input.audio_url

string

URL для скачивания аудиофайла. Поддерживаемые форматы: mp3 и wav. Нельзя использовать вместе с reference_video_urls.

input.img_url

string

URL изображения первого кадра или данные в кодировке Base64. Обязательно для моделей wan2.5-i2v-preview и wan2.6-i2v. Варианты happyhorse-1.x i2v НЕ принимают первый кадр здесь: они принимают его как медиаэлемент типа first_frame (см. media ниже), а тело запроса с img_url, которое успешно работает на wan2.6-i2v, отклоняется провайдером на happyhorse-1.0-i2v и happyhorse-1.1-i2v; варианты wan2.7/wan3.0 также принимают свои референсные ассеты в media. Форматы изображений: JPEG, JPG, PNG, BMP, WEBP. Разрешение: 360-2000 пикселей. Размер файла: не более 10MB.

input.media

object[]

Список медиаассетов. Задаёт референсные материалы (изображение, аудио, видео) для генерации видео. Каждый элемент содержит поля type и url. Это поле используется всеми моделями, которые обслуживает данный компонент, а то, какие значения type принимает конкретная модель и передаёт ли она вообще свой ввод изображения или видео здесь, а не в img_url или reference_video_urls, зависит от модели. Поддерживаемые значения type по моделям:

  * wan2.7-i2v: first_frame, last_frame, driving_audio, first_clip. first_frame и last_frame: JPEG/JPG/PNG/BMP/WEBP, 240-8000 пикселей по каждой стороне, соотношение сторон от 1:8 до 8:1, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,… driving_audio (WAV/MP3, 2-30 секунд, не более 15MB) и first_clip (MP4/MOV, 2-10 секунд, 240-4096 пикселей по каждой стороне, не более 100MB): публичный URL HTTP/HTTPS; встроенный data: URL не принимается.
  * wan2.7-r2v: first_frame (необязательно, макс. 1), reference_image, reference_video. Требуется хотя бы один reference_image или reference_video, а суммарно референсных изображений и референсных видео не более 5. first_frame и reference_image: JPEG/JPG/PNG/BMP/WEBP (без альфа-канала), 240-8000 пикселей по каждой стороне, соотношение сторон от 1:8 до 8:1, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,… reference_video: публичный URL HTTP/HTTPS; встроенный data: URL не принимается.
  * wan2.7-videoedit: video (ровно 1, редактируемый клип: MP4/MOV, 2-10 секунд, 240-4096 пикселей по каждой стороне, не более 100MB, публичный URL HTTP/HTTPS; встроенный data: URL не принимается) плюс необязательный набор от 0 до 4 reference_image (JPEG/JPG/PNG/BMP/WEBP, 240-8000 пикселей по каждой стороне, соотношение сторон от 1:8 до 8:1, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,…).
  * wan3.0-video, wan3.0-video-prime: first_frame (макс. 1), last_frame (макс. 1), reference_image (макс. 10), reference_video (макс. 5 клипов, суммарная длительность <= 15s), reference_audio (макс. 5 клипов, суммарная длительность <= 15s), file (макс. 1, нельзя использовать вместе с link), link (макс. 1, нельзя использовать вместе с file). Типы reference_*/file/link и типы first_frame/last_frame взаимно исключают друг друга в одном запросе. Порядок в массиве задаёт порядок референсных ассетов в промпте (Image 1, Video 1, Audio 1, …). first_frame, last_frame и reference_image: JPEG/JPG/PNG/BMP/WEBP, 240-8000 пикселей по каждой стороне, соотношение сторон не более 8:1, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,… reference_video, reference_audio, file и link: публичный URL HTTP/HTTPS; встроенный data: URL не принимается.
  * happyhorse-1.0-i2v, happyhorse-1.1-i2v: только first_frame, ровно 1. Эти варианты принимают первый кадр ЗДЕСЬ, а не в img_url. Не менее 300x300 пикселей, соотношение сторон от 1:2.5 до 2.5:1, JPEG/JPG/PNG/WEBP, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,…
  * happyhorse-1.0-r2v, happyhorse-1.1-r2v: только reference_image, от 1 до 9 штук. Это единственный референсный ввод модели. Наименьшая сторона не менее 400 пикселей, JPEG/JPG/PNG/WEBP, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,… reference_video не является типом ввода для этой операции.
  * happyhorse-1.0-video-edit: video (ровно 1, редактируемый клип: MP4/MOV, 3-60 секунд, длинная сторона не более 4096 пикселей, короткая сторона не менее 360 пикселей, соотношение сторон от 1:2.5 до 2.5:1, не более 100MB, публичный URL HTTP/HTTPS; встроенный data: URL не принимается) плюс необязательный набор от 0 до 5 reference_image (JPEG/JPG/PNG/WEBP, не менее 300x300 пикселей, соотношение сторон от 1:2.5 до 2.5:1, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,…).
  * happyhorse-1.0-t2v, happyhorse-1.1-t2v, wan2.7-t2v, wan2.6-t2v, wan2.5-t2v-preview: операции текст в видео. В документации партнёра для них не описан медиавход, поэтому оставьте это поле незаданным.
  * wan2.5-i2v-preview, wan2.6-i2v, wan2.6-r2v: для этих вариантов компонент не перечисляет никакого набора медиатипов. wan2.5-i2v-preview и wan2.6-i2v принимают первый кадр в img_url; wan2.6-r2v принимает референсные клипы в reference_video_urls. Приведённые выше ограничения по моделям являются ограничениями партнёра, а не этой схемы: для media не объявлены minItems/maxItems, поскольку допустимые типы и их лимиты различаются по моделям. Принятие схемой не означает принятия провайдером. И наоборот: указанные выше для каждого ассета значения «не более 20MB» (потолок для входов-изображений, единственных входов, которые можно передавать встроенно) являются потолком партнёра для ассета, который к нему в итоге попадает, и они действуют в указанном виде, когда ассет задан публичным URL, поскольку эти байты никогда не проходят через Comfy. Встроенный URL вида data:{MIME_type};base64,… проходит через Comfy и тоже встречает транспортный потолок: тело POST-запроса в Comfy Router ограничено 100 MiB в сумме, и при превышении возвращается 413, а base64 увеличивает полезную нагрузку примерно в 4/3 раза, поэтому один встроенный ассет размером примерно выше 75 MB отклоняется ещё до того, как начинают действовать какие-либо из правил партнёра. При таком размере один ассет при собственном20MB потолок спокойно вмещает inline-данные, поэтому для одного актива ограничивающим становится правило партнёра: транспортный потолок начинает действовать, когда активов несколько, так как лимит Router в 100 MiB ограничивает ВЕСЬ запрос, а не каждый элемент. Всё, что близко к этим потолкам, отправляйте в виде публичного URL.



input.media[].type

string

обязательно

Тип медиафайлаВозможные значения: `first_frame`, `last_frame`, `driving_audio`, `first_clip`, `reference_image`, `reference_video`, `reference_audio`, `video`, `file`, `link`

input.media[].url

string

обязательно

URL медиафайла: публичный HTTP/HTTPS URL или, ровно для тех ВХОДОВ ИЗОБРАЖЕНИЙ, которые перечислены в описании `media` выше для каждой модели: first_frame и last_frame на wan2.7-i2v; first_frame и reference_image на wan2.7-r2v; reference_image на wan2.7-videoedit; first_frame, last_frame и reference_image на wan3.0-video и wan3.0-video-prime; first_frame на happyhorse-1.0-i2v и happyhorse-1.1-i2v; reference_image на happyhorse-1.0-r2v и happyhorse-1.1-r2v; и reference_image на happyhorse-1.0-video-edit, inline-URL `data:{MIME_type};base64,...`. Ни один вход видео, аудио, файла или ссылки ни в одной из этих моделей не принимает inline data: URL. Временный URL `oss://dashscope-instant` из собственного сервиса загрузки партнёра или (на wan2.7-videoedit) asset_id из Asset Center разрешается только в том аккаунте Alibaba Cloud, который его загрузил; Comfy вызывает модель своим собственным ключом и не предоставляет маршрут загрузки, поэтому собственный URL oss:// или asset_id вызывающей стороны не является поддерживаемым входом. Это поле не проверяет схему URL, поэтому такое значение передаётся партнёру как есть, а не отклоняется здесь. См. описание `media` для ограничений по размеру и пикселям для каждой модели, а также для лимита Router в 100 MiB на тело запроса, который ограничивает inline-полезную нагрузку в совокупности.

input.negative_prompt

string

Слова обратного промпта описывают содержимое, которое вы не хотите видеть на экране видео. После 500 символов модель wan обрезает их, а не отклоняет. Они учитываются в том же бюджете входа, что и промпт.

input.prompt

string

Текст промпта. Поддерживаются китайский и английский. После собственной документированной длины модель wan2.x обрезает промпт, а не отклоняет его: 1 500 символов для wan2.5 и wan2.6 и 5 000 для wan2.7. wan3.0-video и wan3.0-video-prime принимают не более 20 000 символов. Провайдер отклоняет запрос, в котором prompt и negative_prompt вместе длиннее примерно 60 850 байт текста UTF-8 (около 20 000 китайских символов), отвечая InvalidParameter `Range of input length should be [1, 61440]`. Для wan2.6-r2v с несколькими референсными видео используйте ‘character1’, ‘character2’ и т.д., чтобы ссылаться на субъекты в порядке референсных видео. Пример: «Character1 поёт у дороги, Character2 танцует рядом» Для режима reference у wan3.0-video используйте ‘Image 1’, ‘Video 1’, ‘Audio 1’ и т.д., чтобы ссылаться на медиафайлы в соответствующем порядке внутри массива media.

input.reference_video_urls

string[]

URL референсных видео только для модели wan2.6-r2v. Массив из 1-3 URL видео. Ограничения на вход:

  * Формат: mp4, mov
  * Количество: 1-3 видео
  * Длительность одного видео: 2-30 секунд
  * Размер одного файла: не более 30MB
  * Нельзя использовать вместе с audio_url Длительность референса: одно видео максимум 5s, два видео максимум 2.5s каждое, три видео пропорционально меньше. Выставление счетов: на основе фактически использованной длительности референса.



input.template

string

Название шаблона видеоэффекта. Необязательно. Сейчас поддерживаются: squish, flying, carousel. При использовании параметр prompt игнорируется.

model

string

ID вызываемой модели. НЕ ограничен на этом компоненте: Comfy Router заполняет его из сегмента пути `{model}` запроса `POST /v2/models/wan/{model}`, поэтому вызывающая сторона Router его опускает. Прямой вызов v1 на `POST /proxy/wan/api/v1/services/aigc/video-generation/video-synthesis` ОБЯЗАН его передавать, а перечисление допустимых написаний находится в собственном компоненте этой операции, `WanVideoGenerationRequest`.

parameters

object

Параметры обработки видео

parameters.audio

boolean

по умолчанию:"true"

Добавлять ли аудио к видео. Поддерживается только для wan3.0-video и wan3.0-video-prime; для остальных моделей wan провайдер такой переключатель не документирует.

parameters.audio_setting

string

по умолчанию:"\"auto\""

Настройка аудио видео для модели wan2.7-videoedit.

  * auto (по умолчанию): модель разумно определяет на основе содержимого промпта
  * origin: принудительно сохранить оригинальное аудио из входного видео Возможные значения: `auto`, `origin`



parameters.duration

integer

по умолчанию:"5"

Длительность сгенерированного видео в секундах:

  * модели wan2.5: 5 или 10 секунд
  * wan2.6-t2v, wan2.6-i2v: 5, 10 или 15 секунд
  * wan2.6-r2v: только 5 или 10 секунд (без поддержки 15s)
  * wan2.7-i2v, wan2.7-t2v: целое число в [2, 15]
  * wan2.7-r2v, wan2.7-videoedit: целое число в [2, 10]
  * wan3.0-video: целое число в [2, 30] без видео на входе; с видео на входе суммарная длительность входного видео + длительность выходного видео не должна превышать 30 секунд; -1 включает режим умной длительности, когда модель выбирает подходящую длительность Этот прокси возвращает 400 для длительности вне [-1, 30]. Диапазон: от `-1` до `30`



parameters.prompt_extend

boolean

по умолчанию:"true"

Включено ли интеллектуальное переписывание промпта. По умолчанию true

parameters.ratio

string

Соотношение сторон сгенерированного видео. Только для моделей wan2.7 и wan3.0. Для моделей wan2.7, если не указано, значение по умолчанию основано на уровне разрешения. Для wan3.0-video значение adaptive (по умолчанию) автоматически рекомендует подходящее соотношение сторон на основе пропорций входного медиафайла и замысла.Возможные значения: `adaptive`, `16:9`, `9:16`, `1:1`, `4:3`, `3:4`

parameters.resolution

string

Уровень разрешения. Поддерживаемые значения зависят от модели:

  * wan2.5-i2v-preview: 480P, 720P, 1080P
  * модели wan2.6 (t2v, i2v, r2v): только 720P, 1080P (480P не поддерживается)
  * модели wan2.7 (i2v, t2v, r2v, videoedit): 720P, 1080P (по умолчанию 1080P)
  * wan3.0-video, wan3.0-video-prime: 480P, 720P, 1080P (по умолчанию у провайдера 1080P)
  * happyhorse-1.0-* (t2v, i2v, r2v, video-edit): 720P, 1080P
  * happyhorse-1.1-* (t2v, i2v, r2v): 480P, 720P, 1080P Этот прокси отклоняет запросы на генерацию видео, в которых не указаны ни resolution, ни size, поскольку уровень разрешения определяет тариф выставления счетов. Перед проверкой он переводит resolution в верхний регистр и передаёт значение в верхнем регистре, возвращает 400 для значения вне этого перечисления и возвращает 400 для 480P (независимо от того, передан ли он как resolution или как size 480P) для моделей wan2.6, wan2.7 и happyhorse-1.0, перечисленных выше как не поддерживающие 480P. Возможные значения: `480P`, `720P`, `1080P`



parameters.seed

integer

Зерно случайного числа, используется для управления случайностью сгенерированного моделью содержимогоДиапазон: от `0` до `2147483647`

parameters.shot_type

string

по умолчанию:"\"single\""

Интеллектуальное управление несколькими ракурсами. Активно только при включённом prompt_extend. Для моделей wan2.6 и wan2.7-r2v.

  * single: видео с одним планом (по умолчанию)
  * multi: видео с несколькими планами Возможные значения: `multi`, `single`



parameters.size

string

Разрешение видео в формате ширина _высота. Поддерживаемые разрешения зависят от модели: Для wan2.5 T2V: размеры 480P (480_ 832, 832 _480, 624_ 624), 720P, 1080P Для wan2.6 T2V/R2V (без 480P): 720P: 1280 _720, 720_ 1280, 960 _960, 1088_ 832, 832 _1088 1080P: 1920_ 1080, 1080 _1920, 1440_ 1440, 1632 _1248, 1248_ 1632 Если переданы и size, и resolution, то тариф для выставления счетов выбирает size, а resolution всё равно должен быть значением, которое этот прокси принимает для модели. Size 480P возвращает 400 на каждой модели, которая в описании resolution указана как не поддерживающая 480P.

parameters.watermark

boolean

по умолчанию:"false"

Добавлять ли логотип водяного знака; водяной знак располагается в правом нижнем углу

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/wan/wan2.6-i2v/openapi.json`, того же документа, по которому он проверяет вызов перед тем, как запрос доходит до провайдера.

### Выходы

output

object

обязательно

output.actual_prompt

string

Фактический промпт после интеллектуального переписывания (для задач с видео)

output.check_audio

string

URL аудио для задач I2V с генерацией аудио

output.code

string

Код ошибки для неудачного запроса (не возвращается, если запрос успешен)

output.end_time

string

Время завершения задачи

output.message

string

Подробная информация о неудачном запросе (не возвращается, если запрос успешен)

output.orig_prompt

string

Оригинальный входной промпт (для задач с видео)

output.results

object[]

Список результатов задач для задач генерации изображений

output.results[].actual_prompt

string

Фактический промпт после интеллектуального переписывания (если включено)

output.results[].code

string

Код ошибки изображения (возвращается, когда часть задач завершилась с ошибкой)

output.results[].message

string

Информация об ошибке изображения (возвращается, когда часть задач завершилась с ошибкой)

output.results[].orig_prompt

string

Оригинальный входной промпт

output.results[].url

string

URL-адрес сгенерированного изображения

output.scheduled_time

string

Время выполнения задачи

output.submit_time

string

Время отправки задачи

output.task_id

string

обязательно

ID задачи

output.task_metrics

object

Статистика результатов задач для задач генерации изображений

output.task_metrics.FAILED

integer

Количество задач с ошибкой

output.task_metrics.SUCCEEDED

integer

Количество успешных задач

output.task_metrics.TOTAL

integer

Общее количество задач

output.task_status

string

обязательно

Статус задачиВозможные значения: `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELED`, `UNKNOWN`

output.video_url

string

URL видео для завершённых задач генерации видео. Срок действия ссылки: 24 часа

request_id

string

обязательно

Уникальный идентификатор запроса

usage

object

Статистика выходной информации. Учитываются только успешные результаты

usage.SR

integer

Уровень разрешения видео (задачи I2V и wan3.0-video)

usage.duration

number

Длительность сгенерированного видео в секундах (задачи I2V и wan3.0-video)

usage.fps

integer

Частота кадров сгенерированного видео (задачи wan3.0-video)

usage.image_count

integer

Количество сгенерированных изображений (задачи T2I и I2I)

usage.input_video_duration

number

Длительность входного видео в секундах, 0.0 при отсутствии входного видео (задачи wan3.0-video)

usage.output_video_duration

number

Длительность выходного видео в секундах (задачи wan3.0-video)

usage.ratio

string

Соотношение сторон сгенерированного видео, например 16:9 (задачи wan3.0-video)

usage.size

string

Разрешение изображения (задачи T2I и I2I)

usage.video_count

integer

Количество сгенерированных видео (задачи T2V)

usage.video_duration

number

Длительность сгенерированного видео в секундах (задачи T2V)

usage.video_ratio

string

Соотношение разрешения видео (задачи T2V)

code

string

Код ошибки для неудачного запроса, указывается в КОРНЕ обёртки, а не в `output` (не возвращается, если запрос успешен).

message

string

Подробная информация о неудачном запросе, указывается в КОРНЕ обёртки, а не в `output` (не возвращается, если запрос успешен). Проверьте её, прежде чем обращаться к `output.message`.

## Примеры

### Входы
    
    
    {
      "input": {
        "prompt": "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady",
        "img_url": "https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png"
      },
      "parameters": {
        "resolution": "720P",
        "duration": 5
      }
    }
    

### Выходы
    
    
    {
      "output": {
        "task_id": "0385dc79-5ff8-4d82-bcb6-7c1a9f2e4d60",
        "task_status": "SUCCEEDED",
        "submit_time": "2027-01-01T00:00:00.000Z",
        "scheduled_time": "2027-01-01T00:00:01.000Z",
        "end_time": "2027-01-01T00:01:04.000Z",
        "orig_prompt": "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady",
        "actual_prompt": "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady, smooth studio lighting, subtle camera push in",
        "video_url": "https://.../generated.mp4"
      },
      "request_id": "7574ee8f-38a3-4b1e-9280-11c33ab46e51",
      "usage": {
        "SR": 720,
        "duration": 5
      }
    }
    

Ссылка на видео действительна в течение 24 часов. Скачайте видео вовремя, если хотите его сохранить.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/wan/wan2-6-i2v/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/wan/wan2-6-i2v/code)

[Wan 2.5 T2V Preview](https://docs.comfy.org/ru/development/comfy-router/models/wan/wan2-5-t2v-preview/code)[Wan 2.6 R2V](https://docs.comfy.org/ru/development/comfy-router/models/wan/wan2-6-r2v/code)
