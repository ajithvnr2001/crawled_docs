---
url: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedream-5-0-flash-260915/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Seedream 5.0 Flash 260915 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:36.501326+00:00
---

# Использовать Seedream 5.0 Flash 260915 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedream-5-0-flash-260915/code/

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

# Использовать Seedream 5.0 Flash 260915 с Comfy Router

Копировать страницуКопировать страницу

Вызов byteplus/seedream-5-0-flash-260915 через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `byteplus/seedream-5-0-flash-260915`, предоставляемая Comfy Router от BytePlus. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. В сниппетах Python и TypeScript используются Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL представляет собой тот же вызов напрямую по HTTP. **ID модели:** `byteplus/seedream-5-0-flash-260915` **Эндпоинт:** `POST https://api.comfy.org/v2/models/byteplus/seedream-5-0-flash-260915`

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
            "byteplus/seedream-5-0-flash-260915",
            {
                "prompt": "A red fox trotting through a snowy pine forest, cinematic lighting",
                "response_format": "url",
                "watermark": False,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("byteplus/seedream-5-0-flash-260915", {
      prompt: "A red fox trotting through a snowy pine forest, cinematic lighting",
      response_format: "url",
      watermark: false,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/seedream-5-0-flash-260915 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A red fox trotting through a snowy pine forest, cinematic lighting\", \"response_format\": \"url\", \"watermark\": false}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/byteplus/seedream-5-0-flash-260915/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. Страница [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "byteplus/seedream-5-0-flash-260915",
                {
                    "prompt": "A red fox trotting through a snowy pine forest, cinematic lighting",
                    "response_format": "url",
                    "watermark": False,
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера: то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("byteplus/seedream-5-0-flash-260915", {
      prompt: "A red fox trotting through a snowy pine forest, cinematic lighting",
      response_format: "url",
      watermark: false,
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
    curl https://api.comfy.org/v2/models/byteplus/seedream-5-0-flash-260915/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A red fox trotting through a snowy pine forest, cinematic lighting\", \"response_format\": \"url\", \"watermark\": false}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/seedream-5-0-flash-260915/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/byteplus/seedream-5-0-flash-260915/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

background

string

Управляет тем, будет ли у сгенерированного изображения прозрачный фон (альфа-канал). Поддерживается в seedream-5.0-pro, 5.0-flash и более новых моделях Seedream, в схеме которых он описан. auto: модель решает исходя из промпта и output_format. При output_format jpeg результат всегда непрозрачный. transparent: выводится изображение RGBA с прозрачным фоном. При output_format jpeg возвращается ошибка. opaque: выводится изображение RGB с непрозрачным фоном. Значение по умолчанию для seedream-5.0-pro. seedream-5.0-pro поддерживает прозрачный вывод только для изображение в изображение, с одним входным изображением png, имеющим альфа-канал. Не поддерживается в сценарии разделения на слои: если передать его с включённым layer_decomposition, возвращается ошибка.Возможные значения: `auto`, `transparent`, `opaque`

guidance_scale

number

Управляет тем, насколько выходное изображение соответствует входному промпту. Диапазон [1, 10]. Более высокие значения дают более сильное следование промпту. Не поддерживается в seedream-5.0-pro, 5.0-lite, 4.5 и 4.0.Диапазон: от `1` до `10`Формат: `float`

image

string | string[]

Изображение или изображения для редактирования в виде доступного URL или полезной нагрузки Base64 с префиксом data-URI. Идентично общему полю Seedream, за исключением предельного количества референсных изображений: в этой модели оно равно 10, а не 14.

layer_decomposition

boolean

по умолчанию:"false"

Управляет включением разделения на слои. Этот параметр поддерживают только seedream-5.0-pro, 5.0-flash и 5.5. true: режим разделения на слои. Модель раскладывает единственное входное изображение на одно базовое изображение и несколько слоёв (до 16; до 99 в seedream-5.5) и возвращает информацию о положении и содержимом каждого полученного слоя, включая порядок наложения (z_index), границы (bounding_box), имя (name) и описание (description). false: стандартный режим генерации изображений; разделение на слои не выполняется. Примечания к режиму разделения на слои: поддерживается только одно входное изображение (при передаче нескольких изображений возвращается ошибка); если хотя бы один слой не удалось сгенерировать, весь запрос завершается неудачей, частичный успех не поддерживается; возвращается не более 17 изображений (1 базовое изображение + 16 слоёв). seedream-5.5 возвращает не более layer_decomposition_options.max_images изображений (1 базовое изображение + до 99 слоёв). sequential_image_generation, sequential_image_generation_options, tools и stream при передаче возвращают ошибку.

layer_decomposition_options

object

Параметры режима разделения на слои. Этот параметр поддерживается только в seedream-5.5 и применяется, только когда layer_decomposition имеет значение true.

layer_decomposition_options.max_images

integer

по умолчанию:"30"

Максимальное общее количество изображений, возвращаемых этим запросом, включая базовое изображение и слои. Диапазон: [2, 100]. Если в промпте не указано, как разбивать изображение, модель планирует слои исходя из max_images и сложности входного изображения; большее значение обычно даёт более мелкие слои.Диапазон: от `2` до `100`

model

string

Идентификатор модели. Поддерживаемые модели: seedream-4-0-250828, seedream-4-5-251128, seedream-5-0-260128, seedream-5-0-pro-260628, seedream-5-0-flash-260915 и seedream-5-5-261028. При прямом вызове v1 к POST /proxy/byteplus/api/v3/images/generations его НУЖНО указывать: прокси отклоняет с ошибкой 400 любое другое значение и его отсутствие. Его НЕТ в списке `required` этой схемы, потому что Comfy Router подставляет его из сегмента пути `{model}` в /v2/models/byteplus/{model}, поэтому при вызове через Router его опускают.

optimize_prompt_options

object

Настройка функции оптимизации промпта. Этот параметр поддерживают только seedream-5.0-pro/5.0-lite/4.5/5.5 (поддерживается только режим standard; seedream-5.5 возвращает ошибку для fast) и seedream-4.0.

optimize_prompt_options.mode

string

по умолчанию:"\"standard\""

Задаёт режим функции оптимизации промпта. standard = более высокое качество, большее время генерации. fast = быстрее, но качество более среднее.Возможные значения: `standard`, `fast`

output_format

string

по умолчанию:"\"jpeg\""

Задаёт формат выходного изображения. Этот параметр поддерживают только seedream-5.0-pro, 5.0-flash, 5.0-lite и 5.5. В seedream-5.5 по умолчанию используется png. В сценарии разделения на слои output_format управляет только форматом базового изображения; каждый слой всегда выводится в png.Возможные значения: `png`, `jpeg`

prompt

string

Текстовое описание для генерации или преобразования изображения. Необязателен в сценарии разделения на слои (seedream-5.0-pro, 5.0-flash или 5.5 с включённым layer_decomposition): если промпт указан, модель распознаёт и разделяет заданные вами элементы согласно смыслу промпта; если промпт не указан, модель автоматически находит все основные элементы изображения и разделяет их на независимые слои.

response_format

string

по умолчанию:"\"url\""

Задаёт формат сгенерированного изображения, возвращаемого в ответе. b64_json отклоняется вместе с layer_decomposition на этом маршруте (400 в v1, 422 в поле response_format в Comfy Router), потому что встроенные в ответ слои base64 могут превысить ограничение Comfy Router на размер результата и завершиться ошибкой после того, как изображение уже отрендерено и оплачено; для запросов с разделением на слои используйте url (значение по умолчанию).Возможные значения: `url`, `b64_json`

seed

integer

по умолчанию:"-1"

Случайное зерно для управления стохастичностью генерации изображения. Диапазон: [-1, 2147483647]. Если не указано, зерно генерируется автоматически. Чтобы воспроизвести тот же результат, используйте то же значение зерна.Диапазон: от `-1` до `2147483647`

sequential_image_generation

string

Управляет отключением функции пакетной генерации. Этот параметр поддерживается только в seedream-5.0-lite, 4.5 и 4.0 (не поддерживается в seedream-5.0-pro, 5.0-flash и 5.5). Допустимые значения: auto: В автоматическом режиме модель сама определяет, возвращать ли несколько изображений и сколько изображений в них будет, исходя из промпта пользователя. disabled: Отключает функцию пакетной генерации. Модель сгенерирует только одно изображение.Возможные значения: `auto`, `disabled`

sequential_image_generation_options

object

Этот параметр поддерживают только seedream-5.0-lite, 4.5 и 4.0 (не поддерживается в seedream-5.0-pro, 5.0-flash и 5.5). Настройка функции пакетной генерации изображений. Этот параметр действует только тогда, когда sequential_image_generation имеет значение auto.

sequential_image_generation_options.max_images

integer

по умолчанию:"15"

Задаёт максимальное количество изображений, генерируемых в этом запросе. Количество входных референсных изображений + количество сгенерированных изображений ≤ 15.Диапазон: от `1` до `15`

size

string

“seedream-4-0-250828”: задаёт характеристики сгенерированного изображения. Доступны два метода, но использовать их вместе нельзя. Метод 1 | Укажите разрешение. Возможные значения: 1K, 2K, 4K Метод 2 | Укажите ширину и высоту в пикселях. По умолчанию: 2048x2048, всего пикселей: [1024x1024, 4096x4096], соотношение сторон: [1/16, 16] “seedream-4-5-251128”: доступны два метода. Метод 1 | Укажите разрешение. Возможные значения: 2K, 4K Метод 2 | Укажите ширину и высоту в пикселях. По умолчанию: 2048x2048, всего пикселей: [2560x1440, 4096x4096], соотношение сторон: [1/16, 16] “seedream-5-0-260128”: доступны два метода. Метод 1 | Укажите разрешение. Возможные значения: 2K, 3K Метод 2 | Укажите ширину и высоту в пикселях. По умолчанию: 2048x2048, всего пикселей: [2560x1440, ~3072x3072], соотношение сторон: [1/16, 16] “seedream-5-0-pro-260628”: доступны два метода (использовать их вместе нельзя). Метод 1 | Укажите разрешение и опишите в промпте соотношение сторон, форму или назначение изображения; итоговый размер определит модель. Возможные значения: 1K, 2K Метод 2 | Укажите ширину и высоту в пикселях. По умолчанию: 1024x1024, всего пикселей: [1024x1024 (1048576), 2048x2048 (4194304)], соотношение сторон: [1/16, 16] “seedream-5-0-flash-260915”: доступны два метода (использовать их вместе нельзя). Метод 1 | Укажите разрешение и опишите в промпте соотношение сторон, форму или назначение изображения; итоговый размер определит модель. Возможные значения: 1K, 1.5K, 2K. По умолчанию: 2K Метод 2 | Укажите ширину и высоту в пикселях. Всего пикселей: [1280x720 (921600), 2048x2048x1.1025 (4624220)], соотношение сторон: [1/16, 16] “seedream-5-5-261028”: доступны два метода (использовать их вместе нельзя). Метод 1 | Укажите разрешение. Возможные значения: 1K, 1.5K, 2K. По умолчанию: 2K Метод 2 | Укажите ширину и высоту в пикселях. Всего пикселей: [1280x720 (921600), 2048x2048x1.1025 (4624220)], соотношение сторон: [1/16, 16] “seedream-5-0-pro-260628”, “seedream-5-0-flash-260915” и “seedream-5-5-261028” при включённом layer_decomposition: поддерживается только метод с указанием разрешения. Возможные значения: 1K, 1.5K, 2K, auto. По умолчанию: auto. Базовое изображение выводится в указанном разрешении с соотношением сторон исходного входного изображения; каждый слой выводится близко к указанному разрешению, сохраняя то соотношение сторон, которое он имел в исходном изображении. auto: Вывод выполняется исходя из размера и соотношения сторон входного изображения. Входы в диапазоне [1280x720, ~2048x2048] выводятся в исходном размере входного изображения; входы меньше 1K выводятся в 1K; входы больше 2K выводятся в 2K.

stream

boolean

по умолчанию:"false"

Comfy Router приводит явно переданный флаг stream к false, поскольку получает полный JSON-результат. В прокси v1 это поле управляет включением режима потокового вывода. Этот параметр поддерживают только seedream-5.0-lite, 4.5 и 4.0 (не поддерживается в seedream-5.0-pro, 5.0-flash и 5.5). false = Все выходные изображения возвращаются сразу. true = Каждое выходное изображение возвращается сразу после генерации.

watermark

boolean

по умолчанию:"true"

Указывает, добавлять ли водяной знак на сгенерированное изображение. false = Без водяного знака, true = Добавляет водяной знак с меткой “AI generated”

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/byteplus/seedream-5-0-flash-260915/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос дойдёт до провайдера.

### Выходы

created

integer

Метка времени Unix (в секундах), указывающая время создания запроса

data

object[]

Содержит информацию о сгенерированных изображениях. В сценарии разделения на слои первый элемент массива является базовым изображением (z_index=0), а последующие элементы являются слоями, упорядоченными по возрастанию z_index.

data[].b64_json

string

Данные изображения в кодировке Base64 (если response_format равен “b64_json”)

data[].background

string

Тип фона, который фактически имеет изображение: transparent или opaque. В сценарии разделения на слои базовое изображение всегда opaque, а каждый слой transparent. Это поле возвращает только seedream-5.5.

data[].bounding_box

object

Информация о границах (Bounding Box) области, которую текущий слой занимает внутри базового изображения. Это поле возвращают только слои; базовое изображение охватывает весь холст и не возвращает bounding_box. Возвращается только когда layer_decomposition равен true.

data[].bounding_box.absolute

integer[]

Абсолютные координаты границ (Bounding Box) слоя в пикселях, в системе координат выходного базового изображения с верхним левым углом в точке (0, 0). Формат координат: [left, top, right, bottom].

data[].bounding_box.normalized

integer[]

Нормированные координаты границ (Bounding Box) слоя, квантованные в промилле и пропорционально отображённые в дискретный целочисленный диапазон [0, 1000] относительно размера базового изображения, с усечением по максимуму 1000. Формат координат: [left, top, right, bottom].

data[].description

string

Подробное описание текущего выделенного элемента, дающее более богатые характеристики слоя (например, цвет, состояние, материал), чем name. Это поле возвращают только слои; базовое изображение его не возвращает. Возвращается только когда layer_decomposition равен true.

data[].name

string

Имя/метка текущего выделенного элемента, автоматически формируемая моделью по характеристикам выделенного объекта. Это поле возвращают только слои; базовое изображение его не возвращает. Возвращается только когда layer_decomposition равен true.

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

Порядок наложения слоя, возрастающий снизу вверх: 0 — самый нижний слой (базовое изображение), большие значения расположены выше. Используйте его, чтобы собрать слои в полное изображение в правильном порядке наложения. Возвращается только когда layer_decomposition равен true.

error

object

Информация об ошибке (если есть)

error.code

string

Код ошибки вышестоящего ModelArk. SensitiveContentDetected, InputTextSensitiveContentDetected, InputImageSensitiveContentDetected, InputVideoSensitiveContentDetected, InputAudioSensitiveContentDetected, OutputTextSensitiveContentDetected, OutputImageSensitiveContentDetected, OutputVideoSensitiveContentDetected и OutputAudioSensitiveContentDetected обозначают отказ по политике содержимого. Семейство может иметь причину, отделённую точкой, например InputImageSensitiveContentDetected.PrivacyInformation, OutputVideoSensitiveContentDetected.PolicyViolation или OutputImageSensitiveContentDetected.DeepFake. Это открытая строка, а не перечисление: другие коды описывают ошибки валидации и сбои провайдера. Router распознаёт семейства политик в конвертах ошибок HTTP 400 и в ответах HTTP 200 о неудачной задаче, не подменяя при этом транспортные сбои.

error.message

string

Сообщение об ошибке

model

string

Идентификатор модели, использованной для запроса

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

Количество токенов, использованных для изображения, сгенерированного моделью.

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
      "model": "seedream-5-0-flash-260915",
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/byteplus/seedream-5-0-flash-260915/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/byteplus/seedream-5-0-flash-260915/code)

[Seedream 5.0 260128](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedream-5-0-260128/code)[Seedream 5.0 Pro 260628](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/seedream-5-0-pro-260628/code)
