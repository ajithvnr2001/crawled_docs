---
url: https://docs.comfy.org/ru/development/comfy-router/models/wan/happywan/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Happywan \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:38.478916+00:00
---

# Использовать Happywan с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/wan/happywan/code/

## На этой странице

Наверх

  * Настройка запроса
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Выходы
  * Перед публикацией



Wan

# Использовать Happywan с Comfy Router

Копировать страницуКопировать страницу

Вызов wan/happywan через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник API для `wan/happywan`, предоставляемый Comfy Router от Wan. **Вход:** Текст, Изображение, Видео, Аудио · **Выход:** Видео + Аудио

## Настройка запроса

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Для Python выполните `pip install comfy-sdk`. Для TypeScript выполните `npm install @comfyorg/sdk`. В cURL используется прямой HTTP. **Идентификатор модели:** `wan/happywan` **Эндпоинт:** `POST https://api.comfy.org/v2/models/wan/happywan`

Для этой модели нет готового примера запроса. Сформируйте тело запроса по документации входов ниже, а затем используйте его вместе с [кратким руководством Router](https://docs.comfy.org/ru/development/comfy-router/quickstart).

## Схема

### Входы

input

object

обязательно

Введите базовую информацию, например слова промпта, и т. д.

input.audio_url

string

URL для скачивания аудиофайла. Поддерживаемые форматы: mp3 и wav. Нельзя использовать вместе с reference_video_urls.

input.img_url

string

URL изображения первого кадра или данные в кодировке Base64. Обязательно для моделей wan2.5-i2v-preview и wan2.6-i2v. Варианты i2v happyhorse-1.x НЕ принимают первый кадр здесь: они принимают его как медиаэлемент типа first_frame (см. media ниже), а тело img_url, которое успешно работает на wan2.6-i2v, отклоняется провайдером на happyhorse-1.0-i2v и happyhorse-1.1-i2v; кроме того, варианты wan2.7/wan3.0 также принимают свои референсные ассеты в media. Форматы изображений: JPEG, JPG, PNG, BMP, WEBP. Разрешение: 360-2000 пикселей. Размер файла: макс. 10MB.

input.media

object[]

Список медиаассетов. Задаёт референсные материалы (изображение, аудио, видео) для генерации видео. Каждый элемент содержит поля type и url. Это поле используется всеми моделями, обслуживаемыми этим компонентом; то, какие значения type принимает конкретная модель, и передаёт ли она вообще свой ввод изображения или видео здесь, а не в img_url или reference_video_urls, зависит от модели. Поддерживаемые значения type для каждой модели:

  * wan2.7-i2v: first_frame, last_frame, driving_audio, first_clip. first_frame и last_frame: JPEG/JPG/PNG/BMP/WEBP, 240-8000 пикселей на сторону, соотношение сторон от 1:8 до 8:1, не более 20MB, публичный URL или URL data:{MIME_type};base64,… driving_audio (WAV/MP3, 2-30 секунд, не более 15MB) и first_clip (MP4/MOV, 2-10 секунд, 240-4096 пикселей на сторону, не более 100MB): публичный URL HTTP/HTTPS; встроенный data: URL не принимается.
  * wan2.7-r2v: first_frame (необязательно, макс. 1), reference_image, reference_video. Требуется хотя бы один reference_image или reference_video, а reference_image и reference_video в сумме не более 5. first_frame и reference_image: JPEG/JPG/PNG/BMP/WEBP (без альфа-канала), 240-8000 пикселей на сторону, соотношение сторон от 1:8 до 8:1, не более 20MB, публичный URL или URL data:{MIME_type};base64,… reference_video: публичный URL HTTP/HTTPS; встроенный data: URL не принимается.
  * wan2.7-videoedit: video (ровно 1, редактируемый клип: MP4/MOV, 2-10 секунд, 240-4096 пикселей на сторону, не более 100MB, публичный URL HTTP/HTTPS; встроенный data: URL не принимается) плюс необязательные от 0 до 4 reference_image (JPEG/JPG/PNG/BMP/WEBP, 240-8000 пикселей на сторону, соотношение сторон от 1:8 до 8:1, не более 20MB, публичный URL или URL data:{MIME_type};base64,…).
  * wan3.0-video, wan3.0-video-prime: first_frame (макс. 1), last_frame (макс. 1), reference_image (макс. 10), reference_video (макс. 5 клипов, общая длительность <= 15s), reference_audio (макс. 5 клипов, общая длительность <= 15s), file (макс. 1, нельзя использовать с link), link (макс. 1, нельзя использовать с file). Типы reference_*/file/link и типы first_frame/last_frame взаимоисключающие в рамках одного запроса. Порядок элементов массива задаёт порядок референсных ассетов в промпте (Image 1, Video 1, Audio 1, …). first_frame, last_frame и reference_image: JPEG/JPG/PNG/BMP/WEBP, 240-8000 пикселей на сторону, соотношение сторон не более 8:1, не более 20MB, публичный URL или URL data:{MIME_type};base64,… reference_video, reference_audio, file и link: публичный URL HTTP/HTTPS; встроенный data: URL не принимается.
  * happywan, happywan-prime: first_frame (макс. 1), last_frame (макс. 1), reference_image (макс. 50), reference_video (макс. 10 клипов, каждый 2-45 секунд, общая длительность <= 45s), reference_audio (макс. 10 клипов, каждый 2-45 секунд, общая длительность <= 45s). first_frame и last_frame нельзя использовать с типами reference_* в одном запросе. Для «текст в видео» оставьте поле media незаданным. Операции редактирования и продления видео принимают reference_video (плюс необязательные reference_image и reference_audio) и задают parameters.reference_task_type. Порядок элементов массива задаёт порядок референсных ассетов в промпте (Image 1, Video 1, Audio 1, …), при подсчёте по типу. first_frame, last_frame и reference_image: JPEG/JPG/PNG/BMP/WEBP/HEIC/HEIF/TIFF/GIF, 240-8000 пикселей на сторону, соотношение сторон не более 8:1, не более 30MB, публичный URL или URL data:{MIME_type};base64,… reference_video: MP4/MOV, 24-60 fps, 240-4096 пикселей на сторону, не более 100MB, публичный URL HTTP/HTTPS. reference_audio: WAV/MP3, не более 15MB, публичный URL или URL data:{MIME_type};base64,…
  * happyhorse-1.0-i2v, happyhorse-1.1-i2v: только first_frame, ровно 1. Эти варианты принимают первый кадр ЗДЕСЬ, а не в img_url. Не менее 300x300 пикселей, соотношение сторон от 1:2.5 до 2.5:1, JPEG/JPG/PNG/WEBP, не более 20MB, публичный URL или URL data:{MIME_type};base64,…
  * happyhorse-1.0-r2v, happyhorse-1.1-r2v: только reference_image, от 1 до 9. Это единственный референсный вход модели. Наименьшая сторона не менее 400 пикселей, JPEG/JPG/PNG/WEBP, не более 20MB, публичный URL или URL data:{MIME_type};base64,… reference_video не является типом входа для этой операции.
  * happyhorse-1.0-video-edit: video (ровно 1, редактируемый клип: MP4/MOV, 3-60 секунд, длинная сторона не более 4096 пикселей, короткая сторона не менее 360 пикселей, соотношение сторон от 1:2.5 до 2.5:1, не более 100MB, публичный URL HTTP/HTTPS; встроенный data: URL не принимается) плюс необязательные от 0 до 5 reference_image (JPEG/JPG/PNG/WEBP, не менее 300x300 пикселей, соотношение сторон от 1:2.5 до 2.5:1, не более 20MB, публичный URL или URL data:{MIME_type};base64,…).
  * happyhorse-1.0-t2v, happyhorse-1.1-t2v, wan2.7-t2v, wan2.6-t2v, wan2.5-t2v-preview: операции «текст в видео». В партнёрской документации для них не описан ввод media, поэтому оставьте это поле незаданным.
  * wan2.5-i2v-preview, wan2.6-i2v, wan2.6-r2v: этот компонент не перечисляет media словарь для таких написаний. wan2.5-i2v-preview и wan2.6-i2v принимают первый кадр в img_url; wan2.6-r2v принимает свои референсные клипы в reference_video_urls. Приведённые выше количества для каждой модели — это ограничения партнёра, а не этой схемы: в media не объявлены minItems/maxItems, потому что допустимые типы и их лимиты различаются от модели к модели. Принятие схемой не означает принятия провайдером, и в обратную сторону: указанные выше значения «не более 20MB» для каждого ассета (потолок на входы-изображения, единственные входы, которые можно передавать inline) — это потолок партнёра на ассет, который к нему в итоге попадает, и они действуют в точности как написано, когда ассет — это публичный URL, потому что эти байты никогда не проходят через Comfy. Встроенный URL data:{MIME_type};base64,… проходит через Comfy и тоже сталкивается с транспортным потолком: тело POST-запроса к Comfy Router ограничено 100 MiB в целом и при превышении получает ответ 413, а base64 увеличивает полезную нагрузку примерно в 4/3 раза, поэтому один встроенный ассет размером более примерно 75 MB отклоняется ещё до того, как достигаются какие-либо правила партнёра, описанные здесь. При таком размере один ассет у самого потолка партнёра в 20MB спокойно помещается inline, поэтому для одного ассета ограничивающим является правило партнёра: транспортный потолок ограничивает несколько ассетов, поскольку лимит Router в 100 MiB ограничивает ВЕСЬ запрос, а не каждый элемент. Отправляйте всё, что близко к этим потолкам, как публичный URL.



input.media[].type

string

обязательно

Тип медиафайлаВозможные значения: `first_frame`, `last_frame`, `driving_audio`, `first_clip`, `reference_image`, `reference_video`, `reference_audio`, `video`, `file`, `link`

input.media[].url

string

обязательно

URL медиафайла: публичный HTTP/HTTPS URL или, только для тех ВХОДОВ-ИЗОБРАЖЕНИЙ, которые перечислены выше в описании `media` для каждой модели (first_frame и last_frame для wan2.7-i2v; first_frame и reference_image для wan2.7-r2v; reference_image для wan2.7-videoedit; first_frame, last_frame и reference_image для wan3.0-video и wan3.0-video-prime; first_frame, last_frame, reference_image и reference_audio для happywan и happywan-prime; first_frame для happyhorse-1.0-i2v и happyhorse-1.1-i2v; reference_image для happyhorse-1.0-r2v и happyhorse-1.1-r2v; и reference_image для happyhorse-1.0-video-edit), встроенный URL `data:{MIME_type};base64,...`. Ни один видео-, аудио-, файловый вход или вход-ссылка ни у одной из этих моделей не принимает встроенный data: URL. Временный URL oss://dashscope-instant из собственного сервиса загрузки партнёра или (для wan2.7-videoedit) asset_id из Asset Center разрешаются только в той учётной записи Alibaba Cloud, которая их загрузила; Comfy выполняет вызов модели своим собственным ключом и не предоставляет маршрута для загрузки, поэтому собственный oss:// URL или asset_id вызывающей стороны не является поддерживаемым входом. Это поле не проверяет схему URL, поэтому такое значение передаётся партнёру как есть, а не отклоняется здесь. См. описание `media` для ограничений по размеру и пикселям для каждой модели и для лимита тела запроса Router в 100 MiB, который ограничивает встроенную полезную нагрузку в совокупности.

input.negative_prompt

string

Слова обратного промпта используются для описания содержимого, которое вы не хотите видеть в видео. Свыше 500 символов модель wan обрезает его, а не отклоняет. Оно учитывается в том же бюджете входа, что и prompt.

input.prompt

string

Текстовые слова промпта. Поддерживаются китайский и английский. happywan и happywan-prime принимают не более 25 000 символов. Используйте ‘Image 1’, ‘Video 1’, ‘Audio 1’ и т. д. для ссылки на медиафайлы в соответствующем порядке внутри массива media, с подсчётом по типу.

input.reference_video_urls

string[]

URL референсных видео только для модели wan2.6-r2v. Массив из 1-3 URL видео. Ограничения входа:

  * Формат: mp4, mov
  * Количество: 1-3 видео
  * Длительность одного видео: 2-30 секунд
  * Размер одного файла: макс. 30MB
  * Нельзя использовать вместе с audio_url Референсная длительность: одно видео макс. 5s, два видео макс. 2.5s каждое, три видео пропорционально меньше. Выставление счетов: на основе фактически использованной референсной длительности.



input.template

string

Имя шаблона видеоэффекта. Необязательно. Сейчас поддерживаются: squish, flying, carousel. При использовании параметр prompt игнорируется.

model

string

ID модели для вызова. НЕ ограничивается в этом компоненте: Comfy Router заполняет его из сегмента пути `{model}` в `POST /v2/models/wan/{model}`, поэтому вызывающая сторона Router его опускает.

parameters

object

обязательно

Параметры генерации видео для happywan и happywan-prime.

parameters.audio

boolean

по умолчанию:"true"

Включает ли выходное видео аудио. Цена одинакова с аудио и без него.

parameters.duration

integer

Длительность сгенерированного видео в секундах: -1 или целое число в [2, 45] без видео-входа. 0 и 1 недействительны. С видео-входом длительность входного видео плюс длительность выходного видео не должна превышать 90 секунд. -1 (значение по умолчанию upstream) включает режим умной длительности; если duration опущено, этот прокси ничего не передаёт, поэтому применяется это значение upstream. Video edit должен отправлять -1. Video extend возвращает только новый сегмент. Секунды входного видео и секунды выходного видео тарифицируются по своим ставкам. Этот прокси возвращает 400 для duration, отличного от -1 или целого числа в [2, 45].Диапазон: от `-1` до `45`

parameters.output_format

string

по умолчанию:"\"mp4\""

Контейнер выходного видео.Возможные значения: `mp4`, `mov`

parameters.ratio

string

Соотношение сторон сгенерированного видео. adaptive (по умолчанию) рекомендует подходящее соотношение сторон исходя из входных медиафайлов и промпта. Video edit и video extend должны отправлять adaptive.Возможные значения: `adaptive`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`

parameters.reference_task_type

string

по умолчанию:"\"auto\""

auto (по умолчанию) позволяет модели выбрать задачу на основе входов; текст в видео и изображение в видео по первому/последнему кадру должны использовать auto. reference означает reference-to-video. edit редактирует reference_video (ratio должен быть adaptive, а duration равен -1). extend продлевает reference_video вперёд или назад и возвращает только новый сегмент (ratio должен быть adaptive).Возможные значения: `auto`, `reference`, `edit`, `extend`

parameters.resolution

string

обязательно

Уровень разрешения сгенерированного видео. Обязательно: разрешение определяет ставку выставления счетов, поэтому этот прокси не откатывается к значению по умолчанию вышестоящего сервиса (1080P). Он переводит значение в верхний регистр перед проверкой и возвращает 400 для значения вне этого перечисления.Возможные значения: `480P`, `720P`, `1080P`

parameters.return_last_frame

boolean

по умолчанию:"false"

Когда true, завершённая задача также возвращает output.last_frame_url, JPEG последнего кадра.

parameters.watermark

boolean

по умолчанию:"false"

Добавлять ли логотип водяного знака; водяной знак находится в правом нижнем углу

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/wan/happywan/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

output

object

обязательно

output.actual_prompt

string

Фактический промпт после интеллектуального переписывания (для задач генерации видео)

output.check_audio

string

URL аудио для задач I2V с генерацией аудио

output.code

string

Код ошибки для неудачного запроса (не возвращается, если запрос успешен)

output.end_time

string

Время завершения задачи

output.last_frame_url

string

URL последнего кадра в формате JPEG. happywan и happywan-prime возвращают его, когда parameters.return_last_frame имеет значение true. Срок действия ссылки: 24 часа

output.message

string

Подробная информация о неудачном запросе (не возвращается, если запрос успешен)

output.orig_prompt

string

Оригинальный входной промпт (для задач генерации видео)

output.output_format

string

Контейнер сгенерированного видео (задачи happywan и happywan-prime)

output.results

object[]

Список результатов задач генерации изображений

output.results[].actual_prompt

string

Фактический промпт после интеллектуального переписывания (если включено)

output.results[].code

string

Код ошибки изображения (возвращается, когда некоторые задачи завершаются с ошибкой)

output.results[].message

string

Информация об ошибке изображения (возвращается, когда некоторые задачи завершаются с ошибкой)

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

Статистика результатов задач генерации изображений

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

Статистика выходных данных. Учитываются только успешные результаты

usage.SR

number

Уровень разрешения видео (задачи I2V и wan3.0-video)

usage.duration

number

Длительность сгенерированного видео в секундах (задачи I2V, wan3.0-video и happywan). При наличии входного видео wan3.0 и happywan указывают здесь секунды входного видео плюс секунды выходного. wan3.0 тарифицирует эту общую сумму; happywan тарифицирует output_video_duration и input_video_duration по отдельным тарифам

usage.fps

number

Частота кадров сгенерированного видео (задачи wan3.0-video)

usage.image_count

integer

Количество сгенерированных изображений (задачи T2I и I2I)

usage.input_video_duration

number

Длительность входного видео в секундах, 0.0 при отсутствии входного видео (задачи wan3.0-video и happywan)

usage.output_video_duration

number

Длительность выходного видео в секундах (задачи wan3.0-video и happywan)

usage.ratio

string

Соотношение сторон сгенерированного видео, например 16:9 (задачи wan3.0-video)

usage.size

string

Разрешение изображения (задачи T2I и I2I)

usage.video_count

number

Количество сгенерированных видео (задачи T2V)

usage.video_duration

number

Длительность сгенерированного видео в секундах (задачи T2V)

usage.video_ratio

string

Соотношение разрешения видео (задачи T2V)

code

string

Код ошибки для неудачного запроса, указываемый в КОРНЕ оболочки, а не внутри `output` (не возвращается, если запрос успешен).

message

string

Подробная информация о неудачном запросе, указываемая в КОРНЕ оболочки, а не внутри `output` (не возвращается, если запрос успешен). Ознакомьтесь с этим, прежде чем обращаться к `output.message` в качестве запасного варианта.

## Примеры

### Выходы
    
    
    {
      "output": {
        "actual_prompt": "a single red maple leaf falling onto still water, slow motion, shallow depth of field",
        "end_time": "2027-01-01T00:01:04.000Z",
        "orig_prompt": "a single red maple leaf falling onto still water",
        "scheduled_time": "2027-01-01T00:00:01.000Z",
        "submit_time": "2027-01-01T00:00:00.000Z",
        "task_id": "0385dc79-5ff8-4d82-bcb6-7c1a9f2e4d60",
        "task_status": "SUCCEEDED",
        "video_url": "https://example.invalid/wan/wan3.0-video/generated.mp4"
      },
      "request_id": "7574ee8f-38a3-4b1e-9280-11c33ab46e51",
      "usage": {
        "SR": 720,
        "duration": 5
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

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/wan/happywan/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/wan/happywan/code)

[Happywan Prime](https://docs.comfy.org/ru/development/comfy-router/models/wan/happywan-prime/code)[Wan 2.5 I2I Preview](https://docs.comfy.org/ru/development/comfy-router/models/wan/wan2-5-i2i-preview/code)
