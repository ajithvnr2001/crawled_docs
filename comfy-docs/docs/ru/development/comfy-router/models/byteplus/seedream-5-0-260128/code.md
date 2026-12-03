---
url: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedream-5-0-260128/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Seedream 5.0 260128 \u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:36.696654+00:00
---

# Использовать Seedream 5.0 260128 в Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedream-5-0-260128/code/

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

# Использовать Seedream 5.0 260128 в Comfy Router

Копировать страницуКопировать страницу

Вызов byteplus/seedream-5-0-260128 через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `byteplus/seedream-5-0-260128`, предоставляемого Comfy Router от BytePlus. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по чистому HTTP. **ID модели:** `byteplus/seedream-5-0-260128` **Эндпоинт:** `POST https://api.comfy.org/v2/models/byteplus/seedream-5-0-260128`

  * Дождаться результата

  * Поставить в очередь и получить позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    with Comfy() as client:
        result = client.models.run(
            "byteplus/seedream-5-0-260128",
            {
                "prompt": "A red fox trotting through a snowy pine forest, cinematic lighting",
                "response_format": "url",
                "watermark": False,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("byteplus/seedream-5-0-260128", {
      prompt: "A red fox trotting through a snowy pine forest, cinematic lighting",
      response_format: "url",
      watermark: false,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/seedream-5-0-260128 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A red fox trotting through a snowy pine forest, cinematic lighting\", \"response_format\": \"url\", \"watermark\": false}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/byteplus/seedream-5-0-260128/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат можно забрать, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторных попытках.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "byteplus/seedream-5-0-260128",
                {
                    "prompt": "A red fox trotting through a snowy pine forest, cinematic lighting",
                    "response_format": "url",
                    "watermark": False,
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, ожидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторных попытках.
    const handle = await comfy.models.submit("byteplus/seedream-5-0-260128", {
      prompt: "A red fox trotting through a snowy pine forest, cinematic lighting",
      response_format: "url",
      watermark: false,
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, ожидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/seedream-5-0-260128/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A red fox trotting through a snowy pine forest, cinematic lighting\", \"response_format\": \"url\", \"watermark\": false}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, ожидая указанное в каждом ответе число секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/seedream-5-0-260128/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/byteplus/seedream-5-0-260128/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

background

string

Управляет тем, будет ли у сгенерированного изображения прозрачный фон (альфа-канал). Поддерживается seedream-5.0-pro, 5.0-flash и более новыми моделями Seedream, в схеме которых этот параметр документирован. auto: Модель решает это на основе промпта и output_format. При output_format jpeg результат всегда непрозрачный. transparent: Выводит изображение RGBA с прозрачным фоном. При output_format jpeg возвращается ошибка. opaque: Выводит изображение RGB с непрозрачным фоном. Значение по умолчанию для seedream-5.0-pro. seedream-5.0-pro поддерживает прозрачный вывод только для изображение в изображение, с одним входным изображением png, имеющим альфа-канал. Не поддерживается в сценарии разделения на слои: передача этого параметра при включённом layer_decomposition возвращает ошибку.Возможные значения: `auto`, `transparent`, `opaque`

guidance_scale

number

Управляет тем, насколько выходное изображение соответствует входному промпту. Диапазон [1, 10]. Более высокие значения дают более строгое следование промпту. Не поддерживается seedream-5.0-pro, 5.0-lite, 4.5 и 4.0.Диапазон: от `1` до `10`Формат: `float`

image

string | string[]

Seedream-5.0-pro, 5.0-lite, 4.5 и 4.0 поддерживают этот параметр.Введите Base64-кодировку или доступный URL изображения для редактирования. Seedream-5.0-pro, 5.0-lite, 4.5 и 4.0 поддерживают ввод одного изображения или нескольких изображений (см. пример смешивания нескольких изображений).• URL изображения: убедитесь, что URL изображения доступен. • Base64-кодировка: формат должен быть data:image/<image format>;base64,<Base64 encoding>. Примечание: <image format> должен быть в нижнем регистре, например data:image/png;base64,<base64_image>.Comfy Router ограничивает весь JSON-запрос значением 100 MiB, включая разворачивание base64 и все референсные изображения. Для входных данных, которые превышают этот транспортный лимит, используйте URL.Входное изображение должно соответствовать следующим требованиям: • Формат изображения: jpeg, png (seedream-5.0-pro, 5.0-lite, 4.5 и 4.0 также поддерживают webp, bmp, tiff и gif; seedream-5.0-pro также поддерживает heic и heif) • Соотношение сторон (ширина/высота): в диапазоне [1/16, 16] для seedream-5.0-pro, 5.0-lite, 4.5 и 4.0 • Ширина и высота (px): > 14 • Размер: не более 10 MB (30 MB для seedream-5.0-pro) • Всего пикселей: не более 6000x6000 (36,000,000 px) для seedream-5.0-pro • Максимум 14 референсных изображений (10 для seedream-5.0-pro, 5.0-flash и 5.5)В сценарии разделения на слои (включён layer_decomposition) параметр image обязателен, и поддерживается только одно входное изображение (передача нескольких изображений возвращает ошибку). Входные изображения должны быть png, jpeg, webp, bmp, tiff или gif (heic и heif не поддерживаются), размером до 30 MB, с общим числом пикселей в диапазоне [512x512, 6000x6000] и соотношением сторон в диапазоне [1/16, 16].

layer_decomposition

boolean

по умолчанию:"false"

Управляет тем, включено ли разделение на слои. Только seedream-5.0-pro, 5.0-flash и 5.5 поддерживают этот параметр. true: Режим разделения на слои. Модель раскладывает единственное входное изображение на одну базовую картинку и несколько слоёв (до 16; до 99 на seedream-5.5) и возвращает информацию о положении и содержимом каждого полученного слоя, включая порядок наложения (z_index), границы (bounding_box), имя (name) и описание (description). false: Стандартный режим генерации изображений; разделение на слои не выполняется. Примечания к режиму разделения на слои: поддерживается только одно входное изображение (передача нескольких изображений возвращает ошибку); если какой-либо отдельный слой не удаётся сгенерировать, весь запрос завершается неудачей, частичный успех не поддерживается; возвращается не более 17 изображений (1 базовая картинка + 16 слоёв). seedream-5.5 возвращает не более layer_decomposition_options.max_images изображений (1 базовая картинка + до 99 слоёв). При передаче sequential_image_generation, sequential_image_generation_options, tools и stream возвращается ошибка.

layer_decomposition_options

object

Параметры режима разделения на слои. Только seedream-5.5 поддерживает этот параметр, и он применяется только при layer_decomposition = true.

layer_decomposition_options.max_images

integer

по умолчанию:"30"

Максимальное общее число изображений, которое возвращает этот запрос, вместе с базовой картинкой и слоями. Диапазон: [2, 100]. Если в промпте не указано, как разбивать изображение, модель планирует слои исходя из max_images и сложности входного изображения; большее значение обычно даёт более детальные слои.Диапазон: от `2` до `100`

model

string

Идентификатор модели. Поддерживаемые модели: seedream-4-0-250828, seedream-4-5-251128, seedream-5-0-260128, seedream-5-0-pro-260628, seedream-5-0-flash-260915 и seedream-5-5-261028. Прямой вызов v1 к POST /proxy/byteplus/api/v3/images/generations ОБЯЗАН его передавать: прокси отклоняет любое другое значение, а также его отсутствие, с кодом 400. Его НЕТ в списке `required` этой схемы, потому что Comfy Router подставляет его из сегмента пути `{model}` в /v2/models/byteplus/{model}, поэтому вызывающая сторона Router его не передаёт.

optimize_prompt_options

object

Конфигурация функции оптимизации промпта. Только seedream-5.0-pro/5.0-lite/4.5/5.5 (поддерживают только режим standard; seedream-5.5 возвращает ошибку для fast) и seedream-4.0 поддерживают этот параметр.

optimize_prompt_options.mode

string

по умолчанию:"\"standard\""

Задаёт режим функции оптимизации промпта. standard = Более высокое качество, большее время генерации. fast = Быстрее, но со средним качеством.Возможные значения: `standard`, `fast`

output_format

string

по умолчанию:"\"jpeg\""

Указывает формат выходного изображения. Только seedream-5.0-pro, 5.0-flash, 5.0-lite и 5.5 поддерживают этот параметр. У seedream-5.5 значение по умолчанию: png. В сценарии разделения на слои output_format управляет только форматом базовой картинки; каждый слой всегда выводится в png. Возможные значения: `png`, `jpeg`

prompt

string

Текстовое описание для генерации или преобразования изображения. Необязательно в сценарии разделения на слои (seedream-5.0-pro, 5.0-flash или 5.5 с включённым layer_decomposition): если промпт передан, модель распознаёт и выделяет указанные вами элементы в соответствии с замыслом промпта; если промпт не передан, модель автоматически находит все основные элементы изображения и разделяет их на независимые слои.

response_format

string

по умолчанию:"\"url\""

Задаёт формат сгенерированного изображения, возвращаемого в ответе. b64_json не принимается вместе с layer_decomposition на этом маршруте (400 на v1, 422 по response_format в Comfy Router), поскольку встроенные в ответ base64-слои могут превысить лимит размера результата Comfy Router и привести к ошибке уже после того, как изображение отрисовано и оплачено; для запросов с разделением на слои используйте url (значение по умолчанию).Возможные значения: `url`, `b64_json`

seed

integer

по умолчанию:"-1"

Случайное зерно для управления стохастичностью генерации изображения. Диапазон: [-1, 2147483647]. Если не указано, зерно будет сгенерировано автоматически. Чтобы воспроизвести тот же результат, используйте то же значение зерна.Диапазон: от `-1` до `2147483647`

sequential_image_generation

string

Управляет отключением функции пакетной генерации. Этот параметр поддерживается только на seedream-5.0-lite, 4.5 и 4.0 (не поддерживается в seedream-5.0-pro, 5.0-flash или 5.5). Допустимые значения: auto: В автоматическом режиме модель сама определяет, возвращать ли несколько изображений и сколько изображений будет содержать ответ, исходя из промпта пользователя. disabled: Отключает функцию пакетной генерации. Модель сгенерирует только одно изображение.Возможные значения: `auto`, `disabled`

sequential_image_generation_options

object

Только seedream-5.0-lite, 4.5 и 4.0 поддерживают этот параметр (не поддерживается в seedream-5.0-pro, 5.0-flash или 5.5). Конфигурация функции пакетной генерации изображений. Этот параметр действует только тогда, когда sequential_image_generation установлен в auto.

sequential_image_generation_options.max_images

integer

по умолчанию:"15"

Задаёт максимальное количество изображений, генерируемых в этом запросе. Количество входных референсных изображений + количество сгенерированных изображений ≤ 15.Диапазон: от `1` до `15`

size

string

“seedream-4-0-250828”: Задайте спецификацию сгенерированного изображения. Доступны два метода, но их нельзя использовать вместе. Метод 1 | Укажите разрешение. Возможные значения: 1K, 2K, 4K Метод 2 | Укажите ширину и высоту в пикселях. По умолчанию: 2048x2048, всего пикселей: [1024x1024, 4096x4096], соотношение сторон: [1/16, 16] “seedream-4-5-251128”: Доступны два метода. Метод 1 | Укажите разрешение. Возможные значения: 2K, 4K Метод 2 | Укажите ширину и высоту в пикселях. По умолчанию: 2048x2048, всего пикселей: [2560x1440, 4096x4096], соотношение сторон: [1/16, 16] “seedream-5-0-260128”: Доступны два метода. Метод 1 | Укажите разрешение. Возможные значения: 2K, 3K Метод 2 | Укажите ширину и высоту в пикселях. По умолчанию: 2048x2048, всего пикселей: [2560x1440, ~3072x3072], соотношение сторон: [1/16, 16] “seedream-5-0-pro-260628”: Доступны два метода (их нельзя использовать вместе). Метод 1 | Укажите разрешение и опишите в промпте соотношение сторон, форму или назначение изображения; модель определяет итоговый размер. Возможные значения: 1K, 2K Метод 2 | Укажите ширину и высоту в пикселях. По умолчанию: 1024x1024, всего пикселей: [1024x1024 (1048576), 2048x2048 (4194304)], соотношение сторон: [1/16, 16] “seedream-5-0-flash-260915”: Доступны два метода (их нельзя использовать вместе). Метод 1 | Укажите разрешение и опишите в промпте соотношение сторон, форму или назначение изображения; модель определяет итоговый размер. Возможные значения: 1K, 1.5K, 2K. По умолчанию: 2K Метод 2 | Укажите ширину и высоту в пикселях. Всего пикселей: [1280x720 (921600), 2048x2048x1.1025 (4624220)], соотношение сторон: [1/16, 16] “seedream-5-5-261028”: Доступны два метода (их нельзя использовать вместе). Метод 1 | Укажите разрешение. Возможные значения: 1K, 1.5K, 2K. По умолчанию: 2K Метод 2 | Укажите ширину и высоту в пикселях. Всего пикселей: [1280x720 (921600), 2048x2048x1.1025 (4624220)], соотношение сторон: [1/16, 16] “seedream-5-0-pro-260628”, “seedream-5-0-flash-260915” и “seedream-5-5-261028” с включённым layer_decomposition: поддерживается только метод уровня разрешения. Возможные значения: 1K, 1.5K, 2K, auto. По умолчанию: auto. Базовое изображение выводится в указанном разрешении с соотношением сторон исходного входного изображения; каждый слой выводится примерно в указанном разрешении с сохранением соотношения сторон, которое он имел в исходном изображении. auto: Вывод основан на размере и соотношении сторон входного изображения. Входы в диапазоне [1280x720, ~2048x2048] выводятся в исходном размере; входы меньше 1K выводятся в 1K; входы больше 2K выводятся в 2K.

stream

boolean

по умолчанию:"false"

Comfy Router устанавливает явно переданный флаг stream в false, поскольку получает полный JSON-результат. В прокси v1 это поле управляет включением режима потокового вывода. Этот параметр поддерживается только на seedream-5.0-lite, 4.5 и 4.0 (не поддерживается в seedream-5.0-pro, 5.0-flash или 5.5). false = Все выходные изображения возвращаются сразу. true = Каждое выходное изображение возвращается сразу после генерации.

watermark

boolean

по умолчанию:"true"

Указывает, добавлять ли водяной знак к сгенерированному изображению. false = Без водяного знака, true = Добавляет водяной знак с меткой ‘AI generated’

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/byteplus/seedream-5-0-260128/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос попадёт к провайдеру.

### Выходы

created

integer

Unix-временная метка (в секундах), указывающая время создания запроса

data

object[]

Содержит информацию о сгенерированных изображениях. В сценарии разделения на слои первый элемент массива это базовое изображение (z_index=0), а следующие элементы это слои, упорядоченные по возрастанию z_index.

data[].b64_json

string

Изображение в кодировке Base64 (если response_format равен “b64_json”)

data[].background

string

Тип фона, который фактически имеет изображение: transparent или opaque. В сценарии разделения на слои базовое изображение всегда opaque, а каждый слой transparent. Это поле возвращает только seedream-5.5.

data[].bounding_box

object

Информация о границах (Bounding Box) области, которую текущий слой занимает в базовом изображении. Это поле возвращают только слои; базовое изображение занимает весь холст и не возвращает bounding_box. Возвращается только при layer_decomposition = true.

data[].bounding_box.absolute

integer[]

Абсолютные координаты границ (Bounding Box) слоя в пикселях, в системе координат выходного базового изображения с верхним левым углом в точке (0, 0). Формат координат: [left, top, right, bottom].

data[].bounding_box.normalized

integer[]

Нормализованные (квантованные в промилле) координаты границ (Bounding Box) слоя, пропорционально отображённые в дискретный целочисленный диапазон [0, 1000] исходя из размера базового изображения и усечённые до максимума 1000. Формат координат: [left, top, right, bottom].

data[].description

string

Подробное описание текущего выделенного элемента, дающее более богатые характеристики слоя (например, цвет, состояние, материал), чем name. Это поле возвращают только слои; базовое изображение его не возвращает. Возвращается только при layer_decomposition = true.

data[].name

string

Имя/метка текущего выделенного элемента, автоматически создаваемые моделью на основе характеристик выделенного объекта. Это поле возвращают только слои; базовое изображение его не возвращает. Возвращается только при layer_decomposition = true.

data[].output_format

string

Формат файла выходного изображения. Это поле поддерживают только seedream-5.0-pro и 5.5.

data[].size

string

Ширина и высота изображения в пикселях в формате <width>x<height>. Этот параметр поддерживают только seedream-5.0-pro, 5.0-lite, 5.5, 4.5 и 4.0.

data[].url

string (uri)

URL для скачивания изображения (если response_format равен “url”)Формат: `uri`

data[].z_index

integer

Порядок наложения слоя, возрастающий снизу вверх: 0 это самый нижний слой (базовое изображение); большие значения располагаются выше. Используйте его, чтобы собрать слои в полное изображение в правильном порядке наложения. Возвращается только при layer_decomposition = true.

error

object

Информация об ошибке (если есть)

error.code

string

Код ошибки вышестоящего ModelArk. SensitiveContentDetected, InputTextSensitiveContentDetected, InputImageSensitiveContentDetected, InputVideoSensitiveContentDetected, InputAudioSensitiveContentDetected, OutputTextSensitiveContentDetected, OutputImageSensitiveContentDetected, OutputVideoSensitiveContentDetected и OutputAudioSensitiveContentDetected обозначают отказ по политике содержимого. У семейства может быть причина, отделённая точкой, например InputImageSensitiveContentDetected.PrivacyInformation, OutputVideoSensitiveContentDetected.PolicyViolation или OutputImageSensitiveContentDetected.DeepFake. Это открытая строка, а не перечисление: другие коды описывают ошибки валидации и сбои провайдера. Router распознаёт семейства политик в конвертах ошибок HTTP 400 и в ответах о неудачных задачах HTTP 200, не подменяя транспортные сбои.

error.message

string

Сообщение об ошибке

model

string

ID модели, использованной для запроса

usage

object

usage.generated_images

integer

Количество изображений, сгенерированных моделью

usage.input_images

integer

Количество изображений, поданных на вход модели. Это поле поддерживают только seedream-5.0-pro и 5.5.

usage.output_tokens

integer

Количество токенов, использованных для сгенерированного моделью изображения.

usage.total_tokens

integer

Общее количество токенов, израсходованных этим запросом.

## Примеры

### Входы
    
    
    {
      "prompt": "A red fox trotting through a snowy pine forest, cinematic lighting",
      "response_format": "url",
      "watermark": false
    }
    

### Выходы
    
    
    {
      "created": 1767225600,
      "data": [
        {
          "size": "1024x1024",
          "url": "https://example.invalid/byteplus/seedream-4-0-250828/generated.png"
        }
      ],
      "model": "seedream-5-0-260128",
      "usage": {
        "generated_images": 1
      }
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/byteplus/seedream-5-0-260128/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/byteplus/seedream-5-0-260128/code)

[Seedream 4.5 251128](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedream-4-5-251128/code)[Seedream 5.0 Flash 260915](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedream-5-0-flash-260915/code)
