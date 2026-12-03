---
url: https://docs.comfy.org/ru/development/comfy-router/models/wan/happyhorse-1-0-t2v/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c HappyHorse 1.0 T2V \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:03.886341+00:00
---

# Использовать HappyHorse 1.0 T2V с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/wan/happyhorse-1-0-t2v/code/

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

# Использовать HappyHorse 1.0 T2V с Comfy Router

Копировать страницуКопировать страницу

Сниппеты Python, TypeScript и cURL для вызова wan/happyhorse-1.0-t2v по HTTP через Comfy Router, поля запроса и форма результата

Копировать страницуКопировать страницу

Справочник по API для HappyHorse 1.0 T2V. Модель HappyHorse 1.0 в режиме текст в видео создаёт короткое видео с синхронизированным аудио на основе одного промпта. **Вход:** Текст · **Выход:** Видео

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют SDK Comfy (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL — это тот же вызов по «сырому» HTTP. **ID модели:** `wan/happyhorse-1.0-t2v` **Эндпоинт:** `POST https://api.comfy.org/v2/models/wan/happyhorse-1.0-t2v`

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
                "wan/happyhorse-1.0-t2v",
                {
                    "input": {
                        "prompt": "a single red maple leaf falling onto still water, slow motion, shallow depth of field",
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
    const result = await comfy.models.run<Result>("wan/happyhorse-1.0-t2v", {
      input: {
        prompt: "a single red maple leaf falling onto still water, slow motion, shallow depth of field",
      },
      parameters: {
        resolution: "720P",
        duration: 5,
      },
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.output.video_url);
    
    
    
    curl https://api.comfy.org/v2/models/wan/happyhorse-1.0-t2v \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"prompt\":\"a single red maple leaf falling onto still water, slow motion, shallow depth of field\"}, \"parameters\": {\"resolution\":\"720P\",\"duration\":5}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/wan/happyhorse-1.0-t2v/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "wan/happyhorse-1.0-t2v",
                {
                    "input": {
                        "prompt": "a single red maple leaf falling onto still water, slow motion, shallow depth of field",
                    },
                    "parameters": {
                        "resolution": "720P",
                        "duration": 5,
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print("video:", result["output"]["video_url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    type Result = { output: { video_url: string } };
    const handle = await comfy.models.submit<Result>("wan/happyhorse-1.0-t2v", {
      input: {
        prompt: "a single red maple leaf falling onto still water, slow motion, shallow depth of field",
      },
      parameters: {
        resolution: "720P",
        duration: 5,
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.output.video_url);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/wan/happyhorse-1.0-t2v/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"prompt\":\"a single red maple leaf falling onto still water, slow motion, shallow depth of field\"}, \"parameters\": {\"resolution\":\"720P\",\"duration\":5}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/wan/happyhorse-1.0-t2v/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/wan/happyhorse-1.0-t2v/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Введите базовую информацию: промпт и т. п.

input.audio_url

string

URL для скачивания аудиофайла. Поддерживаемые форматы: mp3 и wav. Нельзя использовать вместе с reference_video_urls.

input.img_url

string

URL изображения первого кадра или данные в кодировке Base64. Обязателен для моделей wan2.5-i2v-preview и wan2.6-i2v. Варианты happyhorse-1.x i2v НЕ принимают здесь свой первый кадр: они принимают его как медиаэлемент типа first_frame (см. media ниже), а тело с img_url, которое успешно работает на wan2.6-i2v, отклоняется провайдером на happyhorse-1.0-i2v и happyhorse-1.1-i2v, а варианты wan2.7/wan3.0 передают свои референсные ассеты тоже в media. Форматы изображений: JPEG, JPG, PNG, BMP, WEBP. Разрешение: 360-2000 пикселей. Размер файла: не более 10MB.

input.media

object[]

Список медиаассетов. Задаёт референсные материалы (изображение, аудио, видео) для генерации видео. Каждый элемент содержит поля type и url. Это поле используется всеми моделями, которые обслуживает данный компонент, а то, какие значения type принимает конкретная модель и передаёт ли она вообще свой ввод изображения или видео здесь, а не в img_url или reference_video_urls, зависит от модели. Поддерживаемые значения type по моделям:

  * wan2.7-i2v: first_frame, last_frame, driving_audio, first_clip. first_frame и last_frame: JPEG/JPG/PNG/BMP/WEBP, 240-8000 пикселей по стороне, соотношение сторон от 1:8 до 8:1, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,… driving_audio (WAV/MP3, 2-30 секунд, не более 15MB) и first_clip (MP4/MOV, 2-10 секунд, 240-4096 пикселей по стороне, не более 100MB): публичный URL HTTP/HTTPS; встроенный data: URL не принимается.
  * wan2.7-r2v: first_frame (необязательно, макс. 1), reference_image, reference_video. Требуется хотя бы один reference_image или reference_video, а референсные изображения плюс референсные видео в сумме составляют не более 5. first_frame и reference_image: JPEG/JPG/PNG/BMP/WEBP (без альфа-канала), 240-8000 пикселей по стороне, соотношение сторон от 1:8 до 8:1, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,… reference_video: публичный URL HTTP/HTTPS; встроенный data: URL не принимается.
  * wan2.7-videoedit: video (ровно 1, редактируемый клип: MP4/MOV, 2-10 секунд, 240-4096 пикселей по стороне, не более 100MB, публичный URL HTTP/HTTPS; встроенный data: URL не принимается) плюс необязательные от 0 до 4 reference_image (JPEG/JPG/PNG/BMP/WEBP, 240-8000 пикселей по стороне, соотношение сторон от 1:8 до 8:1, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,…).
  * wan3.0-video, wan3.0-video-prime: first_frame (макс. 1), last_frame (макс. 1), reference_image (макс. 10), reference_video (макс. 5 клипов, суммарная длительность <= 15s), reference_audio (макс. 5 клипов, суммарная длительность <= 15s), file (макс. 1, нельзя использовать вместе с link), link (макс. 1, нельзя использовать вместе с file). Типы reference_*/file/link и типы first_frame/last_frame взаимоисключающие в пределах одного запроса. Порядок в массиве задаёт порядок референсов ассетов в промпте (Image 1, Video 1, Audio 1, …). first_frame, last_frame и reference_image: JPEG/JPG/PNG/BMP/WEBP, 240-8000 пикселей по стороне, соотношение сторон не более 8:1, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,… reference_video, reference_audio, file и link: публичный URL HTTP/HTTPS; встроенный data: URL не принимается.
  * happyhorse-1.0-i2v, happyhorse-1.1-i2v: только first_frame, ровно 1. Эти варианты принимают свой первый кадр ЗДЕСЬ, а не в img_url. Не менее 300x300 пикселей, соотношение сторон от 1:2.5 до 2.5:1, JPEG/JPG/PNG/WEBP, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,…
  * happyhorse-1.0-r2v, happyhorse-1.1-r2v: только reference_image, от 1 до 9 штук. Это единственный референсный ввод модели. Наименьшая сторона не менее 400 пикселей, JPEG/JPG/PNG/WEBP, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,… reference_video не является типом ввода для этой операции.
  * happyhorse-1.0-video-edit: video (ровно 1, редактируемый клип: MP4/MOV, 3-60 секунд, длинная сторона не более 4096 пикселей, короткая сторона не менее 360 пикселей, соотношение сторон от 1:2.5 до 2.5:1, не более 100MB, публичный URL HTTP/HTTPS; встроенный data: URL не принимается) плюс необязательные от 0 до 5 reference_image (JPEG/JPG/PNG/BMP/WEBP, не менее 300x300 пикселей, соотношение сторон от 1:2.5 до 2.5:1, не более 20MB, публичный URL или URL вида data:{MIME_type};base64,…).
  * happyhorse-1.0-t2v, happyhorse-1.1-t2v, wan2.7-t2v, wan2.6-t2v, wan2.5-t2v-preview: операции текст в видео. В документации партнёра для них не указан ввод media, поэтому оставьте это поле незаданным.
  * wan2.5-i2v-preview, wan2.6-i2v, wan2.6-r2v: этот компонент не перечисляет никакого словаря media для этих вариантов. wan2.5-i2v-preview и wan2.6-i2v принимают свой первый кадр в img_url; wan2.6-r2v принимает свои референсные клипы в reference_video_urls. Приведённые выше количества по моделям относятся к ограничениям партнёра, а не к этой схеме: на media не объявлены minItems/maxItems, потому что допустимые типы и их лимиты различаются по моделям. Принятие схемой не означает принятия провайдером. И наоборот, указанные выше для каждого ассета значения «не более 20MB» (потолок для входных изображений, единственных входов, которые можно отправлять встроенно) представляют собой потолок партнёра для ассета, который он в итоге получает, и они действуют в указанном виде, когда ассет является публичным URL, поскольку эти байты никогда не проходят через Comfy. Встроенный URL вида data:{MIME_type};base64,… тоже проходит через Comfy и дополнительно упирается в транспортный потолок: тело POST-запроса Comfy Router ограничено 100 MiB суммарно, а при превышении возвращается ответ 413, и base64 увеличивает объём примерно в 4/3 раза, поэтому отдельный встроенный ассет размером примерно выше 75 MB отклоняется ещё до того, как достигаются какие-либо правила партнёра. При таком размере один ассет на собственном пределе партнёра в 20 MB спокойно передаётся inline, поэтому для одного ассета ограничивающим становится правило партнёра, а при нескольких ассетах ограничивающим становится транспортный потолок: лимит Router в 100 MiB ограничивает ВЕСЬ запрос, а не каждый элемент. Всё, что близко к этим потолкам, отправляйте как публичный URL.



input.media[].type

string

обязательно

Тип медиафайлаВозможные значения: `first_frame`, `last_frame`, `driving_audio`, `first_clip`, `reference_image`, `reference_video`, `reference_audio`, `video`, `file`, `link`

input.media[].url

string

обязательно

URL медиафайла: публичный HTTP/HTTPS URL или, только для тех IMAGE-входов, которые перечислены в описании `media` выше для каждой модели (first_frame и last_frame на wan2.7-i2v; first_frame и reference_image на wan2.7-r2v; reference_image на wan2.7-videoedit; first_frame, last_frame и reference_image на wan3.0-video и wan3.0-video-prime; first_frame на happyhorse-1.0-i2v и happyhorse-1.1-i2v; reference_image на happyhorse-1.0-r2v и happyhorse-1.1-r2v; и reference_image на happyhorse-1.0-video-edit), встроенный URL `data:{MIME_type};base64,...`. Ни один вход video, audio, file или link ни в одной из этих моделей не принимает встроенный data: URL. Временный URL `oss://dashscope-instant` из собственного сервиса загрузки партнёра или (на wan2.7-videoedit) asset_id из Asset Center разрешается только в той учётной записи Alibaba Cloud, которая его загрузила; Comfy вызывает модель со своим ключом и не предоставляет маршрут загрузки, поэтому собственный URL `oss://` или asset_id вызывающей стороны не является поддерживаемым входом. Это поле не проверяет схему URL, поэтому такое значение передаётся партнёру как есть, а не отклоняется здесь. См. описание `media`: там указаны ограничения размера и пикселей для каждой модели и лимит тела запроса Router в 100 MiB, который суммарно ограничивает встроенную нагрузку.

input.negative_prompt

string

Слова обратного промпта описывают содержимое, которое вы не хотите видеть на экране видео. После 500 символов модель wan обрезает его, а не отклоняет запрос. Они учитываются в том же бюджете входа, что и prompt.

input.prompt

string

Текстовые слова промпта. Поддерживаются китайский и английский. После своей задокументированной длины модель wan2.x обрезает промпт, а не отклоняет его: 1 500 символов для wan2.5 и wan2.6 и 5 000 для wan2.7. wan3.0-video и wan3.0-video-prime принимают не более 20 000 символов. Провайдер отклоняет запрос, у которого prompt и negative_prompt вместе длиннее примерно 60 850 байт текста UTF-8 (около 20 000 китайских символов), отвечая InvalidParameter `Range of input length should be [1, 61440]`. Для wan2.6-r2v с несколькими reference-видео используйте ‘character1’, ‘character2’ и т. д., чтобы ссылаться на субъектов в порядке reference-видео. Пример: “Character1 sings on the roadside, Character2 dances beside it” Для режима reference в wan3.0-video используйте ‘Image 1’, ‘Video 1’, ‘Audio 1’ и т. д., чтобы ссылаться на медиафайлы в соответствующем порядке внутри массива media.

input.reference_video_urls

string[]

URL reference-видео только для модели wan2.6-r2v. Массив из 1-3 URL видео. Ограничения входа:

  * Формат: mp4, mov
  * Количество: 1-3 видео
  * Длительность одного видео: 2-30 секунд
  * Размер одного файла: не более 30 МБ
  * Нельзя использовать вместе с audio_url Длительность reference: одно видео не более 5 с, два видео не более 2,5 с каждое, три видео пропорционально меньше. Выставление счетов: по фактически использованной длительности reference.



input.template

string

Имя шаблона видеоэффекта. Необязательно. Сейчас поддерживаются: squish, flying, carousel. При использовании параметр prompt игнорируется.

model

string

ID вызываемой модели. На этом компоненте НЕ ограничен: Comfy Router подставляет его из сегмента пути `{model}` запроса `POST /v2/models/wan/{model}`, поэтому вызывающая сторона Router его не указывает. Прямой вызов v1 `POST /proxy/wan/api/v1/services/aigc/video-generation/video-synthesis` ОБЯЗАН его передать, а перечисление допустимых написаний находится в собственном компоненте этой операции, `WanVideoGenerationRequest`.

parameters

object

Параметры обработки видео

parameters.audio

boolean

по умолчанию:"true"

Добавлять ли аудио к видео. Поддерживается только для wan3.0-video и wan3.0-video-prime; для остальных моделей wan провайдер не документирует такого переключателя.

parameters.audio_setting

string

по умолчанию:"\"auto\""

Настройка аудио видео для модели wan2.7-videoedit.

  * auto (по умолчанию): модель интеллектуально определяет её по содержимому промпта
  * origin: принудительно сохранить оригинальное аудио из входного видео Возможные значения: `auto`, `origin`



parameters.duration

integer

по умолчанию:"5"

Длительность сгенерированного видео в секундах:

  * модели wan2.5: 5 или 10 секунд
  * wan2.6-t2v, wan2.6-i2v: 5, 10 или 15 секунд
  * wan2.6-r2v: только 5 или 10 секунд (15 с не поддерживается)
  * wan2.7-i2v, wan2.7-t2v: целое число в [2, 15]
  * wan2.7-r2v, wan2.7-videoedit: целое число в [2, 10]
  * wan3.0-video: целое число в [2, 30] без входного видео; при наличии входного видео суммарная длительность входного видео + длительность выходного видео не должна превышать 30 секунд; -1 включает режим умной длительности, когда модель выбирает подходящую длительность Этот прокси возвращает 400 при длительности вне [-1, 30]. Диапазон: от `-1` до `30`



parameters.prompt_extend

boolean

по умолчанию:"true"

Включено ли интеллектуальное переписывание промпта. По умолчанию true

parameters.ratio

string

Соотношение сторон сгенерированного видео. Только для моделей wan2.7 и wan3.0. Для моделей wan2.7 по умолчанию выбирается на основе уровня разрешения, если не указано. Для wan3.0-video адаптивное значение (по умолчанию) автоматически рекомендует подходящее соотношение сторон на основе пропорций входного медиафайла и замысла.Возможные значения: `adaptive`, `16:9`, `9:16`, `1:1`, `4:3`, `3:4`

parameters.resolution

string

Уровень разрешения. Поддерживаемые значения зависят от модели:

  * wan2.5-i2v-preview: 480P, 720P, 1080P
  * модели wan2.6 (t2v, i2v, r2v): только 720P, 1080P (без поддержки 480P)
  * модели wan2.7 (i2v, t2v, r2v, videoedit): 720P, 1080P (по умолчанию 1080P)
  * wan3.0-video, wan3.0-video-prime: 480P, 720P, 1080P (по умолчанию у провайдера 1080P)
  * happyhorse-1.0-* (t2v, i2v, r2v, video-edit): 720P, 1080P
  * happyhorse-1.1-* (t2v, i2v, r2v): 480P, 720P, 1080P Этот прокси отклоняет запросы на генерацию видео, в которых не указано ни resolution, ни size, так как уровень разрешения определяет тариф выставления счетов. Перед проверкой он приводит resolution к верхнему регистру и передаёт значение в верхнем регистре, возвращает 400 для значения вне этого перечисления и возвращает 400 для 480P (независимо от того, передан ли он как resolution или как size 480P) на моделях wan2.6, wan2.7 и happyhorse-1.0, перечисленных выше как не поддерживающие 480P. Возможные значения: `480P`, `720P`, `1080P`



parameters.seed

integer

Зерно случайного числа, управляющее случайностью сгенерированного моделью содержимогоДиапазон: от `0` до `2147483647`

parameters.shot_type

string

по умолчанию:"\"single\""

Интеллектуальное управление несколькими планами. Активно только при включённом prompt_extend. Для моделей wan2.6 и wan2.7-r2v.

  * single: видео с одним планом (по умолчанию)
  * multi: видео с несколькими планами Возможные значения: `multi`, `single`



parameters.size

string

Разрешение видео в формате ширина _высота. Поддерживаемые разрешения зависят от модели: Для wan2.5 T2V: размеры 480P (480_ 832, 832 _480, 624_ 624), 720P, 1080P Для wan2.6 T2V/R2V (без 480P): 720P: 1280 _720, 720_ 1280, 960 _960, 1088_ 832, 832 _1088 1080P: 1920_ 1080, 1080 _1920, 1440_ 1440, 1632 _1248, 1248_ 1632 Если переданы и size, и resolution, тариф определяет size, а resolution всё равно должно быть значением, которое этот прокси принимает для модели. Size 480P возвращает 400 на каждой модели, для которой в описании resolution указано, что 480P не поддерживается.

parameters.watermark

boolean

по умолчанию:"false"

Добавлять ли логотип-водяной знак; водяной знак располагается в правом нижнем углу

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/wan/happyhorse-1.0-t2v/openapi.json`, это тот же документ, по которому проверяется вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

output

object

обязательно

output.actual_prompt

string

Фактический промпт после интеллектуального переписывания (для видеозадач)

output.check_audio

string

URL аудио для задач I2V с генерацией аудио

output.code

string

Код ошибки для неудачного запроса (не возвращается, если запрос выполнен успешно)

output.end_time

string

Время завершения задачи

output.message

string

Подробная информация о неудачном запросе (не возвращается, если запрос выполнен успешно)

output.orig_prompt

string

Исходный входной промпт (для видеозадач)

output.results

object[]

Список результатов задач для задач генерации изображений

output.results[].actual_prompt

string

Фактический промпт после интеллектуального переписывания (если включено)

output.results[].code

string

Код ошибки изображения (возвращается, если некоторые задачи завершились неудачно)

output.results[].message

string

Информация об ошибке изображения (возвращается, если некоторые задачи завершились неудачно)

output.results[].orig_prompt

string

Исходный входной промпт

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

Количество неудачных задач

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

URL видео для завершённых задач генерации видео. Срок действия ссылки 24 часа

request_id

string

обязательно

Уникальный идентификатор запроса

usage

object

Статистика выходных данных. Учитываются только успешные результаты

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

Соотношение разрешений видео (задачи T2V)

code

string

Код ошибки для неудачного запроса, возвращаемый в КОРНЕ оболочки, а не внутри `output` (не возвращается, если запрос выполнен успешно).

message

string

Подробная информация о неудачном запросе, возвращаемая в КОРНЕ оболочки, а не внутри `output` (не возвращается, если запрос выполнен успешно). Прочитайте это, прежде чем обращаться к `output.message`.

## Примеры

### Входы
    
    
    {
      "input": {
        "prompt": "a single red maple leaf falling onto still water, slow motion, shallow depth of field"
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
        "orig_prompt": "a single red maple leaf falling onto still water, slow motion, shallow depth of field",
        "actual_prompt": "a single red maple leaf falling onto still water, slow motion, shallow depth of field, soft morning light, gentle ripples spreading outward",
        "video_url": "https://.../generated.mp4"
      },
      "request_id": "7574ee8f-38a3-4b1e-9280-11c33ab46e51",
      "usage": {
        "video_count": 1,
        "video_duration": 5,
        "video_ratio": "1280*720"
      }
    }
    

Ссылка на видео действительна 24 часа. Скачайте видео сразу, если планируете оставить его у себя.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/wan/happyhorse-1-0-t2v/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/wan/happyhorse-1-0-t2v/code)

[HappyHorse 1.0 R2V](https://docs.comfy.org/ru/development/comfy-router/models/wan/happyhorse-1-0-r2v/code)[HappyHorse 1.0 Video Edit](https://docs.comfy.org/ru/development/comfy-router/models/wan/happyhorse-1-0-video-edit/code)
